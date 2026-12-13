# Monthly Close (Simulated) — Task 04: Document Exceptions

Synthetic practice data only. No credentials or real records.

## Result

41 exceptions found in the 160-line, 80-journal ledger, documented in a register with severity, proposed treatment and status. No entries were changed, so the Task 3 statements stand.

| Severity | Items | Main findings |
|---|---:|---|
| Critical | 0 | All journals balance |
| High | 3 | Receivables closes 2,400 credit; Sales 700 debit; Expense 3,050 credit |
| Medium | 16 | 2 journals cross a month-end; 5 back-dated entries (ENTRY-0151 to 0160); 9 Sales-Expense journals |
| Low | 22 | 21 same-account journals; journal lines carry different dates (systemic) |

## Files

| File | Purpose |
|---|---|
| `output/exceptions-report.pdf` | Report: summary, rules, register, decisions, limitations, validation |
| `output/exception-register.xlsx` | Working register with live summary and control checks |
| `output/exceptions.csv` | Register as produced by the script |
| `validation/validation-results.csv` | Completed validation template (5 cases) |
| `validation/logs/`, `validation/fixtures/` | Test logs and synthetic altered inputs |
| `input/` | Original, unchanged inputs |
| `scripts/` | `detect.py`, `rules.py`, `run_tests.py`, `build_workbook.py`, `build_report.py` |

## Workflow

`input/practice-data.csv` → `detect.py` (reject invalid files; apply 7 rules) → `exceptions.csv` → workbook and PDF.

## Key decisions

1. Exceptions are documented and referred for review, not corrected.
2. Baseline is the same practice data and the Task 3 statements; no separate Task 4 input was supplied.
3. Seven fixed rules (R01 to R07). Severity is the preparer's judgement and is defined in the report.
4. Missing or invalid values reject the file and are never filled. Unbalanced journals are recorded as Critical exceptions instead.

## Validation

T01 normal (41 exceptions), T02 empty file, T03 unbalanced journal (flagged Critical, total 42), T04 blank field, T05 clean data (zero exceptions). All pass on captured logs.

## Limitations

Synthetic and illustrative; no source documents, so root causes are unknown; amounts are not additive across rules; severity and the Sales-Expense rule are judgements.

## Reproduce

```
python scripts/detect.py input/practice-data.csv output
python scripts/run_tests.py
python scripts/build_workbook.py     # openpyxl
python scripts/build_report.py       # reportlab
```
