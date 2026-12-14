# DAX measures

## Calculation group: Time Period
```DAX
Normal = SELECTEDMEASURE ()

MTD = CALCULATE ( SELECTEDMEASURE (), DATESMTD ( dim_date[Date] ) )

QTD = CALCULATE ( SELECTEDMEASURE (), DATESQTD ( dim_date[Date] ) )

RM =
VAR EndDate = MAX ( dim_date[Date] )
VAR StartDate = EOMONTH ( EndDate, -3 ) + 1
RETURN CALCULATE ( SELECTEDMEASURE (), DATESBETWEEN ( dim_date[Date], StartDate, EndDate ) )
```

## Base measures (flow: summed over the period)
```DAX
Interest Income    = SUM ( Fact_Banking_Monthly[InterestIncome] )
Interest Expense   = SUM ( Fact_Banking_Monthly[InterestExpense] )
Fee Income         = SUM ( Fact_Banking_Monthly[FeeIncome] )
Operating Expense  = SUM ( Fact_Banking_Monthly[OperatingExpense] )
Provision Expense  = SUM ( Fact_Banking_Monthly[ProvisionExpense] )
Tax Expense        = SUM ( Fact_Banking_Monthly[TaxExpense] )
Net Interest Income = [Interest Income] - [Interest Expense]
Operating Income   = [Net Interest Income] + [Fee Income]
Net Profit         = [Operating Income] - [Operating Expense] - [Provision Expense] - [Tax Expense]
Net Profit Margin  = DIVIDE ( [Net Profit], [Operating Income] )
```

## Snapshot measures (read from the latest available month-end)
```DAX
Last Available DateKey =
VAR EndDate = MAX ( dim_date[Date] )
RETURN
    CALCULATE (
        MAX ( Fact_Banking_Monthly[DateKey] ),
        REMOVEFILTERS ( dim_date ),
        Fact_Banking_Monthly[DateKey] <= VALUE ( FORMAT ( EndDate, "yyyymmdd" ) )
    )

Loan Book =
VAR LastKey = [Last Available DateKey]
RETURN
    CALCULATE (
        SUM ( Fact_Banking_Monthly[ClosingPrincipal] ),
        REMOVEFILTERS ( dim_date ),
        Fact_Banking_Monthly[DateKey] = LastKey
    )

Overdue Principal =
VAR LastKey = [Last Available DateKey]
RETURN
    CALCULATE (
        SUM ( Fact_Banking_Monthly[OverduePrincipal] ),
        REMOVEFILTERS ( dim_date ),
        Fact_Banking_Monthly[DateKey] = LastKey
    )

Performing Loan Book = CALCULATE ( [Loan Book], Fact_Banking_Monthly[DaysPastDue] = 0 )
High Risk Exposure   = CALCULATE ( [Loan Book], Fact_Banking_Monthly[RiskGrade] = "High" )
Total Risk Exposure  = CALCULATE ( [Loan Book], Fact_Banking_Monthly[RiskGrade] IN { "Medium", "High" } )
30+ DPD Exposure     = CALCULATE ( [Loan Book], Fact_Banking_Monthly[DaysPastDue] >= 30 )
90+ DPD Exposure     = CALCULATE ( [Loan Book], Fact_Banking_Monthly[DaysPastDue] >= 90 )
High Risk Exposure % = COALESCE ( DIVIDE ( [High Risk Exposure], [Loan Book] ), 0 )

Available Limit =
VAR LastKey = [Last Available DateKey]
VAR CurrentLimit =
    CALCULATE ( SUM ( Fact_Banking_Monthly[FacilityLimit] ), REMOVEFILTERS ( dim_date ), Fact_Banking_Monthly[DateKey] = LastKey )
RETURN CurrentLimit - [Loan Book]
```

## Margin ratios (annualised)
```DAX
Net Interest Margin = DIVIDE ( [Net Interest Income], SUM ( Fact_Banking_Monthly[AverageEarningAssets] ) ) * 12
Cost of Funds       = DIVIDE ( [Interest Expense], SUM ( Fact_Banking_Monthly[AverageFundingBalance] ) ) * 12
Yield on Advances   = DIVIDE ( [Interest Income], SUM ( Fact_Banking_Monthly[AverageEarningAssets] ) ) * 12
```

## Benchmarks and KPI text
```DAX
Loan Book Benchmark =
VAR PrevMonthEnd = EOMONTH ( MAX ( dim_date[Date] ), -1 )
RETURN CALCULATE ( [Loan Book], dim_date[Date] = PrevMonthEnd )

Interest Income Benchmark =
CALCULATE ( [Interest Income], DATEADD ( dim_date[Date], -1, MONTH ) )

Loan Book Benchmark Display =
VAR Bench = [Loan Book Benchmark]
VAR Curr  = [Loan Book]
VAR Pct   = DIVIDE ( Curr - Bench, Bench )
VAR Arrow = IF ( Pct >= 0, UNICHAR ( 9650 ), UNICHAR ( 9660 ) )
RETURN "Benchmark: " & FORMAT ( Bench / 1000000000, "0.0" ) & "B | " & Arrow & " " & FORMAT ( ABS ( Pct ), "0.0%" )

Loan Book Color =
VAR Pct = DIVIDE ( [Loan Book] - [Loan Book Benchmark], [Loan Book Benchmark] )
RETURN IF ( Pct >= 0, "#1FA971", "#E5484D" )
```
The same pattern is repeated for Interest Income, Net Interest Income and Net Profit.

## Profitability bridge
```DAX
Profitability Bridge =
DATATABLE (
    "Stage", STRING, "SortOrder", INTEGER,
    { { "Interest Income", 1 }, { "Interest Expense", 2 }, { "Fee Income", 3 },
      { "Operating Expense", 4 }, { "Provision Expense", 5 }, { "Tax Expense", 6 }, { "Net Profit", 7 } }
)

Profitability Bridge Value =
SWITCH (
    SELECTEDVALUE ( 'Profitability Bridge'[Stage] ),
    "Interest Income",   [Interest Income],
    "Interest Expense",  -[Interest Expense],
    "Fee Income",        [Fee Income],
    "Operating Expense", -[Operating Expense],
    "Provision Expense", -[Provision Expense],
    "Tax Expense",       -[Tax Expense],
    "Net Profit",        [Net Profit]
)
```

## Table pages
```DAX
Selected Client = SELECTEDVALUE ( Dim_Client[ClientName], "Select a Client" )
```
Current Risk Grade, Current Days Past Due, Current Overdue Principal and Current Facility Limit follow the same snapshot pattern as Loan Book, using SELECTEDVALUE or MAX instead of SUM.
