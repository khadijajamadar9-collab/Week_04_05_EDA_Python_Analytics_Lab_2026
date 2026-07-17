# Report Template - P05: Visual EDA: Charts That Explain Data

## 1. Objective

Write the practical objective in 3-4 lines.

The objective of this practical is to perform Exploratory Data Analysis (EDA) using visualizations to understand the distribution, comparison, trends, and relationships in retail sales data. Different statistical charts such as histograms, bar charts, and scatter plots are used to identify patterns and support data-driven decision making. The analysis also helps in detecting possible business insights and data limitations.

## 2. Dataset Used

- Dataset file:retail_operations_messy.csv
- Number of rows:9800
- Number of columns:18
- Key columns:Order ID, Customer ID, Customer Name, Product Name, Category, Sales

## 3. Method

Explain the steps you followed. Mention the Python libraries used.

The dataset was loaded using Pandas and analyzed with Matplotlib and Seaborn. A histogram, bar chart, and scatter plot were created to visualize the data. The charts were saved in the outputs/ folder, and the results were interpreted to draw meaningful conclusions.

## 4. Code and Outputs

Paste important code snippets or screenshots. Add tables/charts from `outputs/`.

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv("../00_Shared_Datasets/raw/retail_operations_messy.csv")
```

```python
# Histogram
plt.hist(df["Sales"])
plt.savefig("outputs/sales_distribution.png")

# Bar Chart
df.groupby("Category")["Profit"].sum().plot(kind="bar")
plt.savefig("outputs/profit_by_category.png")

# Scatter Plot
plt.scatter(df["Discount"], df["Profit"])
plt.savefig("outputs/discount_vs_profit.png")
```

The generated outputs are:

* `sales_distribution.png`
* `profit_by_category.png`
* `discount_vs_profit.png`


## 5. Statistical Interpretation

Explain the meaning of the numbers, not only the code output.

The sales distribution shows where most sales values are concentrated and whether there are any unusually high or low sales. The profit by category chart identifies the categories that generate the highest and lowest profit. The discount versus profit scatter plot helps determine whether increasing discounts affects profit positively or negatively.

## 6. Conclusion

Write a decision-ready conclusion using this pattern:

- The main finding is:that the charts reveal the sales distribution, category-wise profit, and the relationship between discount and profit.
- The evidence is:the histogram, bar chart, and scatter plot generated during the analysis.
- This matters because:these insights help businesses make better pricing and profit-related decisions.
- One limitation is:that missing values or data quality issues may affect the accuracy of the analysis.
- My recommendation is:to monitor sales and discount trends regularly and use the insights to improve profitability.
