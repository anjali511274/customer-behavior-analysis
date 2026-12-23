# Customer Shopping Behavior Analysis

## Overview
End-to-end retail customer analytics project analyzing shopping patterns across demographics, product categories, discounts, shipping methods, and subscription status using Python, MySQL, and Power BI.

## Dataset
- **Raw file:** `customer_shopping_behavior.csv` (`3,900` customer records)
- **Cleaned file:** `customer_cleaned.csv`
- **Key fields:** `customer_id`, `age`, `gender`, `item_purchased`, `category`, `purchase_amount`, `review_rating`, `subscription_status`, `shipping_type`, `discount_applied`, `previous_purchases`, and `frequency_of_purchases`

## Tools & Workflow
- **Python (`cust_shopping_behavior.ipynb`):** Standardized columns to `snake_case`, imputed 37 missing `review_rating` values using each category's median, engineered `age_group` (4 quantile buckets) and numeric `purchase_frequency_days`, and dropped the redundant `promo_code_used` column.
- **SQL (`customer_behavior_queries.sql`):** Answered 10 business questions in MySQL covering revenue by gender and age group, discount-driven products, shipping spend, subscriber vs. non-subscriber revenue, customer segmentation (`New`, `Returning`, `Loyal`), and top 3 items per category using CTEs and `ROW_NUMBER()`.
- **Power BI (`customer_behavior_dashboard.pbix`):** Built an interactive dashboard tracking customer count, average purchase amount (USD), and average review rating with slicers for subscription status, gender, category, and shipping type.

## Dashboard
Download and open `customer_behavior_dashboard.pbix` in Power BI Desktop to explore revenue and sales across categories, age groups, and customer filters.

## Results & Recommendations
- Convert repeat non-subscribers into subscribers with targeted perks.
- Highlight top-rated products in campaigns and review margin impact on heavily discounted items.
- Promote faster shipping options where average order value is higher, and tailor campaigns around top-performing age groups.

