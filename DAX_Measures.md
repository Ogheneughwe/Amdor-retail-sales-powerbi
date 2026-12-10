# DAX measures: Retail Sales Analysis Report

Measures live in the `Dax Measures` table of `Sales_Analysis_Report.pbix`, over `SalesFactTable`, `ReturnsFactTable`, `Dim Product` and the calendar tables.

## Measures (26)

### Total Orders
Distinct order numbers, so an order with several lines counts once.

```dax
COUNT(SalesFactTable[OrderNumber])
```

### Qty Sold
Total units sold.

```dax
SUM(SalesFactTable[OrderQuantity])
```

### Total Customers
Distinct customers who ordered.

```dax
DISTINCTCOUNT(SalesFactTable[CustomerKey])
```

### Total Products
Distinct products in the returns table (not the sales table).

```dax
DISTINCTCOUNT(ReturnsFactTable[ProductKey])
```

### Qty Returned
Units returned.

```dax
SUM(ReturnsFactTable[ReturnQuantity])
```

### Total Revenue
Order quantity times product price, summed over every order line.

```dax
SUMX(SalesFactTable,SalesFactTable[OrderQuantity]*RELATED('Dim Product'[ProductPrice]))
```

### Total Cost
Quantity times the product's USD unit cost, summed.

```dax
SUMX(SalesFactTable,SalesFactTable[OrderQuantity]*RELATED('Dim Product'[ProductCost]))
```

### Total Profit
Revenue minus cost.

```dax
[Total Revenue]-[Total Cost]
```

### Return Rate
Units returned divided by units sold.

```dax
DIVIDE([Qty Returned],[Qty Sold],0)
```

### Est. Rev per Customer
Revenue divided by distinct customers.

```dax
DIVIDE([Total Revenue],[Total Customers])
```

### Bike Sales
Revenue for the Bikes category only.

```dax
CALCULATE([Total Revenue],'Dim Product'[CategoryName] = "Bikes")
```

### Qty for Bike Sold
Units sold in the Bikes category.

```dax
CALCULATE(SUM(SalesFactTable[OrderQuantity]),'Dim Product'[CategoryName] = "Bikes")
```

### Red Sales
Units sold of red products.

```dax
CALCULATE([Qty Sold],'Dim Product'[ProductColor] = "Red")
```

### All Returns
Returned units ignoring any filter, used as the denominator below.

```dax
CALCULATE([Qty Returned],ALL(ReturnsFactTable))
```

### % of All Returns
Returned units in the current selection as a share of all returns.

```dax
DIVIDE([Qty Returned],[All Returns])
```

### Previous Month Returns
Returned units one month earlier.

```dax
CALCULATE([Qty Returned],DATEADD('Rolling Calender'[Date],-1,MONTH))
```

### Previous Month Orders
Order lines one month earlier.

```dax
CALCULATE([Total Orders],DATEADD('Rolling Calender'[Date],-1,MONTH))
```

### Previous Month Profit
Profit one month earlier.

```dax
CALCULATE([Total Profit],DATEADD('Rolling Calender'[Date],-1,MONTH))
```

### Orders Target
Target set at 10% above last month's orders.

```dax
[Previous Month Orders]*1.1
```

### Profit Target
Target set at 10% above last month's profit.

```dax
[Previous Month Profit]*1.1
```

### Previuos Year Sales
Revenue for the same period one year earlier (the measure name is spelled "Previuos" in the model).

```dax
CALCULATE( [Total Revenue],DATEADD('Rolling Calender'[Date],-1,YEAR))
```

### YOY Sales
Revenue minus the previous year's revenue.

```dax
[Total Revenue]-[Previuos Year Sales]
```

### Previous Year Profit
Profit for the same period one year earlier.

```dax
CALCULATE([Total Profit],DATEADD('Rolling Calender'[Date],-1,YEAR))
```

### Previous Year Orders
Order lines for the same period one year earlier.

```dax
CALCULATE([Total Orders],DATEADD('Rolling Calender'[Date],-1,YEAR))
```

### Revenue Target
Target set at 10% above last month's revenue.

```dax
[Previous Month Revenue]*1.1
```

### Previous Month Revenue
Revenue one month earlier.

```dax
CALCULATE([Total Revenue],DATEADD('Rolling Calender'[Date],-1,MONTH))
```

## Calculated columns

### Dim Calender1[Year]
```dax
YEAR('Dim Calender1'[Date])
```

### Dim Calender1[Month]
```dax
MONTH('Dim Calender1'[Date])
```

### Dim Calender1[Month Name]
```dax
FORMAT('Dim Calender1'[Date],"MMM")
```

### Dim Calender1[Quarter]
```dax
QUARTER('Dim Calender1'[Date])
```

### Dim Calender1[Quarter ]
```dax
FORMAT('Dim Calender1'[Date],"\QQ")
```

### Dim Customer[Birth Year]
```dax
YEAR('Dim Customer'[BirthDate])
```

### Dim Customer[Parent]
```dax
IF('Dim Customer'[TotalChildren] = 0,"No","Yes")
```

### Dim Customer[Income Level]
```dax
IF('Dim Customer'[AnnualIncome]>=150000,"Very High",
IF('Dim Customer'[AnnualIncome] >=100000, "High",
IF('Dim Customer'[AnnualIncome] >= 50000, "Average", "Low")))
```

### Dim Customer[Customer Priority]
```dax
IF('Dim Customer'[Parent] = "Yes" && 'Dim Customer'[AnnualIncome] >= 100000, "Priority", "Standard")
```

### Dim Customer[Full Name]
```dax
'Dim Customer'[Prefix] &" "& 'Dim Customer'[FirstName] &" "& 'Dim Customer'[LastName]
```

### Dim Customer[Education Category]
```dax
SWITCH('Dim Customer'[EducationLevel],
"High School", "High School",
"Partial High School", "High School",
"Partial College", "UnderGraduate",
"Bachelors", "Graduates",
"Graduate Degree", "Graduates")
```

### Rolling Calender[Month Short]
```dax
LEFT('Rolling Calender'[Month Name],3)
```


## Notes

- `Total Orders` counts order lines (`COUNT` of `OrderNumber`), not distinct orders.
- `Total Products` counts distinct products in the returns table, which explains why the card shows 124 against 130 products in the sales files.
- The three targets are 10% above the previous month.
