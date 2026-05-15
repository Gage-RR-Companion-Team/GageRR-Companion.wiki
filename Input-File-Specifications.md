# Input File Specifications

This page describes how to format your data file before uploading it to 
Gage R&R Companion. Uploading a correctly formatted file is required for 
analysis to run successfully.

## File Format

Gage R&R Companion currently accepts CSV files only. Excel files are not 
supported at this time. Your file must be saved with a .csv extension before 
uploading.

The maximum supported file size is 200MB.

## General Rules

These rules apply to all study types.

- Every column must have a header label. Columns with blank or unnamed 
headers will be rejected.
- Every cell in the required columns must be filled. Empty or missing values 
will cause an error.
- The Trial column must contain whole number integers only. Decimal trial 
numbers will be rejected.
- The Value column must contain numeric values only. Text or mixed values 
will be rejected.

## Crossed and Nested Studies

Crossed and Nested studies use the same four column format.

| Column | Type | Description |
|---|---|---|
| Operator | Text | The name or ID of the operator who took the measurement |
| Part | Text or Number | The identifier for the part being measured |
| Trial | Integer | The trial number for that operator and part combination |
| Value | Numeric | The recorded measurement value |

Column names are case sensitive and must match exactly as shown above.

A minimal example of a correctly formatted crossed study file is shown below.

| Operator | Part | Trial | Value |
|---|---|---|---|
| A | 1 | 1 | 3.21 |
| A | 1 | 2 | 3.18 |
| A | 2 | 1 | 4.05 |
| B | 1 | 1 | 3.25 |
| B | 1 | 2 | 3.22 |
| B | 2 | 1 | 4.01 |

For a crossed study, every operator must appear with every part. For a 
nested study, each operator should appear with their own unique set of parts 
and parts should not be shared across operators.

## Type 1 Study

A Type 1 study uses the same four column format as crossed and nested 
studies. Because Type 1 is a single operator study, the Operator column 
will contain only one unique value throughout the file. It is still required 
and must not be left blank.

| Column | Type | Description |
|---|---|---|
| Operator | Text | The single operator conducting the study |
| Part | Text or Number | The reference part identifier being measured |
| Trial | Integer | The trial number for each repeated measurement |
| Value | Numeric | The recorded measurement value |

## Expanded Study

The Expanded study uses the same four base columns as the other study types 
but requires one additional column to capture the extra source of variation 
being studied. This additional column is referred to as the Method column.

| Column | Type | Description |
|---|---|---|
| Operator | Text | The name or ID of the operator |
| Part | Text or Number | The identifier for the part being measured |
| Trial | Integer | The trial number |
| Value | Numeric | The recorded measurement value |
| Method | Text | The additional factor being studied, such as fixture, site, shift, or setup |

The Method column can be named anything that describes your additional 
factor. You will specify the column name when setting up your analysis. 
The column must have no missing values.

Note that the Expanded study is intended for users with a strong working 
knowledge of measurement systems analysis. If you are unsure whether you 
need an expanded study, see the [Study Types](https://github.com/Gage-RR-Companion-Team/GageRR-Companion/wiki/Study-Types) page.

## Common Errors and How to Fix Them

| Error | Likely Cause | Fix |
|---|---|---|
| Required column 'X' is missing | Column name is misspelled or has different capitalization | Check that column names match exactly including capitalization |
| Column 'X' contains missing values | One or more cells in that column are blank | Fill in all empty cells before uploading |
| Column 'Trial' must contain only integer values | Trial column has decimals or text | Ensure all trial values are whole numbers |
| Column 'Value' must contain only numeric values | Value column has text or blank cells | Remove any text and fill all measurement cells |
| Dataset contains unnamed columns | One or more column headers are blank | Make sure every column has a label |
| Dataset contains no measurement rows | File is empty or has headers only | Add your measurement data rows |

## Need a Template?

If you want a pre-formatted file to fill in rather than building one from 
scratch, the AI chatbot Cornelius can generate a properly formatted template 
for your study type. See the [AI Chatbot Guide](https://github.com/Gage-RR-Companion-Team/GageRR-Companion/wiki/AI-Chatbot-Guide) for 
more information.