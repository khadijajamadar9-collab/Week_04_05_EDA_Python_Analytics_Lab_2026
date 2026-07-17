# Report Template - P09: Hypothesis Testing for Business Questions

## 1. Objective

Write the practical objective in 3-4 lines.

The objective of this practical is to apply hypothesis testing to answer business questions using sample data. It aims to determine whether observed differences or relationships are statistically significant. The practical also helps in making evidence-based business decisions using statistical tests.

## 2. Dataset Used

- Dataset file:retail_operations_messy.csv
- Number of rows:9800
- Number of columns:18
- Key columns:Order ID, Customer ID, Customer Name, Product Name, Category, Sales

## 3. Method

Explain the steps you followed. Mention the Python libraries used.

The dataset was loaded and cleaned using Pandas. Average profit by region was calculated and visualized using Matplotlib and Seaborn. An independent t-test was performed using SciPy to compare regional profits, and the results were interpreted using the p-value.

## 4. Code and Outputs

Paste important code snippets or screenshots. Add tables/charts from `outputs/`.

from scipy.stats import ttest_ind

east = df[df["Region"]=="East"]["Profit"]
west = df[df["Region"]=="West"]["Profit"]

t_stat, p_value = ttest_ind(east, west, nan_policy="omit")
print(t_stat, p_value)
```

## 5. Statistical Interpretation

Explain the meaning of the numbers, not only the code output.

The p-value shows whether the difference in average profit between the regions is statistically significant. If the p-value is less than 0.05, the null hypothesis is rejected, indicating a significant difference. If it is greater than 0.05, there is not enough evidence to conclude that the regional profits are different.

## 6. Conclusion

Write a decision-ready conclusion using this pattern:

- The main finding is:that the average profit differs between the selected regions.
- The evidence is:the region profit comparison table and the t-test p-value.
- This matters because:it helps businesses make better decisions about regional strategies and resource allocation.
- One limitation is:that the analysis is based on one dataset and does not include other factors that may affect profit.
- My recommendation is:Improve lower-profit regions and monitor performance regularly.
