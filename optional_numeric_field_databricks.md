# Optional Numeric Field Handling in Databricks

## Problem summary

The mainframe input is a fixed-width data file parsed in Databricks
using a COBOL copybook.

The record contains four fields:

``` cobol
01 INPUT-RECORD.
   05 FIELD-1 PIC 9(5).
   05 FIELD-2 PIC 9(5).
   05 FIELD-3 PIC 9(5).
   05 FIELD-4 PIC X(10).
```

`FIELD-3` is optional. When it is absent, it is **completely omitted
from the physical record**. It is not represented by spaces, zeroes, or
another placeholder. `FIELD-4` immediately follows `FIELD-2`, shifting
left by the length of `FIELD-3`.

Therefore, the input contains two record layouts.

## Example layouts

Assumptions for this example: - `FIELD-1`: 5-byte DISPLAY numeric -
`FIELD-2`: 5-byte DISPLAY numeric - `FIELD-3`: 5-byte DISPLAY numeric,
optional - `FIELD-4`: 10-byte alphanumeric

### Layout 1 --- FIELD-3 is present

``` text
123451234512345ABCDEFGHIJ
```

  Field       Position   Length Value
  --------- ---------- -------- --------------
  FIELD-1         1--5        5 `12345`
  FIELD-2        6--10        5 `12345`
  FIELD-3       11--15        5 `12345`
  FIELD-4       16--25       10 `ABCDEFGHIJ`

Total record length: **25 bytes**.

### Layout 2 --- FIELD-3 is omitted

``` text
1234512345ABCDEFGHIJ
```

  Field       Position   Length Value
  --------- ---------- -------- ----------------
  FIELD-1         1--5        5 `12345`
  FIELD-2        6--10        5 `12345`
  FIELD-3          ---      --- Missing / NULL
  FIELD-4       11--20       10 `ABCDEFGHIJ`

Total record length: **20 bytes**.

## Expected Parquet output

Both layouts should be normalized to the same Parquet schema.

  Field     Layout 1       Layout 2       Parquet type
  --------- -------------- -------------- ------------------
  FIELD-1   `12345`        `12345`        Integer
  FIELD-2   `12345`        `12345`        Integer
  FIELD-3   `12345`        `NULL`         Nullable Integer
  FIELD-4   `ABCDEFGHIJ`   `ABCDEFGHIJ`   String

The absence of `FIELD-3` must become a genuine NULL. Do not treat it as
zero or an empty string.

## Recommended Databricks approach

A single fixed-position copybook layout cannot, by itself, account for a
field that is physically omitted and causes all subsequent fields to
shift left.

Recommended processing sequence:

1.  Preserve the original source copybook.
2.  Read each input record as raw data before applying the
    fixed-position copybook parser, if the ingestion tooling supports
    this.
3.  Identify which layout applies to each record.
4.  Extract fields using the offsets for that layout.
5.  Set `FIELD-3` to NULL when the field is omitted.
6.  Convert present `FIELD-3` values to the required numeric type, with
    validation.
7.  Write both layouts using one consistent Parquet schema.

Avoid changing the shared/original copybook globally unless the
source-system definition is formally changed. A separate
parsing/transformation layer can protect other jobs that use the same
copybook.

## Illustrative PySpark logic

The following is an illustration based on the assumed field lengths
above. It assumes `RAW_RECORD` contains one record per row and that
record length is measured in the correct byte/character representation.

``` python
from pyspark.sql.functions import (
    col, length, substring, when, lit
)

df = raw_df.withColumn(
    "RECORD_LENGTH",
    length(col("RAW_RECORD"))
)

df = df.withColumn(
    "FIELD_1_RAW",
    substring(col("RAW_RECORD"), 1, 5)
).withColumn(
    "FIELD_2_RAW",
    substring(col("RAW_RECORD"), 6, 5)
)

# Example layout detection using record length:
df = df.withColumn(
    "HAS_FIELD_3",
    col("RECORD_LENGTH") == 25
)

df = df.withColumn(
    "FIELD_3",
    when(
        col("HAS_FIELD_3"),
        substring(col("RAW_RECORD"), 11, 5).cast("int")
    ).otherwise(lit(None).cast("int"))
)

df = df.withColumn(
    "FIELD_4",
    when(
        col("HAS_FIELD_3"),
        substring(col("RAW_RECORD"), 16, 10)
    ).otherwise(
        substring(col("RAW_RECORD"), 11, 10)
    )
)
```

Expected normalized schema:

``` text
FIELD_1 : IntegerType
FIELD_2 : IntegerType
FIELD_3 : IntegerType (nullable)
FIELD_4 : StringType
```

## Production considerations and validation

The sample code is not yet production-ready. Confirm all of the
following before adopting it:

-   **Actual copybook definitions:** Confirm the exact `PIC`, `USAGE`,
    sign, and decimal clauses for all fields.
-   **Physical representation:** The example assumes `FIELD-3` is a
    five-byte DISPLAY numeric field. `COMP` and `COMP-3` fields have
    different physical encodings and cannot be handled with these
    character offsets.
-   **Record length:** The example assumes exactly 25 bytes when
    `FIELD-3` is present and 20 bytes when omitted.
-   **Layout identification:** Record length is safe only if these
    lengths uniquely identify the two layouts. If other optional fields,
    trailing spaces, or other record types exist, use a reliable record
    discriminator or validate multiple field patterns.
-   **EBCDIC and byte offsets:** For EBCDIC input, ensure offsets and
    lengths are applied to the correct raw-byte representation. Do not
    assume decoded character length always equals physical byte length.
-   **Numeric validation:** Validate that a present `FIELD-3` contains
    only valid numeric data before casting. Route invalid records to an
    error/quarantine path rather than silently converting invalid values
    to NULL.
-   **Trailing spaces and file handling:** Check whether the ingestion
    process preserves trailing spaces and record boundaries.
    Line-oriented readers may trim or otherwise alter records.
-   **Data quality:** Capture counts for each layout, invalid numeric
    values, unexpected record lengths, and rejected records.

## Details still to confirm

1.  Exact definition of `FIELD-3` (for example, `PIC 9(5)`,
    `PIC S9(7)V99`, `COMP`, or `COMP-3`).
2.  Exact definition and length of `FIELD-4` (`PIC X(...)`).
3.  Whether both layouts are mixed within the same `.dat` file.
4.  Whether Databricks currently uses Cobrix or another copybook parser,
    and whether it can expose raw records before copybook parsing.

## Key recommendation

Treat this as a **multiple physical record-layout problem**, not merely
a nullable numeric-column problem. Detect the layout before applying
field offsets, then normalize both layouts into one schema where
`FIELD-3` is nullable numeric and `FIELD-4` is extracted from the
correct position.
