SWYNEX DATA ANALYST INTERNSHIP – TASK 01
Clean Workbook

INPUT FILES
- practice-data.csv: supplied fictional practice transaction/operations data.
- data-dictionary.csv: supplied field definitions.

OUTPUT
- SWYNEX_Task1_Clean_Workbook.xlsx
  - Clean Data: standardized output.
  - Original Data: unchanged imported source values for traceability.
  - Data Dictionary: supplied field definitions.
  - Validation: five validation cases with expected result, observed result, status and evidence.

WORKFLOW
1. Imported practice-data.csv.
2. Preserved record_id and team as text and trimmed surrounding whitespace.
3. Parsed date as a date field (ISO yyyy-mm-dd).
4. Converted target, actual and cost to numeric integer fields.
5. Kept the original imported data in a separate worksheet.
6. Ran validation checks for row count, missing values, unique IDs, valid dates and numeric types.

OBSERVATIONS
- Input contains 160 rows and 6 columns.
- No missing values were present in the supplied data.
- All 160 record IDs are unique.
- All 160 dates parsed successfully.
- target, actual and cost are numeric integer fields.
- Dates repeat for some records; this was not treated as an error because the task brief does not require one record per date.

ASSUMPTIONS AND LIMITATIONS
- The supplied data is fictional practice data, as described in the task brief.
- The data dictionary describes target, actual and cost as fictional practice values but does not specify currency or units; no currency symbol or unit was added.
- No rows were removed and no business values were changed.
- Validation is based on the supplied files and the checks listed in the Validation worksheet.

REPRODUCIBILITY
Keep practice-data.csv and data-dictionary.csv alongside the output workbook. The cleaning steps above describe how the workbook was produced.
