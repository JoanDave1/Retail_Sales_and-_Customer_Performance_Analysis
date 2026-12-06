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
- RANK()
- Subqueries
- COALESCE()
- Joins

## 2. Sales performance analysis
### Overall sales performance
1. Total revenue - N193,081,725
2. Total units sold -	7,450
3. Total transactions -	4,200
4. Average transaction value - N45,971.84

### Top 10 products by revenue
1.	Hair Dryer	Beauty & Personal Care -	₦62,064,000
2.	Smart Watch	Electronics -	₦26,689,000
3.	Storage Box	Home & Living -	₦14,993,400
4.	Bluetooth Speaker	Electronics -	₦8,993,250
5.	Skin Care Set	Beauty & Personal Care -	₦8,604,800
6.	Bed Sheet Set	Home & Living -	₦7,982,100
7.	Wireless Earbuds	Electronics -	₦7,527,800
8.	Electric Toothbrush	Beauty & Personal Care -	₦7,488,000
9.	Office Chair	Office & Stationery -	₦6,625,000
10.	Jeans	Fashion -	₦6,129,900

### Finding:
Hair Dryer was the highest revenue-generating product, contributing approximately ₦62.06 million. Its revenue was more than twice that of the second-ranked product, Smart Watch. The ten leading products collectively generated approximately ₦157.10 million, representing 81.36% of total revenue. Storage Box recorded 1,315 units sold, while Office Chair generated ₦6.63 million from just 55 units.

Hair Dryer may have experienced stronger customer demand or benefited from a relatively high unit price. Smart Watch may appeal to customers willing to spend more on electronic products. Storage Box may have a lower unit price, making it more accessible to a wider customer base. Office Chair's higher unit price allows it to generate considerable revenue from fewer units.


<img width="1200" height="800" alt="image" src="https://github.com/user-attachments/assets/6231ebd7-717c-4e09-893d-eac07179569c" />

<img width="1200" height="350" alt="image" src="https://github.com/user-attachments/assets/c53753cc-1cfb-4563-82a1-2a6311e52654" />

<img width="1200" height="400" alt="image" src="https://github.com/user-attachments/assets/632981cf-b0cb-4dcb-a82b-e9f500c2163a" />

<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/9a69a4db-4000-449c-a94e-a9dfa1c4e346" />

<img width="1000" height="250" alt="image" src="https://github.com/user-attachments/assets/42706278-73c7-4b55-9c40-93e6f61e26ec" />

<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/0ff12488-9118-4295-ade2-3a14b0587c17" />

<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/3cecb4d4-345b-46d4-81f7-cbd219c0461b" />
