# Data model

Star schema: one fact table with four dimensions.

| From (one) | To (many) | Column | Direction |
|---|---|---|---|
| Dim_Date | Fact_Banking_Monthly | DateKey | Single |
| Dim_Client | Fact_Banking_Monthly | ClientKey | Single |
| Dim_Product | Fact_Banking_Monthly | ProductKey | Single |
| Dim_Branch | Fact_Banking_Monthly | BranchKey | Single |

Other model objects:
- **Calculation group** `Time Period` with items Normal, MTD, QTD and RM (rolling 3 months).
- **Profitability Bridge** helper table (Stage, SortOrder) used by the waterfall chart.
- **_Measures** table holding all measures, organised in display folders (Base measures, KPI, Color measures, Charts).

## dim_date
```DAX
dim_date =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2025, 1, 1 ), DATE ( 2025, 12, 31 ) ),
    "DateKey", VALUE ( FORMAT ( [Date], "yyyymmdd" ) ),
    "Year", YEAR ( [Date] ),
    "Quarter", "Q" & QUARTER ( [Date] ),
    "QuarterNumber", QUARTER ( [Date] ),
    "Month", FORMAT ( [Date], "mmm" ),
    "MonthNumber", MONTH ( [Date] )
)
```
Sort Quarter by QuarterNumber and Month by MonthNumber; mark the table as a date table.

## Why the date logic is special
The fact table has only month-end dates, but the date table has every day. A normal filter on a day such as 20 September would return blanks. The measures therefore first find the latest available month-end on or before the selected date and read balances from that month.
