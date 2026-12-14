# Data dictionary

Source file: `data/Meridian_Corporate_Bank_2025.xlsx` (fictional data, January to December 2025).

## Fact_Banking_Monthly (2,880 rows, 23 columns)
Grain: one row per facility per month-end (240 facilities x 12 months). `DateKey` is an integer in `yyyymmdd` format (for example 20250131).

| Column | Type | Description |
|---|---|---|
| DateKey | Whole number | Month-end date as yyyymmdd |
| FacilityID | Text | Facility identifier (for example MCB0011) |
| ClientKey | Whole number | Link to Dim_Client |
| ProductKey | Whole number | Link to Dim_Product |
| BranchKey | Whole number | Link to Dim_Branch |
| OpeningPrincipal, DisbursementAmount, PrincipalRepayment, ClosingPrincipal | Decimal | Monthly principal roll-forward (Opening + Disbursement - Repayment = Closing) |
| AveragePrincipal, AverageEarningAssets, AverageFundingBalance | Decimal | Averages used in margin ratios |
| FacilityLimit | Decimal | Approved lending limit |
| AccruedInterestReceivable | Decimal | Interest earned but not yet received |
| InterestIncome, InterestExpense, FeeIncome | Decimal | Monthly income and funding cost |
| OperatingExpense, ProvisionExpense, TaxExpense | Decimal | Monthly costs (provision and tax can be negative) |
| OverduePrincipal | Decimal | Principal overdue at month-end |
| DaysPastDue | Whole number | Days past due at month-end |
| RiskGrade | Text | Low, Medium or High |

## Dim_Client (120 rows)
ClientKey, ClientName, Industry (6 industries), ClientSegment (Large Corporate, Mid Corporate, Emerging Corporate).

## Dim_Product (4 rows)
ProductKey, ProductCategory, ProductName (Working Capital Revolver, Corporate Term Loan, Trade Finance Loan, Equipment Finance Loan).

## Dim_Branch (8 rows)
BranchKey, BranchName, City, Region (West, North, South, East).

## Dim_Date (created in DAX)
Date, DateKey, Year, Quarter, QuarterNumber, Month, MonthNumber. Calendar for 1 Jan to 31 Dec 2025, marked as the date table.

## Data checks done
No missing values; no duplicate facility, client, product or branch keys; data types set in Power Query (keys as whole numbers or text, amounts as decimal).
