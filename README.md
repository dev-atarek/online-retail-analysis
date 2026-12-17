# Online Retail Sales Analysis (Excel and Power BI)

A team project from the university course *Introduction to Business Analytics* (Egyptian Russian University). We cleaned and analyzed a public online-retail dataset to understand sales, customers and products, then built an Excel dashboard and a Power BI dashboard.

**Team:** 6 students. **My part:** data cleaning, the data model (schema), and the Power BI charts and dashboard.

![Power BI dashboard](images/powerbi-dashboard.png)

## Business questions

- Which countries generate the highest revenue?
- What are the top 10 best-selling products?
- How do monthly sales change over time?
- What share of orders is cancelled?
- Who are the most valuable customers?

## Dataset

- **Name:** Online Retail dataset (UCI Machine Learning Repository)
- **Link:** https://archive.ics.uci.edu/dataset/352/online+retail
- **Size:** 541,909 rows, 8 columns
- **Period:** December 2010 to December 2011
- **Coverage:** a UK-based online retailer selling to 38 countries

The raw data file is not included in this repository. Download it from the link above.

## Data problems and how we fixed them

| Problem | Rows | Fix |
|---|---|---|
| Duplicate rows | 5,268 | Removed with Remove Duplicates in Power Query |
| Missing CustomerID | 135,080 (about 25%) | Kept the transactions and labeled them as Guest customers |
| Missing Description | 1,454 | Kept; not needed for revenue analysis |
| Negative Quantity (cancelled orders) | 10,587 | Flagged with a Transaction Type column (Sale or Return) |
| Zero or negative UnitPrice | 2,512 | Removed, because they distort revenue |
| Non-product StockCodes (POST, AMAZONFEE, BANK CHARGES and others) | 2,753 | Removed from the product analysis |
| CustomerID stored as decimal | whole column | Converted to whole number, then to text |

After cleaning, about 401,000 valid transaction rows remained.

### Columns we added

- **Total Price:** Quantity x UnitPrice
- **Transaction Type:** Sale or Return, based on whether InvoiceNo starts with "C"
- **FinalCustomerID:** CustomerID as text, with missing values set to Guest
- **CustomerType:** Known or Guest
- **Month** and **Year:** taken from InvoiceDate

## What the data shows

- Total revenue was about 10.62 million, counting sales only and excluding returns.
- The United Kingdom brings in over 80% of revenue, which is a high concentration in one market. The Netherlands, Germany and France follow far behind.
- Sales rise toward the end of the year and peak in November, probably because of holiday shopping. Summer months are weaker.
- Orders were counted as distinct invoice numbers so items on the same invoice are not double-counted. Average order value is total revenue divided by number of orders.
- Returns are tracked separately so their effect on revenue is visible.

### Recommendations from the team

1. Keep focusing on the UK and grow in Germany and France, the strongest markets after it.
2. Reduce dependence on one market.
3. Increase stock of top-selling products before November.
4. Investigate why items are returned.
5. Encourage Guest customers to register so the business can track and personalize.

## Dashboards

**Power BI** (one report page):
- KPI cards: Total Revenue, Net Revenue, Total Orders, unique customers and Return Rate
- Slicers: Country, Quarter and Customer Type
- Revenue by month (line chart)
- Revenue by customer type (donut chart)
- Revenue share by country (map)
- Top 10 products by revenue (column chart)

**Excel workbook** sheets: raw data, working data, pivot tables and charts, KPIs, two dashboards and summary statistics. Built with Power Query, SUMIFS and COUNTIFS formulas, and pivot tables.

![Excel dashboard](images/excel-dashboard.png)

**Data model:** built in Power BI from the cleaned data. The schema design is described in the project report in the `report` folder.

## Tools

- Excel: Power Query, formulas, pivot tables, charts, dashboard
- Power BI: data model, DAX measures, interactive visuals and slicers

## Limitations

- Only one year of data (2010 to 2011), so it may not reflect current trends.
- About 25% of transactions have no CustomerID, which limits customer-level analysis.
- There is no product cost data, so profit margins could not be calculated.
- The data comes from a single retailer and may not apply to other businesses.

## Repository contents

```
online-retail-analysis/
  README.md
  report/Online_Retail_Report.pdf
  powerbi/Online_Retail.pbix
  images/powerbi-dashboard.png
  images/excel-dashboard.png
```

## Author

Ahmed Tarek | [LinkedIn](https://www.linkedin.com/in/ahmed-tarek-data-analyst) | [GitHub](https://github.com/dev-atarek)
