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
| Total orders | About 56K against a target of 62K |
| Latest year | Revenue £9.19M (-1.49% on £9.32M), profit £3.89M (-1.97%), orders 29.48K (+23.17% on 23.94K) |
| Customers | About 17,000, with estimated revenue of £1.43K each |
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

- **More orders, less money per order.** Orders rose 23.17% but revenue fell 1.49%. Dividing the dashboard's figures, revenue per order fell from about £389 to about £312, a drop of about 20%. Customers are buying cheaper items or discounts are deeper.
- **Accessories carry the volume.** They are 57,809 of 84,174 units sold (68.7%), led by the Water Bottle - 30 oz. with 3,983 orders and £39,755 revenue.
- **Bikes come back most** at 3.08%, against 1.95% for accessories.
- **Three countries make most of the money.** United States £7.9M, Australia £7.4M and the United Kingdom £2.9M, out of £24.9M.
- **Mid-income and professional customers order most.** Average-income customers placed 26K orders, low-income 23K and high-income 6K. Professionals placed 18K.

## Limits

- Only the exported report is included here. The `.pbix` file and the underlying data are not in this repository, so the figures could not be recalculated from source.
- The profit margin is about 42% (£10.46M on £24.91M), which is unusually high for a retailer. Check whether cost of goods includes freight, returns and overheads.
- "Revenue per order" above is worked out from the dashboard's own numbers, not a measure in the report.
- Targets are given without explanation of how they were set.
- The weekly charts show a sharp fall at the end of the period, which the report itself flags for investigation. It may reflect an incomplete final week.
- The recommendations page has a stray "22" after the customer-segments recommendation.

## Files

| File | Purpose |
|---|---|
| `Retail_Sales_Analysis_Dashboard.pdf` | The four-page report exported from Power BI Desktop |
| `assets/` | Page images used in this README and the logo |

## Author

**Ogheneughwe Godwin AKISE**, Data Scientist

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
