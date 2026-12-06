# Task 1 — Classify Transactions
## Monthly close simulation

### Final deliverables
- `classified-ledger-v2.xlsx` — workbook with Classified Ledger, Monthly Summary, Account Summary, Account Mapping, Validation, and Source Data.
- `classified-ledger-v2.csv` — flat classified ledger.
- `validation-results-v2.csv` — detailed validation evidence.
- `validation-template-completed.csv` — the supplied validation template, completed in its original column structure.
- `README-task-1-v2.md` — this report.

### Source and objective
The task brief asks for a classified ledger and requires fictional journal entries to be classified by account and period. The supplied practice data contains 160 records and six fields: `entry_id`, `date`, `account`, `debit`, `credit`, and `reference`. The data dictionary labels these values as fictional practice data and says to preserve synthetic identifiers as text.

### Workflow
1. Preserved the original input and loaded a separate working copy.
2. Validated required fields, missing values, date parsing, duplicate IDs, negative amounts, mutually exclusive debit/credit values, zero-value rows, and unmapped account labels.
3. Derived `period` as the calendar month (`YYYY-MM`) of each row's date.
4. Added a transaction-side label based on whether the row has a debit or credit amount.
5. Added account type and normal-balance classifications using the documented mapping below.
6. Produced monthly and account-level debit/credit summaries.
7. Checked journal-reference balance and ran four validation cases.

### Account classification assumptions
The supplied data dictionary gives account labels but does not define account types or normal balances. The following are therefore documented accounting assumptions:
- Cash → Asset; normal balance Debit.
- Receivables → Asset; normal balance Debit.
- Sales → Revenue; normal balance Credit.
- Expense → Expense; normal balance Debit.

These are classifications of the supplied labels, not a claim that each individual debit/credit line is the normal posting for that account. Debit and credit amounts are retained exactly as supplied.

### Key audit results
- 160 source records and 160 unique `entry_id` values.
- 4 account labels: Cash, Receivables, Sales, Expense.
- 80 journal references; each reference has two rows and balances in total.
- Total debits = 26,000 and total credits = 26,000 fictional practice units.
- Dates cover January through May 2026.
- Two journal references contain rows assigned to different calendar months. Each row is classified to the month of its own date; no adjustment was made because the supplied files do not specify a posting-period or accrual policy.
- No missing required values, invalid dates, duplicate IDs, negative amounts, zero-sided rows, both-sided rows, or unmapped account labels were found.

### Validation cases
- T01 Normal input: accepted the valid source and confirmed all 80 references balance and total debits equal total credits.
- T02 Missing/empty input: rejected an empty dataset.
- T03 Constraint violation: rejected a temporary test copy with a negative debit (-100).
- T04 Period-boundary review: confirmed month assignment from each row's date and identified two references spanning month boundaries.
Expected result, observed result, pass/fail, and evidence are recorded in the validation CSV and workbook.

### Limitations
- No transaction descriptions, invoices, full chart of accounts, accounting policy, fiscal calendar, or currency were supplied.
- Account types and normal balances are inferred from account labels and should be confirmed by a reviewer if this were a real engagement.
- Amounts are called fictional practice units because the source does not identify a currency.
- Month assignment is a calendar-month derivation from each row date. Cross-month journal references are disclosed rather than silently forced into one month.
- This is a training simulation, not a production accounting close or an audit opinion.

### Reproduction
Keep the original supplied CSV files unchanged. Open the workbook in Excel or import the CSV into a spreadsheet tool. The workbook includes a separate Source Data sheet and separate output/validation sheets for traceability. The validation logic is described in the workflow and test evidence above.
