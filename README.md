# CHSE-TXT-to-DBF 1
A Python-based utility to convert CHSE examination WEB/TXT files into DBF format, supporting Regular, Instant, General and Vocational examinations with year-wise DBF structures, record-length validation and automatic output generation.





# CHSE TXT/WEB to DBF Converter

## Project Overview

This project is a Python-based utility developed to convert CHSE (Council of Higher Secondary Education) examination WEB/TXT data files into DBF database files.

The converter is designed to handle multiple examination types, streams and year-wise DBF structures while maintaining the required field layouts and record formats.

## Features

- **Multiple Examination Types:** Supports Regular and Instant examinations.
- **Multiple Streams:** Supports General and Vocational streams.
- **Year-wise DBF Structures:** Maintains different DBF field structures based on examination year.
- **Record Length Validation:** Validates input record lengths before conversion to prevent data corruption.
- **Instant Examination Support:** Automatically includes the `INSTSUB` field for Instant examinations.
- **Vocational Examination Support:** Adjusts the `MNR_REFNO1` field width for Vocational records.
- **Publication Date Handling:** Supports year-specific publication date requirements.
- **Automatic Serial Number Generation:** Populates `SLNO` and `SLNONEW` fields.
- **Automatic Output Generation:** Saves the converted DBF file in the same directory as the input file.
- **Existing File Replacement:** Replaces the previous output DBF after successful conversion.

## Technologies Used

- Python
- DBF Library (`dbf`)
- Jupyter Notebook

## Supported Configurations

| Examination Type | Stream |
|---|---|
| Regular | General |
| Regular | Vocational |
| Instant | General |
| Instant | Vocational |

**Year Support:** 2019 onwards, with year-specific field structures.

## Output

Depending on the examination year, the converter generates:

- `chsestru.dbf` – For examinations up to 2024.
- `new_chsestru.dbf` – For examinations from 2025 onwards.

## How to Use

1. Install the required Python library:

   ```bash
   pip install dbf
   ```

2. Open the Jupyter Notebook.
3. Run the notebook.
4. Select the examination type (Regular/Instant).
5. Select the stream (General/Vocational).
6. Enter the examination year.
7. Provide the complete path of the input WEB/TXT file.
8. Enter the publication date wherever applicable.
9. The program validates the input records and generates the corresponding DBF file.

## Validation and Data Integrity

The converter checks the input record length against the expected year-wise structure before processing. If an unexpected record length is detected, the conversion stops with an error message to help prevent incorrect field mapping or data corruption.

---

**Purpose:** To simplify and standardize the conversion of CHSE examination data from WEB/TXT files into structured DBF database files using Python.
