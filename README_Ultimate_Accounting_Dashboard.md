# Ultimate Accounting Dashboard

An Excel-based accounting dashboard designed to organize transaction records and present key financial statements in one workbook.

## Workbook

**File:** `Ultimate_Accounting_Dashboard.xlsm`

This is a macro-enabled Excel workbook (`.xlsm`) and contains a VBA project. Open it in the desktop version of Microsoft Excel. Enable macros only if you trust the source of the workbook.

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| `Admin` | Account names, account types, and available years used by the workbook |
| `AcctData` | Transaction records, including dates, descriptions, account names, debits, and credits |
| `OwnDashboard` | Financial dashboard and statements |

## Dashboard Features

- Profit and Loss statement
- Income and cost of goods sold summaries
- Gross profit and net profit calculations
- Balance Sheet
- Cash Flow Statement
- Trial Balance
- Year selection for reporting
- Charts and visual summaries
- Formula-driven calculations using functions such as `SUMIFS`, `INDEX`, and `MATCH`

## How to Use

1. Download `Ultimate_Accounting_Dashboard.xlsm` from this repository.
2. Open it using Microsoft Excel desktop.
3. Review the account list and account types on the `Admin` sheet.
4. Enter or update transactions on the `AcctData` sheet, following the existing column structure.
5. Select the reporting year on the `OwnDashboard` sheet.
6. Review the financial statements and charts.

> Work on a copy of the workbook first. Do not enable macros unless you trust the workbook and have reviewed its source.

## Requirements

- Microsoft Excel desktop is recommended.
- The workbook uses Excel formulas, tables, charts, and contains a VBA project.
- Other spreadsheet applications may not fully support all formulas, charts, or VBA functionality.

## Notes

- The workbook contains example transaction data. Replace it with your own test or business data before using it for real reporting.
- Verify all financial statement calculations and opening balances before relying on the workbook for business or accounting decisions.
- Add screenshots of the dashboard to this repository to make the project easier to review.

## Author

Created as an Excel accounting dashboard project.
