### About the project
This project uses Excel to identify subscribers eligible for the pilot of a new **"Code" tariff** (priced at 20 AZN) at a telecom company. Subscribers are analyzed by current tariff and region, and revenue metrics are compared.

### File structure
| Sheet | Description |
|-------|-------------|
| `Summary` | Tasks, summary tables, conditional formatting and commentary |
| `əlavələr` (appendix) | Helper calculations (average revenue tables) |
| `Raw` | Raw data (~10,000 subscribers): tariff, region, voice minutes, internet, SMS, actual revenue and calculated columns |
| `box plot ucun` | Tariff and revenue-difference data for the box plot |

### Pilot eligibility criteria
- Voice: at least **1000 minutes**
- Internet: between **1024 and 5120 MB**
- SMS user: **> 0**

### Tasks
1. Subscriber count by current tariff × region
2. Total actual revenue by current tariff × region
3. Flag subscribers eligible for the Code tariff (`Yararlı` = eligible / `Yararsız` = not eligible)
4. Number of eligible subscribers per current tariff
5. Total revenue of eligible subscribers per current tariff
6. Bar (column) chart based on Task 5

**Color Scale** conditional formatting is applied to the tables.

### Key calculations
- **Eligibility**: `IF` + `AND` checks on the criteria
- **Revenue difference** = 20 AZN − Actual revenue (0 for ineligible subscribers)
- Totals by tariff/region: `COUNTIFS`, `SUMIFS`
- Average revenue per subscriber

### Excel functions used
`IF`, `AND`, `COUNTIFS`, `SUMIFS`, `SUM`, `AVERAGE`, Color Scale, Bar Chart, Box Plot

### Key findings
- Potential subscribers are spread roughly evenly across current tariffs.
- Total revenue is balanced across regions and tariffs, but since subscriber counts differ by region, average revenue is a more meaningful metric.
- Average revenue of eligible subscribers is about 49–50 AZN per tariff.

### How to use
1. Download the file and open it in Excel.
2. Review the formulas in the `Raw` sheet.
3. See the tables, chart and commentary in the `Summary` sheet.
