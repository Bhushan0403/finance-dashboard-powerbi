# Business problem

## Context
A corporate bank lends to businesses across six industries through eight branches and four loan products. Profit, funding cost, margins, overdue loans and provisions were reported separately, so the full picture was missing.

## Questions management wanted answered
1. Why did profit and margins change from month to month?
2. Was loan growth actually profitable?
3. How much did funding cost reduce the net interest margin?
4. Where is credit stress building (overdue principal, high days past due)?
5. How much did provisions reduce net profit?

## Requirements and how the report meets them
| Requirement | Report feature |
|---|---|
| Track portfolio size and earnings | KPI cards: Loan Book, Interest Income, NII, Net Profit |
| Understand lending margins | Gauges: NIM, Cost of Funds, Yield on Advances |
| Compare months | Income vs expense with NIM; operating income vs expense with net profit margin |
| Explain profit | Profitability bridge (waterfall) |
| See risk and exposure | Total Loan Exposure and Total Risk Exposure panels |
| Choose a period | Quarter, Scenario (Normal, MTD, QTD, R3M) and date range slicers |
| Investigate details | Facility Detail and Client Summary pages |

## Finance terms
- **Loan Book:** outstanding loan principal at the latest snapshot.
- **Net Interest Income (NII):** interest income minus interest expense.
- **Net Interest Margin (NIM):** NII divided by average earning assets, annualised.
- **Cost of Funds:** interest expense divided by average funding balance, annualised.
- **Yield on Advances:** interest income divided by average earning assets, annualised.
- **Operating Income:** NII plus fee income.
- **Provision:** money set aside for expected loan losses (can be a release, shown as negative).
- **Net Profit:** operating income minus operating expense, provisions and tax.
- **Overdue Principal:** principal due but not paid at the latest snapshot.
- **Days Past Due (DPD):** days since a payment was due.
- **High-Risk Exposure:** loan book of facilities graded High risk.
- **Available Limit:** facility limit minus current loan book.

## Two rules that shape every measure
- **Flow metrics** (interest income, expenses, profit) are added over the selected period.
- **Snapshot metrics** (loan book, overdue principal, limits, risk grade, DPD) are read from the latest available month-end and never added across months.
