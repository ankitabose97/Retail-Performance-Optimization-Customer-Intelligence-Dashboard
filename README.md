# Retail-Performance-Optimization-Customer-Intelligence-Dashboard

## Problem Statement (Executive Framing)
A retail organization was experiencing that sales are growing, but profitability is inconsistent 
Certain products/regions may be high revenue but Lack of visibility into:
-	Product-level losses – which can directly impact the profit
-	Customer segmentation may have unequal value contribution
-	Regional inefficiencies – unable to identify regional dependency and weaker regions
-	Shipping modes may be impacting margins

The goal is to maximize profitability while sustaining revenue growth across regions, customer segments, and product categories.

### 👉 As a data analyst my role was to Design a multi-layered BI solution that answers:
-	Where are we making vs losing money? 
-	Which products/customers drive profitability? 
-	How can we forecast and plan growth?
  
 ### The dashboard should help:
-	Identify profit leakages 
-	Double down on high-performing segments/products 
-	Optimize logistics & pricing strategy
  
### Dataset Overview – 

Retail transaction dataset contains one table, consisting of 8511 rows and the following columns: Order ID, Order Date, Ship Date, Ship Mode, Customer ID, Customer Name, Segment, Country, City, State, Region, Product ID, Category, Sub-Category, Product Name, Sales, Quantity, Profit, Payment Mode

### Data Preparation in Power Query

Duplicate check –  in primary key(Row ID)
-	view – column quality + distribution
-	column profile – based on entire data
  
error check–  
-	view – column quality
null column check –  
-	view – column quality


## Technical Implementation

•	Tool: Power BI 

•	Data Size: 5,900+ records 

•	DAX Highlights: 

    o	Profit Margin 
    o	AOV 
    o	RFM segmentation logic 
    o	YoY growth  
•	UX Features: 

    o	Drill-through (product-level deep dive) 
    o	Dynamic filtering (Region, Segment, Category) 

![Alt text](https://github.com/ankitabose97/Retail-Performance-Optimization-Customer-Intelligence-Dashboard/blob/main/Executive%20Dasboard.png)

![Alt text](https://github.com/ankitabose97/Retail-Performance-Optimization-Customer-Intelligence-Dashboard/blob/main/Product%20Analysis.png)

![Alt text](https://github.com/ankitabose97/Retail-Performance-Optimization-Customer-Intelligence-Dashboard/blob/main/Sales%20Forecast.png)

![Alt text](https://github.com/ankitabose97/Retail-Performance-Optimization-Customer-Intelligence-Dashboard/blob/main/RFM%20Analysis.png)

### High-Level Insights (Executive-Ready)

1. Strong Revenue but Moderate Profitability. Indicates margin pressure despite strong sales 
 - Revenue: $1.97M vs Profit: $251.9K 
 - Profit Margin: 12.82%

2. Technology Category Drives Highest Profit
 - Outperforms Furniture & Office Supplies in profit

3. Furniture Category Has Profit Leakage. 
 - High revenue but relatively low profit. Likely due to: Discounts, Shipping cost, Low-margin products (e.g., tables) 

4. Consumer Segment Dominates Revenue (51%). Business is B2C heavy 
 - Corporate: ~30% 
 - Home Office: ~18%

5. Tables Sub-category is Loss-Making. Critical profit leakage area 
 - Negative profit visible in product segmentation

6. Copiers & Phones are Top Profit Drivers. High ROI products → ideal for bundling & upselling

7. Standard Class Shipping is Most Profitable. Logistics cost directly impacts profit
 - Faster shipping modes reduce margin

9. West Region Leads Revenue (32%). Regional imbalance → opportunity to expand elsewhere 
 - Followed by East (~28%)

9. Sales & Profit Show Seasonal Peaks, Strong seasonality trend 
 - Peaks around Aug–Nov

10. RFM Analysis Shows Strong ‘Champions’ Base
 - High-value repeat customers exist


### Strategic Recommendations (What Stakeholders Care About)

Fix Loss-Making Products (Tables First)
Re-evaluate pricing, discounting, or supplier cost

    👉 Immediate margin improvement opportunity 

Double Down on Technology Category - Increase inventory, ads, bundling

    👉 Scale high-margin segment 

Optimize Discount Strategy - High sales ≠ profitable sales

    👉 Introduce margin-based discount caps 

 Promote High-Profit Sub-Categories - Copiers, Phones
 
    👉 Cross-sell with low-margin products 

 Shift Customers to Standard Shipping and Incentivize slower shipping
 
    👉 Improves profitability without hurting revenue 

Expand in Underperforming Regions - Central & South lag behind

    👉 Localized marketing + logistics optimization 

 Target Corporate Segment Growth
 
    👉 Higher ticket size potential 

Stock planning for Aug–Nov

    👉 Avoid stockouts + maximize revenue 

Forecast shows steady growth trend

    👉 Align procurement & operations proactively





