# Report Template - P04: Categorical Analysis, Grouping and Pivot Tables

## 1. Objective

Write the practical objective in 3-4 lines.

The objective of this practical is to analyze retail sales data using categorical analysis techniques. The analysis uses groupby, pivot tables, and aggregation to compare sales, profit, and quantity across different regions, product categories, and sales channels. The goal is to identify performance patterns, rank business segments, and generate insights that support better business decision-making.


## 2. Dataset Used

- Dataset file:retail_operations_messy.csv
- Number of rows:9800
- Number of columns:18
- Key columns:Order ID, Customer ID, Customer Name, Product Name, Category, Sales

## 3. Method

Explain the steps you followed. Mention the Python libraries used.

The retail dataset was loaded into a pandas DataFrame using Python. The data was inspected to understand its structure and identify the required categorical columns. The groupby() function was used to summarize Sales, Profit, and Quantity by Region, Category, and Channel. Pivot tables were created using pivot_table() to compare these categories efficiently, and aggregation functions such as sum() and mean() were applied where required. The results were ranked to identify the best and worst performing groups. Finally, the pivot tables were exported as CSV files to the outputs/ folder.

## 4. Code and Outputs

Paste important code snippets or screenshots. Add tables/charts from `outputs/`.

import pandas as pd

df = pd.read_csv("../00_Shared_Datasets/raw/retail_operations_messy.csv")

pivot_region = pd.pivot_table(
    df,
    values=["Sales", "Profit", "Quantity"],
    index="Region",
    aggfunc="sum"
)

pivot_category = pd.pivot_table(
    df,
    values=["Sales", "Profit", "Quantity"],
    index="Category",
    aggfunc="sum"
)

pivot_channel = pd.pivot_table(
    df,
    values=["Sales", "Profit", "Quantity"],
    index="Channel",
    aggfunc="sum"
)
pivot_region.to_csv("outputs/pivot_region.csv")
pivot_category.to_csv("outputs/pivot_category.csv")
pivot_channel.to_csv("outputs/pivot_channel.csv")

## 5. Statistical Interpretation

Explain the meaning of the numbers, not only the code output.

The pivot tables show the total Sales, Profit, and Quantity for each Region, Category, and Channel. Higher values indicate better performance, while lower values show areas that may need improvement. This analysis helps identify the best-performing business segments and supports better business decisions.

## 6. Conclusion

Write a decision-ready conclusion using this pattern:

- The main finding is:Sales, profit, and quantity are different across regions, categories, and channels.
- The evidence is:The pivot tables show the performance of each group.
- This matters because:It helps the business find strong and weak areas.
- One limitation is:The analysis uses only the given dataset.
- My recommendation is:Focus on improving weak areas and maintain strong-performing segments.