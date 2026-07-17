# Report Template - P10: Final EDA Story, Report and Recommendation

## 1. Objective

Write the practical objective in 3-4 lines.

The objective of this Exploratory Data Analysis (EDA) is to examine the retail operations dataset to identify key patterns, trends, and data quality issues that may affect business performance. The analysis aims to summarize sales, profit, customer, and product information using statistical methods and visualizations. The findings will provide evidence-based insights to support informed decision-making and recommend actions for improving retail operations.

## 2. Dataset Used

- Dataset file:retail_operations_messy.csv
- Number of rows:9800
- Number of columns:18
- Key columns:Order ID, Customer ID, Customer Name, Product Name, Category, Sales

## 3. Method

Explain the steps you followed. Mention the Python libraries used.

The dataset was loaded and cleaned using Pandas by handling missing values, duplicates, and incorrect data types. NumPy was used for numerical calculations, while Matplotlib, Seaborn, and Plotly Express were used to create charts and visualize trends and relationships in the data.

## 4. Code and Outputs

Paste important code snippets or screenshots. Add tables/charts from `outputs/`.

```python
# Load dataset
df = pd.read_csv("../00_Shared_Datasets/raw/retail_operations_messy.csv")

# Check missing values
df.isnull().sum()

# Remove duplicates
df = df.drop_duplicates()

# Summary statistics
df.describe()
```
## 5. Statistical Interpretation

Explain the meaning of the numbers, not only the code output.

The analysis shows the main trends and patterns in the retail data. The summary statistics describe the distribution of sales and profit, while the charts highlight the best-performing categories and regions. These insights help identify areas for improvement and support better business decisions.

## 6. Conclusion

Write a decision-ready conclusion using this pattern:

- The main finding is:that sales and profit vary across product categories and regions.
- The evidence is:the summary statistics and charts created during the EDA.
- This matters because:the summary statistics and charts created during the EDA.
- One limitation is:that the dataset may contain missing information and only represents past data.
- My recommendation is:to focus on profitable products and regions while improving data quality for future analysis.
