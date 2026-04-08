# TripleTen Sprint 2 Project – EDA
This was the second project I completed in the TripleTen Data Science program. It was one of the first fully independent projects I worked on, and it helped me build confidence in cleaning, merging, and analyzing multiple datasets.

---

## Instacart Orders
The goal of the project was to clean the data and prepare a report that gives insight into the shopping habits of Instacart customers. I explored ordering patterns, product popularity, and customer behavior, and created visualizations to help communicate the results.

---

## The Data
The dataset was provided by TripleTen, who adapted it from a Kaggle source. The data was spread across five files:

### instacart_orders.csv  
Each row corresponds to one order placed on the Instacart app.  
- **order_id**: Unique identifier for each order  
- **user_id**: Unique identifier for each customer  
- **order_number**: The number of times this customer has placed an order  
- **order_dow**: Day of the week the order was placed  
- **order_hour_of_day**: Hour of the day the order was placed  
- **days_since_prior_order**: Days since the customer’s previous order  

### products.csv  
Each row corresponds to a unique product available for purchase.  
- **product_id**: Unique product identifier  
- **product_name**: Name of the product  
- **aisle_id**: Identifier for the grocery aisle  
- **department_id**: Identifier for the grocery department  

### order_products.csv  
Each row corresponds to one item included in an order.  
- **order_id**: Unique identifier for each order  
- **product_id**: Unique identifier for each product  
- **add_to_cart_order**: The sequence in which items were added to the cart  
- **reordered**: 0 if the customer has never ordered the product before, 1 if they have  

### aisles.csv  
- **aisle_id**: Unique identifier for each aisle  
- **aisle**: Name of the aisle  

### departments.csv  
- **department_id**: Unique identifier for each department  
- **department**: Name of the department  

---

## The Process
I began by exploring each dataset to identify missing values, duplicates, and inconsistencies. After cleaning the data, I merged the tables into a single analytical dataset that combined orders, products, aisles, and departments.

I then analyzed:

- Ordering patterns by day and hour  
- Customer reorder behavior  
- Popular aisles and departments  
- Product-level trends  
- How Instacart could improve recommendations and operations  

Visualizations and pivot tables were used throughout the analysis to help uncover patterns and communicate insights clearly.

---

## Results
This project helped me practice explaining my findings step-by-step and documenting my thought process. I wrote an introduction and conclusion summarizing the key insights and provided suggestions for Instacart to consider, such as:

- Highlighting frequently reordered products  
- Optimizing recommendations based on time-of-day patterns  
- Improving navigation for high-traffic aisles and departments  

Please have a look at the Jupyter Notebook included for a full description of results.
