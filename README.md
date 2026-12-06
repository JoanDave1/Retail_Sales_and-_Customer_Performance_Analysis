# Retail Sales and Customer Performance Analysis

## 1. Project overview
### Business problem
The retail business maintains transactional records covering customers, products and sales. However, management needs a clearer understanding of its sales performance, product contribution and customer purchasing behaviour. The analysis was undertaken to examine revenue trends, identify high-performing and underperforming products, evaluate customer spending patterns and investigate changes in purchasing behaviour over time.

The objective was to use SQL to transform transactional records into actionable business insights that could support revenue growth, inventory management and customer retention decisions.

### Dataset overview
1. Customers: 850 records (Customer information, signup dates and locations)
2. Orders: 4,200 records	(Individual sales transactions)
3. Products: 30 records	(Product catalogue, categories and unit prices)

### Tools Used
SQL (PostgreSQL)

### SQL techniques applied:
- Common Table Expressions (CTEs)
- Aggregate functions
- Window functions
- rank()
- lag()
- Subqueries
- coalesce()
- Joins

### Data Cleaning
Missing discount values were identified and replaced with zero based on the project's analytical assumption that an unrecorded discount represented no discount. Products without recorded sales were retained in the product catalogue to allow identification of products that had not generated revenue.

## 2. Sales performance analysis
### Overall sales performance
1. Total revenue - N193,081,725
2. Total units sold -	7,450
3. Total transactions -	4,200
4. Average transaction value - N45,971.84

### Top 10 products by revenue
1.	Hair Dryer (Beauty & Personal Care) -	N62,064,000
2.	Smart Watch	(Electronics) -	N26,689,000
3.	Storage Box	(Home & Living) -	N14,993,400
4.	Bluetooth Speaker	(Electronics) -	N8,993,250
5.	Skin Care Set	(Beauty & Personal Care) -	N8,604,800
6.	Bed Sheet Set	(Home & Living) -	N7,982,100
7.	Wireless Earbuds (Electronics) -	N7,527,800
8.	Electric Toothbrush	(Beauty & Personal Care) -	N7,488,000
9.	Office Chair	(Office & Stationery) -	N6,625,000
10.	Jeans	(Fashion) -	N6,129,900

## 3. Customer performance analysis
1. Customers with purchases - 730 customers	(85.88%)
2. Customers without purchases -	120	customers (14.12%)

## 4. Monthly revenue analysis
Seven months in 2024 (March, May, June, July, August, November and December) and three months in 2025 (April, November and December) generated revenue above the overall monthly average (N8,045,071.88). December 2024 recorded the highest monthly revenue at N13,078,100, while February 2025 recorded the lowest at N5,594,475.

## Findings:
Hair Dryer was the highest revenue-generating product, contributing approximately N62.06 million. Its revenue was more than twice that of the second-ranked product, Smart Watch. The ten leading products collectively generated approximately N157.10 million, representing 81.36% of total revenue. Storage Box recorded 1,315 units sold, while Office Chair generated N6.63 million from just 55 units.

Hair Dryer may have experienced stronger customer demand or benefited from a relatively high unit price. Smart Watch may appeal to customers willing to spend more on electronic products. Storage Box may have a lower unit price, making it more accessible to a wider customer base. Office Chair's higher unit price allows it to generate considerable revenue from fewer units.

Beauty & Personal Care generated the highest revenue, accounting for 44.16% of total revenue. Electronics was the second-largest contributor at 24.00%. Home & Living recorded the highest unit sales, with 2,378 units. Office & Stationery contributed the least revenue despite recording 1,099 units sold.

Beauty & Personal Care may contain products with higher selling prices or stronger demand. Home & Living may benefit from products with lower individual prices but higher purchase volumes. Office & Stationery may have a lower average selling price across its product range, despite relatively high unit movement.

Approximately 14.12% of the customer database had not converted into purchasing customers. The following are possible reasons for this:
1. Some customers may have registered but never developed an intention to purchase.
2. Customers may have experienced pricing or product suitability concerns.
3. Some may have purchased from competing retailers.
4. The business may not have had effective follow-up or customer engagement activities.

The highest-spending customer overall, C0788, was based in Abuja. Lagos also had a strong group of high-spending customers, with its leading customer recording ₦1.13 million in purchases. Possible reasons are:
1. Differences in customer purchasing power.
2. Variations in customer purchase frequency.
3. Differences in the availability or accessibility of products.

Possible reasons for variations in monthly revenue include:
1. Seasonal shopping patterns may have contributed to higher sales towards the end of the year.
2. Promotional activities may have influenced sales during certain months.
3. Changes in customer demand or product availability may have contributed to weaker months.
4. Differences in transaction values and purchase frequency may have affected monthly revenue.

## Business recommendations
1. Prioritize high-performing products: Monitor inventory and availability for Hair Dryer, Smart Watch and Storage Box, which contributed substantially to overall revenue.

2. Improve customer retention: Develop customer engagement strategies for one-time purchasers and investigate the 120 customers with no recorded transactions.

3. Review product category performance: Beauty & Personal Care generated the largest revenue contribution, while Home & Living recorded the highest unit sales. Inventory and promotional decisions should consider both measures.

4. Investigate declining transaction values: Review customers with repeated decreases in transaction value and examine their product preferences and purchasing frequency before drawing conclusions about customer retention.


<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/6231ebd7-717c-4e09-893d-eac07179569c" />



<img width="800" height="250" alt="image" src="https://github.com/user-attachments/assets/c53753cc-1cfb-4563-82a1-2a6311e52654" />



<img width="800" height="350" alt="image" src="https://github.com/user-attachments/assets/632981cf-b0cb-4dcb-a82b-e9f500c2163a" />



<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/9a69a4db-4000-449c-a94e-a9dfa1c4e346" />



<img width="600" height="120" alt="image" src="https://github.com/user-attachments/assets/42706278-73c7-4b55-9c40-93e6f61e26ec" />



<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/0ff12488-9118-4295-ade2-3a14b0587c17" />



<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/3cecb4d4-345b-46d4-81f7-cbd219c0461b" />
