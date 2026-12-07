# TASK 02 — ACCOUNT RECONCILIATION
### Accounting & Finance Internship | SWYNEX Technologies
**Project:** Monthly Close Simulation  
**Status:** Completed working analysis | Synthetic practice data only

---

## 1. Executive summary

The supplied practice ledger was reconciled at both the **journal-reference level** and the **overall debit-credit control level**.

| Control | Result |
|---|---:|
| Source records | 160 |
| Unique journal references | 80 |
| References balanced | 80 / 80 |
| Unbalanced references | 0 |
| Total debits | 26,000 practice units |
| Total credits | 26,000 practice units |
| Overall difference | 0 practice units |
| Validation cases passed | 4 / 4 |

**Conclusion:** All 80 supplied journal references are balanced. Aggregate debits equal aggregate credits. No reference-level imbalance was identified in the supplied practice data.

## 2. Scope and source inputs

The task brief defines this as a fictional monthly-close exercise. The supplied `practice-data.csv` contains 160 records and these six fields:

- `entry_id` — synthetic identifier; preserved as text
- `date` — ISO date/time
- `account` — fictional account label
- `debit` — fictional debit amount
- `credit` — fictional credit amount
- `reference` — fictional journal reference

The supplied data dictionary describes the amounts as fictional practice values and does not specify a currency. Amounts are therefore reported as **practice units**, not as a real-world currency.

## 3. Reconciliation method

1. Loaded the supplied practice data into a separate working copy; the source file was left unchanged.
2. Checked required fields, missing values, date parsing, duplicate entry IDs, negative amounts, rows with both debit and credit populated, and zero-value rows.
3. Compared all six source fields with the Task 1 classified ledger to confirm continuity. The source fields match.
4. Grouped the 160 rows by `reference`.
5. For each reference, calculated:
   - Total debits
   - Total credits
   - Difference = total debits − total credits
   - Entry count, date range and accounts represented
6. Marked a reference **Balanced** when its difference was zero; otherwise it would be marked **Unbalanced**.
7. Recalculated overall debit and credit totals and prepared account-movement and monthly control summaries.

## 4. Reconciliation results

### Journal-reference control

All 80 references contain two entries each. Every reference has equal debit and credit totals.

- Balanced references: 80
- Unbalanced references: 0
- References with two rows: 80

The detailed `Reference Reconciliation` worksheet lists each reference, its dates, accounts, debit total, credit total, difference and status.

### Overall control

Total debits of 26,000 practice units equal total credits of 26,000 practice units. The overall difference is zero.

### Account movements

The `Account Movements` worksheet summarizes debit and credit movements for Cash, Receivables, Sales and Expense. The account-type and normal-balance labels are carried forward from Task 1 as documented assumptions. These are **period movements**, not verified closing balances.

## 5. Validation evidence

Four validation cases were executed. Each case records the expected result, observed result, pass/fail outcome and evidence in the `Validation` worksheet and `validation-results-task2.csv`.

| Test | Purpose | Result |
|---|---|---|
| T01 | Normal input, Task 1 continuity and balance controls | PASS |
| T02 | Empty-input rejection | PASS |
| T03 | Negative-amount constraint | PASS |
| T04 | Detection of an unbalanced reference | PASS |

T03 and T04 use temporary modified copies solely to test validation behaviour. The supplied source data and final reconciliation output were not altered.

## 6. Assumptions and decisions

- A journal reference is treated as the reconciliation unit because the task brief explicitly requires references to be reconciled.
- A reference is balanced when its debit total equals its credit total.
- Each row retains its supplied date. The two references whose rows span different calendar months are not forced into one month; no posting-period policy was supplied.
- Account classifications and normal balances are inherited from Task 1 and remain assumptions based on conventional treatment of the account labels.
- No currency is assumed because the data dictionary does not specify one.
- No opening balances, bank statements, subledger extracts, invoices or supporting documents were supplied.

## 7. Limitations

This work verifies the arithmetic balance of supplied journal references and the aggregate ledger totals. It does **not** establish that the underlying transactions are valid, authorized, complete, correctly valued, or posted to the correct real-world accounts.

Actual closing account balances cannot be calculated or confirmed without opening balances and a defined accounting period / posting policy. The account-movement summary must not be interpreted as a balance-sheet reconciliation.

This is a synthetic learning exercise, not a real client reconciliation, audit opinion or production month-end close.

## 8. Reproducibility and workbook guide

Open `task2-account-reconciliation.xlsx` and review the sheets in this order:

1. `Control Summary` — headline reconciliation controls
2. `Reference Reconciliation` — all 80 reference-level results
3. `Account Movements` — account-wise debit and credit movements
4. `Monthly Controls` — calendar-month debit and credit totals
5. `Validation` — expected versus observed test evidence
6. `Source Data` — unchanged supplied input
7. `Task 1 Classified Ledger` — prior-task output used for continuity
8. `Data Dictionary` — supplied field definitions

The CSV exports provide the reference reconciliation, account movements and validation evidence separately. The original source input is retained separately from the working output.

---

**Prepared for:** SWYNEX Technologies — Accounting & Finance Internship  
**Assignment:** Task 2 — Reconcile Accounts  
**Data classification:** Fictional / synthetic practice data
