# FUTURE_DS_01 — Business Sales Performance Analytics

**Internship:** Future Interns — Data Science & Analytics Track
**Task:** Task 1 — Business Sales Performance Analytics

## Task Overview
Analyzed the Superstore Sales dataset (9,994 orders, 2014–2017) to identify revenue trends, top-performing and underperforming products, and regional sales/profit performance, then translated findings into actionable business recommendations.

## Tools Used
- Python (pandas, matplotlib) for data cleaning, analysis, and visualization
- Word/PDF for the final client-ready report

## Dataset
`Sample - Superstore.csv` — order-level retail sales data (Sales, Profit, Discount, Category, Region, etc.)

## Key Insights
- **Overall performance:** $2.30M in total sales, $286K profit, 12.5% margin, across 5,009 orders.
- **Seasonality:** Sales peak sharply every November–December; useful for inventory/staffing planning.
- **Product problem area:** Tables lose $17,725 despite $206,965 in sales — the single worst-performing sub-category. Bookcases and Supplies are also net-unprofitable.
- **Best performers:** Copiers, Phones, and Accessories combine strong sales with strong margins.
- **Regional gap:** Central region converts sales to profit least efficiently of the four regions.
- **Discount effect:** Discount rate correlates negatively with profit (-0.22); orders discounted 30%+ collectively lost $135,376.

## Recommendations
1. Re-price or cap discounts on Tables and Bookcases to stop the losses.
2. Set a default discount ceiling around 20%.
3. Review pricing/discount policy in the Central region and in Texas, Ohio, and Pennsylvania specifically.
4. Prioritize Copiers, Phones, and Accessories in marketing and inventory investment.
5. Use the Q4 demand spike for proactive inventory staging.

## Files in this repository
- `Business_Sales_Performance_Analytics.docx` / `.pdf` — full analysis report
- `superstore.csv` — source dataset
- `chart_trend.png`, `chart_subcat.png`, `chart_region.png`, `chart_category.png` — supporting visuals

## Methodology
Data was checked for nulls and duplicates (none found) before analysis. All figures are computed directly from the dataset using pandas; see the report for full detail
