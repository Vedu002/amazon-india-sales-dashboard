# Amazon India Sales Dashboard

**Student:** Vedant Choudhary | **Tool used:** Microsoft Excel (PivotTables, charts)

## 1. Project overview

This project builds a management dashboard for Manoj to give his manager, Ravi, who is not from a technical background. It shows sales, profit, products, order status, payment, fulfilment and state performance using KPI cards and charts, so Ravi can understand the business without technical knowledge.

## 2. Dataset

10,000 orders and 13 columns, from 1 Jan 2024 to 30 Aug 2026: 5 categories, 25 products, 5 payment methods, 3 fulfilment methods, 4 order statuses and 10 states. The dashboard covers all four sections of the brief: (1) overall sales and profit with a monthly trend, (2) category and product performance, (3) order status and revenue loss, (4) payment, fulfilment and state performance.

## 3. Data preparation

- Checks done: no missing values, no duplicate `Order_ID`s. `Order_Date` is stored as text (`YYYY-MM-DD`) and was kept as received.
- Fields I created: `Month` (taken from `Order_Date`) for the monthly trend.
- How I treated cancelled and returned orders: they stay in Total Sales because the data records a sale value for them, but their profit is ₹0. I show them separately as lost sales (₹15.65M) so the real revenue picture is clear.
- The original dataset is stored unedited in `data/Amazon_Sales_Data_India.xlsx`.

## 4. KPI definitions

- Total Sales = `SUM(Total_Sales_INR)`
- Total Profit = `SUM(Profit_INR)`
- Total Orders = `COUNTA(Order_ID)`
- Units Sold = `SUM(Quantity)`
- Average Order Value = `Total Sales / Total Orders`
- Profit Margin % = `Total Profit / Total Sales`
- Return Rate % = `Returned Orders / Total Orders`
- Cancellation Rate % = `Cancelled Orders / Total Orders`
- Lost Sales = `SUM(Total_Sales_INR for Returned orders) + SUM(Total_Sales_INR for Cancelled orders)`
- PivotTables are built on the original data so charts and PivotTable values recalculate when a slicer is applied.

## 5. Dashboard preview

![Dashboard](screenshots/dashboard.png)

## 6. Key findings

1. Sales are ₹155.8M (₹15.58 Cr) and profit ₹33.17M from 10,000 orders, a 21.3% margin. Customers buy about 2.5 units per order (24,926 units total, average order value ₹15,579).
2. Electronics & Mobiles gives 79% of sales (₹123.57M) and profit (₹26.31M). All categories earn about 21% margin (20.9%–21.6%), and the top 5 products each sell ₹23–27M.
3. 985 orders (9.9%) were cancelled or returned, losing ₹15.65M of sales with no profit. Electronics has the most returns (164, 34% of all returns), and Apparel (5.7%) and Beauty (5.6%) have the highest cancellation rates.
4. UPI gives 50% of sales, Amazon-fulfilled orders give 69%, and Maharashtra, Karnataka and Delhi together give 49%.
5. Sales are flat (₹57.0M in 2024, ₹57.4M in 2025) with July the highest month overall (₹17.74M) and top month in 2025 and 2026 (nearly tied with March at ₹5.76M vs July ₹5.74M in 2024). Monthly margin stays between 19% and 23%.

## 7. Recommendations

1. Reduce returns and cancellations. Cutting them by 25% would recover about ₹3.91M of sales (about ₹0.83M profit at the 21.3% margin). Start with Electronics returns and Apparel and Beauty cancellations.
2. Reduce dependence on Electronics. Bundle Home & Kitchen items with Electronics, offer multipacks in Apparel and Beauty, and keep the top 5 products always in stock.
3. Push prepaid UPI payments and Amazon delivery, which already drive most sales. Plan stock and ads before July and March, and advertise in Rajasthan, Kerala and Gujarat, where sales are lowest but Rajasthan (+29%) and Kerala (+20%) grew fastest in 2025.

## 8. How to use the dashboard

Use the slicers on the dashboard (`Category`, `Product`, `Order_Status`, `Fulfillment`, and `Payment_Method`) to filter the charts and PivotTable views. Clear a filter using the clear-filter icon in the top-right corner of any slicer.

## 9. Limitations

The data has no customer, product cost or return-reason information, so recommendations are suggestions rather than proven causes. Profit for returned and cancelled orders is zero in the source data. 2026 has only 8 months (Jan–Aug), so yearly comparisons use 2024 and 2025.
