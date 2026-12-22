# Sensor Monitor Project: Define Interfaces

A practice assignment using synthetic data only.

## Files
| File | Purpose |
|---|---|
| Interface_Spec.md | Main deliverable |
| input/practice-data.csv | Original input, unchanged |
| input/data-dictionary.csv | Original field descriptions, unchanged |
| input/mock-input.json | Same records in JSON, unchanged |
| output/sensor_interface.xlsx | Working file with spec, data, checks and tests |
| output/working_output.csv | Records with unit, check and alert columns |
| output/validation-template.csv | Completed test log |
| evidence/test-results.png | Picture of the test results |

## Tools
- Excel workbook (.xlsx) with formulas
- LibreOffice to calculate the formulas, run the tests and produce the evidence picture
- Python (openpyxl) to build the workbook
- Claude (AI assistant) to prepare the files

## Steps
1. Reviewed the input files. The JSON and CSV hold the same 24 records, with no missing values or duplicate IDs.
2. Recorded the assumptions below.
3. Wrote the interface specification.
4. Copied the data to a working sheet and added unit, check and alert columns.
5. Ran three tests: normal, missing value and unknown sensor.

## Changes made
No input value was changed. Three columns were added to the working copy: unit, check and alert.

## Results
- 24 records: 24 OK, 13 ALERT, 11 NORMAL
- T01, T02 and T03: all PASS (see output/validation-template.csv)

## How to reproduce
Open output/sensor_interface.xlsx and see the Working_Data and Tests sheets. To repeat a test, edit a cell in Tests and watch the check column.

## Assumptions
- Units are V, A and °C. The data dictionary does not give units.
- Allowed sensor and status values are those found in the practice data.
- value > threshold raises an alert. It does not make the record invalid.

## Limitations
- No physical sensor or live communication; the data is a fixed file.
- The data dictionary does not define status. Some closed records are above threshold.
- Thresholds differ between records of the same sensor, and no reason is given.
- The timestamp check looks at the layout only, not whether the date is real.
- No minimum or maximum range is set for values.
- Formulas cover the 24 rows provided; more rows need the formulas and ranges extended.
- Only three test cases were run; the other rejection rules were not tested.
