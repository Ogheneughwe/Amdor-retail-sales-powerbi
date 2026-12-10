<div align="center">

<img src="assets/amdor_logo.png" alt="AMDOR Analytics" width="230">

# Retail Sales Analysis Report (Power BI)

### Revenue, customers and products for a cycling retailer, measured against targets

![Power BI](https://img.shields.io/badge/Power%20BI-Report-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0E7490?style=for-the-badge)
![Retail](https://img.shields.io/badge/Domain-Retail%20Sales-63A537?style=for-the-badge)

**AMDOR Analytics Data Science Programme &nbsp;·&nbsp; Power BI project**

[**Question**](#the-question) &nbsp;•&nbsp; [**Key results**](#key-results) &nbsp;•&nbsp; [**Report pages**](#the-report-pages) &nbsp;•&nbsp; [**What stands out**](#what-stands-out) &nbsp;•&nbsp; [**Limits**](#limits)

</div>

## The question

Orders are rising but money is not. **Where does the business stand against its targets, who are its customers, and which products sell and come back?**

## Key results

| Measure | Value |
|---|---|
| Total revenue (2020 to 2022) | **£24.91M** against a target of £27.41M (90.9%) |
| Total profit | **£10.46M** against a target of £11.50M (91.0%) |
| Total orders | About 56K order lines (25,164 distinct orders) against a target of 62K |
| Latest year | Revenue £9.19M (-1.49% on £9.32M), profit £3.89M (-1.97%), order lines 29.48K (+23.17% on 23.94K) |
| Customers | 17,416, with revenue of about £1.43K each |
| Products | 124 |
| Return rate | 2.17% overall. Bikes 3.08%, clothing 2.16%, accessories 1.95% |

## The report pages

**Overview.** Yearly revenue, profit and orders against the previous year, the top products, revenue by country, weekly revenue and quantity sold by category.

<div align="center">
<img src="assets/01_overview.png" alt="Overview page" width="860">
</div>

**Customers.** Total customers, top customers, orders by occupation and income level, and customer growth by week.

<div align="center">
<img src="assets/02_customers.png" alt="Customers page" width="860">
</div>

**Products.** Quantity sold and returned by category, revenue, profit and order targets, and weekly orders.

<div align="center">
<img src="assets/03_products.png" alt="Products page" width="860">
</div>

**Conclusion and recommendations.** The report closes with a written conclusion and eight recommendations.

<div align="center">
<img src="assets/04_conclusion.png" alt="Conclusion and recommendation page" width="860">
</div>

## What stands out

The yearly, revenue, profit, return-rate and category figures below were recalculated from the source files in `data/` and match the report.

- **More order lines, less money per line.** Order lines rose 23.17% and units sold 25.1%, but revenue fell 1.49%. Revenue per order line fell from £389.60 to £311.60, about 20%. The mix moved towards cheap accessories and clothing, since bike units were flat (5,610 to 5,689).
- **Accessories carry the volume.** They are 57,809 of 84,174 units sold (68.7%), led by the Water Bottle - 30 oz. with 3,983 orders and £39,755 revenue.
- **Bikes come back most** at 3.08%, against 1.95% for accessories.
- **Three countries make most of the money.** United States £7.9M, Australia £7.4M and the United Kingdom £2.9M, out of £24.9M.
- **Mid-income and professional customers order most.** Average-income customers placed 26K orders, low-income 23K and high-income 6K. Professionals placed 18K.

## Limits

- **"Orders" are order lines.** The 56K total and the yearly 29.48K count rows in the sales files. Distinct orders are 25,164 in total, and grew 10.7% in the latest year (11,839 against 10,695), not 23.17%.
- **2020 contains only bikes.** All 2,630 order lines in 2020 are bike sales, one unit each (£6.4M). Accessories and clothing first appear in 2021. The category shares, the "growth since mid-2021" and the three-year totals reflect a product range that widened, so 2021 against 2022 is the fair comparison.
- **Profit is price minus product cost.** Margin is 42% (£10.46M on £24.91M) because it excludes freight, discounts, returns and overheads. Returns (1,828 units, 2.17%) are reported separately and are not taken off revenue.
- **Product count.** The product card shows 124 because the `Total Products` measure counts distinct products in the returns table. The sales files contain 130 distinct products sold, out of 293 in the product list.
- Targets are given without explanation of how they were set.
- The weekly charts fall sharply at the end of the period, which the report itself flags. It may reflect an incomplete final week.
- The recommendations page has a stray "22" after the customer-segments recommendation.
- The customer file has six damaged rows (key "30---") that match no sales.

## Files

| File | Purpose |
|---|---|
| `Sales_Analysis_Report.pbix` | The Power BI Desktop report |
| `DAX_Measures.md` | All 26 DAX measures and the calculated columns, with plain-English notes |
| `Retail_Sales_Analysis_Dashboard.pdf` | The four-page report exported from Power BI Desktop |
| `data/` | Source files: sales 2020 to 2022, customers, products, categories, territories and returns |
| `assets/` | Page images used in this README and the logo |

## Author

**Ogheneughwe Godwin AKISE**, Data Scientist

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
