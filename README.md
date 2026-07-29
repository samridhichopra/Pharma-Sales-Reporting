# Pharma Sales Reporting — Excel Data Cleaning & Dashboard Project

Excel-based data cleaning, transformation, and business reporting on a simulated pharmaceutical sales dataset — built in the style of commercial analytics reporting used in pharma/healthcare consulting (segmentation, sales trend analysis, channel performance).

## Objective

Turn a raw, messy pharma sales export into a decision-ready reporting dashboard: identify and resolve real-world data quality issues, then surface business-usable insights on revenue, product performance, and channel mix.

## Data

Simulated point-of-sale export — 578 transactions across:
- 15 drugs grouped into 6 ATC categories (Antibiotics, Analgesics, Cardiovascular, Respiratory, Gastrointestinal, Dermatology)
- 4 countries (Germany, Poland, France, USA)
- 4 sales channels (Pharmacy, Hospital, Retail, Online)
- Date range: 2023–2024

## Data issues identified & resolved

| Issue | Resolution |
|---|---|
| Inconsistent text casing and whitespace (`GERMANY`, `germany `) | Trimmed and standardized via Power Query `Text.Trim` / `Text.Proper` |
| Mixed date formats (`2023-05-01`, `01/05/2023`, `May 1, 2023`) | Parsed to a single consistent date type |
| Missing ATC category (~10% of rows) | Filled via a Merge Query against a drug-to-category lookup table |
| Missing / negative unit counts | Filtered and removed invalid rows |
| Missing unit prices | Removed rows lacking price data |
| Duplicate transactions | Removed via Remove Duplicates on Transaction_ID |

Raw rows: 578 → Cleaned rows: 513 (65 rows removed as unusable/invalid)

## Approach

1. **Import** — loaded the raw CSV via Power Query (Data → Get Data → From Text/CSV → Transform Data)
2. **Clean** — trimmed/standardized text, parsed inconsistent date formats, filled missing categories via lookup merge, removed invalid and duplicate rows
3. **Transform** — added calculated fields: Revenue (Units × Price), Year, Month, Quarter
4. **Summarize** — built pivot-style summary tables: revenue by ATC category, revenue by country × channel, monthly revenue trend, top drugs by revenue
5. **Visualize** — built a dashboard with KPI cards (Total Revenue, Units Sold, Transactions, Avg Revenue/Transaction) and PivotCharts (bar, line, pie)

## Workbook structure

| Sheet | Contents |
|---|---|
| `README` | Project overview |
| `Raw_Data` | Original uncleaned export |
| `Cleaning_Log` | Step-by-step record of cleaning actions and row-count impact, with live verification formulas |
| `Cleaned_Data` | Final analysis-ready dataset |
| `Summary_Pivots` | SUMIFS/pivot-style summary tables |
| `Dashboard` | KPI cards and charts |

## Tools

Excel · Power Query · PivotTables · PivotCharts · SUMIFS/COUNTIFS-based reporting

## Note on data

This project uses a simulated dataset built to reflect realistic pharma sales data structure and data-quality issues (rather than a public dataset), to allow full control over demonstrating specific cleaning scenarios.
