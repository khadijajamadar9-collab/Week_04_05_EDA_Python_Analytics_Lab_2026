# Report Template - P07: Correlation, Covariance and Relationship Mapping

## 1. Objective

Write the practical objective in 3-4 lines.

The objective of this practical is to analyze the relationships between numerical variables in the retail operations dataset using correlation and covariance. The analysis aims to identify variables that move together, measure the strength and direction of their relationships, and visualize these relationships using a correlation heatmap and scatter plots. It also emphasizes that correlation does not imply causation and highlights the possible influence of confounding variables on the observed relationships.

## 2. Dataset Used

-Dataset file:retail_operations_messy.csv
- Number of rows:9800
- Number of columns:18
- Key columns:Order ID, Customer ID, Customer Name, Product Name, Category, Sales

## 3. Method

Explain the steps you followed. Mention the Python libraries used.

The dataset was loaded using pandas and numerical columns were selected for analysis. Correlation and covariance matrices were calculated, and a correlation heatmap was created using matplotlib. The results were saved and interpreted to identify relationships between variables.

## 4. Code and Outputs

Paste important code snippets or screenshots. Add tables/charts from `outputs/`.

```python
numeric_df = df.select_dtypes(include="number")
correlation_matrix = numeric_df.corr()
covariance_matrix = numeric_df.cov()

correlation_matrix.to_csv("outputs/correlation_matrix.csv")

plt.imshow(correlation_matrix, cmap="coolwarm")
plt.colorbar()
plt.savefig("outputs/correlation_heatmap.png")
```
* `correlation_matrix.csv`
* `correlation_heatmap.png`
* `relationship_notes.md`


## 5. Statistical Interpretation

Explain the meaning of the numbers, not only the code output.

The correlation values show the strength and direction of the relationship between numerical variables. Values close to +1 indicate a strong positive relationship, values close to −1 indicate a strong negative relationship, and values near 0 indicate little or no linear relationship. The covariance values show whether variables move together in the same or opposite direction, but correlation is more useful for comparing the strength of relationships.

## 6. Conclusion

Write a decision-ready conclusion using this pattern:

The main finding is: Some numerical variables have strong positive or negative relationships, while others show weak or no correlation.
The evidence is: The correlation matrix, covariance matrix, and correlation heatmap generated during the analysis.
This matters because: Understanding these relationships helps identify patterns and supports better business decision-making.
One limitation is: Correlation does not imply causation, and hidden (confounding) variables may influence the results.
My recommendation is: Further investigate strongly correlated variables using regression or additional analysis before making business decisions.