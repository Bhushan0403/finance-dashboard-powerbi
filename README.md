# Corporate Banking Finance Dashboard | Power BI

An end-to-end Power BI report that shows a corporate bank's **profitability, margins, funding cost, loan exposure and credit risk** in one place. It answers a question the bank's separate reports could not: *why did profit and margins change, and where is credit stress building?*

![Home page](screenshots/home_intro.png)

## Live report
[Open the published report](https://app.powerbi.com/view?r=eyJrIjoiN2EyMDUwYzQtNTc4My00N2QxLWEyNmEtNmQ3YTYyZWUxMWRmIiwidCI6ImViOTFmNTI1LTBjZjgtNDk2MC1iNjY3LWM4MzYwYzQ2ZmRhYyJ9&pageName=90cb1f3a5d180bed701a)

## Business problem
The bank had the data, but profit, funding cost, margins, overdue loans and provisions sat in separate views. Management could not see:
- why profit and margins moved month to month,
- whether loan growth was actually profitable,
- how much funding cost reduced the net interest margin,
- where credit stress was building and how much provisions cut net profit.

## What the report answers
| Area | KPIs |
|---|---|
| Size and earnings | Loan Book, Interest Income, Net Interest Income (NII), Net Profit |
| Lending margins | Net Interest Margin (NIM), Cost of Funds, Yield on Advances |
| Profit story | Profitability Bridge (income to net profit), income vs expense trends |
| Risk | Performing Loan Book, Overdue Principal, High-Risk Exposure, 30+ and 90+ Days Past Due, Provision Amount, Available Limit |
| Detail | Facility-level and client-level performance and risk tables |

## Key findings (FY 2025)
- Loan Book closed December at **20.74bn**; Interest Income was **1.95bn**, NII **993.34M** and Net Profit **479.20M**.
- NIM **5.05%**, Cost of Funds **5.16%**, Yield on Advances **9.91%**.
- **September 2025 was the only loss month** (net profit -7.46M), caused by a provision spike of about 76.8M.
- Credit stress peaked in **October** (overdue principal about 252.9M); high-risk exposure is about 3.73bn of the loan book.

## Report pages
The report opens on an animated **Home** page with an "Explore Financial Report" button, followed by three analysis pages.

### 1. Profitability
KPI cards with previous-month benchmarks, margin gauges, income and expense trends, the profitability bridge and the loan and risk exposure panels.

![Profitability page](screenshots/page1_profitability.png)

### 2. Facility Detail
Facility-level table with risk grade, days past due, overdue principal and facility limit, sorted so the riskiest facilities show first.

![Facility Detail page](screenshots/page2_facility_detail.png)

### 3. Client Summary
Client-level table grouped by industry with net profit, margin, provisions and high-risk share.

![Client Summary page](screenshots/page3_client_summary.png)

## Key technical features
- **Calculation group** (Normal, MTD, QTD, Rolling 3M) so one scenario slicer changes every measure.
- **Snapshot vs flow logic:** income, expense and profit are added over a period; balances (loan book, overdue, limits) are read from the latest available month-end, never summed.
- **Latest-available-date logic:** the data has only month-end dates, so any selected date resolves to the closest month-end instead of showing blanks.
- **Previous-period benchmarks** with arrows and conditional colours on the KPI cards.
- **Profitability bridge** built from a helper table and a single SWITCH measure.
- Conditional formatting: icons, background colours, data bars and heat colours.
- Custom canvas **2400 x 1180**, background images, theme file and an animated intro.

## Tools
Power BI Desktop, DAX, Power Query, Calculation Groups, Excel. Font: **Poppins**.

## Data model
Star schema with one fact table and four dimensions. See [docs/03_data_model.md](docs/03_data_model.md).

![Data model](screenshots/data_model.png)

## Repository structure
```
meridian-finance-dashboard-powerbi/
├── README.md
├── data/                 Source Excel file (4 tables)
├── docs/                 Business problem, data dictionary, data model, DAX, design
├── theme/                Power BI theme file (.json)
├── assets/
│   ├── backgrounds/      Page background images (2400 x 1180)
│   └── intro/            Animated intro GIF
├── screenshots/          Dashboard screenshots
└── powerbi/              Power BI report file (.pbix)
```

## How to use
1. Install the **Poppins** font (Google Fonts).
2. Open the report in Power BI Desktop and set the data source to `data/Meridian_Corporate_Bank_2025.xlsx` (Home, Transform data, Data source settings).
3. Theme: View, Themes, Browse for themes, choose `theme/Meridian_SmartFinance_Theme.json`.
4. Canvas: Format page, Canvas settings, Custom, width 2400, height 1180, vertical alignment Middle. Set each page background from `assets/backgrounds/`.

## Notes
The dataset is fictional and used for learning and portfolio purposes only.

## Author
**Bhushan Wanjale** - Data Analyst
[LinkedIn](https://www.linkedin.com/in/bhushan-wanjale) | [GitHub](https://github.com/Bhushan0403)
