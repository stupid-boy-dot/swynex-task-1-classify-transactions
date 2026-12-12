# Monthly Close (Simulated) — Task 03: Prepare Statements

**Period:** 1 Jan – 30 May 2026 · **Data:** synthetic practice case (no real records, no credentials)

## Result

| Position at 30 May 2026 | Units |
|---|---:|
| Profit, year to date | 2,350 |
| Total assets (all Cash) | 4,750 |
| Total liabilities (customer credit balances) | 2,400 |
| Equity | 2,350 |

Debits equal credits at 26,000 across 160 lines and 80 balanced journals. The balance sheet balances at all five month-ends.

## Deliverables

| File | Purpose |
|---|---|
| `output/monthly-close-statements.pdf` | **Statements pack (9 pages):** summary, trial balance, income statement, financial position, cash movement, decisions, validation, limitations |
| `output/monthly-close-statements.xlsx` | Working file: 1,239 live formulas from the 160 data rows; includes journal check, live controls and notes |
| `output/statements.json`, `output/trial-balance.csv` | Script outputs |
| `validation/validation-results.csv` | Completed validation template (5 cases, expected / observed / evidence) |
| `validation/logs/`, `validation/fixtures/` | Raw test logs and synthetic altered inputs |
| `input/` | Original, unchanged inputs (data, dictionary, template) |
| `scripts/` | `close.py` (validate + build), `run_tests.py`, `build_workbook.py`, `build_report.py`, `notes.py` |

## Workflow: original → output

`input/practice-data.csv` → `close.py` (validate; reject whole file on any error) → trial balance and statements → workbook and PDF.

## Key decisions

1. A journal is booked wholly in the month of its earliest line (JE-0016 and JE-0030 straddle month-ends); the line-date alternative is reconciled in the workbook. YTD profit is identical either way.
2. Credit balance on Receivables is presented as a liability, not a negative asset.
3. Opening balances are nil; equity equals cumulative profit; no tax or adjustments.
4. Task 1/2 outputs were not supplied, so the baseline was rebuilt from the CSV.
5. Missing values are never filled; a bad file is rejected outright.

Full list: workbook `Notes` sheet and PDF page 7.

## Validation

T01 normal, T02 empty, T03 unbalanced journal (constraint), T04 blank field, T05 duplicate ID. All five pass on captured logs.

## Limitations

Synthetic, unaudited, illustrative. Sales ends in debit and Expense in credit (opposite to normal) and Receivables in credit; these would be investigated in a real close. Out-of-sequence dates (JE-0076 to 0080) and same-account journals are flagged. A balanced trial balance does not prove completeness.

## Reproduce

```
python scripts/close.py input/practice-data.csv output
python scripts/run_tests.py
python scripts/build_workbook.py     # openpyxl
python scripts/build_report.py       # reportlab
```
The workbook formulas were recalculated and checked with LibreOffice.
