# Blinkit-Sales-Data-Analysis (Data Analysis using Python)

## Project Objective
Blinkit wants to analyze their sales data to understand performance across different outlet types, product categories, and locations. So that, the business team can identify key revenue drivers and optimize their product and outlet strategy for better growth.

## Dataset used
- [Dataset](https://github.com/Git-Salomi/Blinkit-Data-Analysis/blob/main/blinkit_data.csv)

## Questions (KPIs)
- What are the Total Sales, Average Sales, Number of Items Sold, and Average Rating?
- Which Item Type contributes the most to Total Sales?
- How does Fat Content (Low Fat vs Regular) affect Total Sales?
- Which Outlet Location Tier (Tier 1/2/3) generates the highest revenue?
- How do sales vary by Outlet Size (Small, Medium, High)?
- Which Outlet Establishment Year shows the highest sales?
- What is the sales split of Fat Content across different Outlet Location Tiers?

## Process
- Verified data for missing values and inconsistencies, and resolved them.
- Cleaned the `Item Fat Content` column by standardizing inconsistent labels (`LF` → `Low Fat`, `reg` → `Regular`).
- Computed KPIs including Total Sales, Average Sales, Item Count, and Average Rating.
- Created multiple visualizations using Matplotlib and Seaborn to answer each business question.

## Dashboard Interaction
- [View Notebook](https://github.com/Git-Salomi/Blinkit-Data-Analysis/blob/main/Blinkit%20Analysis.ipynb)

## Project Insight
- Low Fat products account for a higher share of sales compared to Regular products.
- Fruits & Vegetables and Snack Foods are among the top-selling item categories.
- Tier 3 outlet locations contribute the highest total sales across all location types.
- Medium-sized outlets generate the largest share of revenue by outlet size.
- Outlets established around 2018 recorded a peak in total sales.

## Final Conclusion
To improve Blinkit's sales performance, focus should be placed on expanding Low Fat product offerings in Tier 3 locations, particularly through Medium-sized outlets. High-performing categories like Fruits & Vegetables and Snack Foods should be prioritized for stocking and promotions. Strategic investment in outlets established post-2015, which show stronger sales momentum, can further drive revenue growth.
