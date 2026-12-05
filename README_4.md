# Cash Flow Dashboard for Adaeze Fresh Foods Ltd

A Power BI dashboard that shows a food supplier's cash position over 23 months (Jan 2025 to Nov 2026).

**Important. The business and all the data are fictional.** I created them for practice. No real company or customer is behind these numbers.

## The question it answers

Will the business run out of cash, and what should the owner do about it?

## What the dashboard shows

1. Cash in 666.1M, cash out 636.5M, net cash 29.6M, closing balance 38.6M.
2. Cash fell to 12.7M in March 2026, then recovered to 38.6M.
3. Two things caused the dip. A 14M van purchase and a tax payment landed in the same month, and the biggest customer, Greenfield Supermarket, paid 35 to 60 days late in early 2026.
4. Three actions for the owner.
   - Ask Greenfield Supermarket to pay within 21 days and send a reminder 3 days before each due date.
   - Keep at least one month of costs, about 27M, in the bank before big purchases.
   - Do not let tax payments and big purchases land in the same month.

## Visuals

1. Monthly cash in, cash out and closing balance (combo chart)
2. Cash out by category (bar chart)
3. Days late on payments, by month (line chart)
4. Days late on payments, by customer (bar chart)
5. Four KPI cards, Cash In, Cash Out, Net Cash, Closing Balance

## Tools

Excel (data), Power BI Desktop, Power Query, DAX

## Main DAX measures

```
Cash In = CALCULATE(SUM(Cash_Flow_Transactions[Amount]), Cash_Flow_Transactions[Type] = "Cash In")

Cash Out = CALCULATE(SUM(Cash_Flow_Transactions[Amount]), Cash_Flow_Transactions[Type] = "Cash Out")

Net Cash = [Cash In] - [Cash Out]

Closing Balance =
9000000 + CALCULATE([Net Cash], FILTER(ALL('Calendar'[Date]), 'Calendar'[Date] <= MAX('Calendar'[Date])))
```

The opening balance is 9M. The Calendar table is built in DAX and linked to the transactions and invoices tables.

## Files

1. `Cash_Flow_Dashboard.pbix` the Power BI file
2. `Cash_Flow_Dashboard_Adaeze_Fresh_Foods.pdf` the dashboard as a PDF
3. `Adaeze_Fresh_Foods_Cash_Flow_Data.xlsx` the fictional data
4. `Cash_Flow_Transactions.csv` the transactions table

## Author

Adedeji Oluwasegun, junior data and business analyst, Lagos.
LinkedIn linkedin.com/in/adedejioluwasegun
