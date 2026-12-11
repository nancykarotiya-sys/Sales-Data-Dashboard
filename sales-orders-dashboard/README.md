# Sales Orders Dashboard (Excel)

An interactive Excel dashboard analysing 42,736 sales order lines from January 2014 to 15 November 2018.

![Sales Orders Dashboard](screenshots/dashboard.png)

## Objective
Turn raw sales order data into a one-page view of quantity, sales and profit by year, warehouse, channel, product category and region type.

## Tools and techniques
- **VLOOKUP** to bring region details into the sales table
- **Pivot tables and pivot charts** (column, pie, combo, 100% stacked)
- **Slicers** for county, order quantity, product category and order year
- **KPI cards** for headline numbers

## Dataset
| Sheet | Contents |
|---|---|
| Sales Orders | Order lines with dates, customer, channel, warehouse, product, quantity, price, cost and profit |
| Customers | Customer index and names |
| Regions | City, county, state, region type and demographics |
| Products | Product names and categories |

## Headline KPIs (full data)
| KPI | Value |
|---|---|
| Order lines | 42,736 |
| Unique order numbers | 10,684 |
| Total quantity | 360,764 |
| Total sales | 823,979,266 |
| Total profit | 307,848,373 |
| Profit margin | 37.4% |

> **Note:** the screenshot shows a total quantity of 273,713 because the quantity pivot has May, June and December filtered out.

## Insights
1. **Wholesale leads:** 54.1% of sales, followed by Distributor (31.3%) and Export (14.6%). Export has the highest margin (38.0%).
2. **Warehouse AXW291 is the biggest contributor:** 47.2% of profit, then GUT930 (23.1%), NXH382 (19.4%) and FLR025 (10.3%).
3. **Categories 6, 7 and 2 sell the most:** Category 6 alone brings 79.3M (9.6%). Category 1 is the lowest at 48.9M.
4. **Stable years:** annual sales stayed between 167M and 171M from 2014 to 2017, peaking in 2016. 2018 (148M) is a partial year, so it is not directly comparable.
5. **Cities dominate:** City regions account for 31,084 order lines and 72.2% of sales.
6. **California is the top state:** 151.0M in sales, about twice Illinois (71.6M).
7. **Margins are consistent:** every product category earns between about 37% and 38%, so profit differences come mainly from sales volume.
8. **Price is similar across categories:** average unit price ranges from about 2,237 (Category 12) to 2,329 (Category 13).

## Repository structure
```
├── README.md
├── Sales_Orders_Dashboard.xlsx
└── screenshots/
    └── dashboard.png
```

## How to use
1. Download `Sales_Orders_Dashboard.xlsx`.
2. Open it in desktop Microsoft Excel.
3. Go to the **Dashboard** sheet and use the slicers to filter.
