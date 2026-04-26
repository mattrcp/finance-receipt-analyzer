# Excel Structure Reference

## Sheet 1: Transactions

| Col | Header | Type | Format | Notes |
|-----|--------|------|--------|-------|
| A | Date | Date | YYYY-MM-DD | Sort ascending |
| B | Merchant | String | General | |
| C | Category | String | General | Dropdown validated |
| D | Items Summary | String | General | Comma-joined item descriptions, max 100 chars |
| E | Subtotal | Number | $#,##0.00 | |
| F | Tax | Number | $#,##0.00 | |
| G | Tip | Number | $#,##0.00 | |
| H | Total | Number | $#,##0.00 | **Primary amount column** |
| I | Payment Method | String | General | |
| J | Currency | String | General | |
| K | Notes | String | General | Flags, issues, duplicates |

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side, PatternFill
from openpyxl.utils import get_column_letter

HEADER_FILL = PatternFill("solid", start_color="1F3864")
HEADER_FONT = Font(bold=True, color="FFFFFF")
ALT_FILL = PatternFill("solid", start_color="F2F2F2")
CURRENCY_FMT = '$#,##0.00'
TOTAL_FONT = Font(bold=True)
TOP_BORDER = Border(top=Side(style='thin'))

def style_header_row(ws, row=1):
    for cell in ws[row]:
        cell.fill = HEADER_FILL
        cell.font = HEADER_FONT
        cell.alignment = Alignment(horizontal="center")

def style_data_rows(ws, start_row=2):
    for i, row in enumerate(ws.iter_rows(min_row=start_row), start=start_row):
        if i % 2 == 0:
            for cell in row:
                cell.fill = ALT_FILL
```

## Sheet 2: Summary by Category

| Col | Header | Formula |
|-----|--------|---------|
| A | Category | Hardcoded list |
| B | Transaction Count | `=COUNTIF(Transactions!C:C, A2)` |
| C | Total Spent | `=SUMIF(Transactions!C:C, A2, Transactions!H:H)` |
| D | % of Total | `=C2/SUM($C$2:$C$11)` |

Add totals row at bottom:
- B: `=SUM(B2:B11)`
- C: `=SUM(C2:C11)`
- D: `=1` (should equal 100%)

## Sheet 3: Income & Balance

```
Row 2: Total Income         [user input — blue text]
Row 3: Total Expenses       =SUM(Transactions!H:H)
Row 4: Net Balance          =B2-B3
Row 5: Savings Rate         =IFERROR(B4/B2, 0)
```

Formatting:
- B2: Blue font (RGB 0,0,255), yellow background fill
- B3:B5: Black font, formula
- B5: Percentage format `0.0%`

## Sheet 4: Monthly Breakdown (conditional)

Only create if receipts span > 1 calendar month.

Use a unique months list derived from Transactions column A, then:

| Col | Formula |
|-----|---------|
| A | Month (text: "Jan 2025") |
| B | `=SUMPRODUCT((TEXT(Transactions!A$2:A$500,"mmm yyyy")=A2)*Transactions!H$2:H$500)` |
| C | `=COUNTIF` equivalent using SUMPRODUCT |

## Column Widths

```python
column_widths = {
    "A": 12,  # Date
    "B": 24,  # Merchant
    "C": 16,  # Category
    "D": 40,  # Items Summary
    "E": 12,  # Subtotal
    "F": 10,  # Tax
    "G": 10,  # Tip
    "H": 12,  # Total
    "I": 16,  # Payment Method
    "J": 10,  # Currency
    "K": 30,  # Notes
}
```
