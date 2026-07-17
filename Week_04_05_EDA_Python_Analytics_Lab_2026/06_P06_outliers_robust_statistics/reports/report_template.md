# Report Template - P06: Outlier Detection and Robust Statistics

## 1. Objective

Write the practical objective in 3-4 lines.

The objective of this practical is to identify extreme values (outliers) in the retail operations dataset using statistical techniques such as the Interquartile Range (IQR) method and z-score analysis. It also aims to evaluate the effect of outliers on summary statistics by comparing the mean and median, and to determine whether the detected outliers should be removed, capped using winsorization, or retained based on evidence from the analysis.

## 2. Dataset Used

- Dataset file:retail_operations_messy.csv
- Number of rows:9800
- Number of columns:18
- Key columns:Order ID, Customer ID, Customer Name, Product Name, Category, Sales

## 3. Method

Explain the steps you followed. Mention the Python libraries used.

The dataset was loaded using Pandas and explored to identify outliers. The IQR method and z-score were used to detect extreme values. The mean and median were compared to understand the impact of outliers, and a boxplot was created using Matplotlib. Finally, the results were saved as the required output files.

Python libraries used: Pandas, NumPy, SciPy, and Matplotlib.

## 4. Code and Outputs

Paste important code snippets or screenshots. Add tables/charts from `outputs/`.

import pandas as pd
import matplotlib.pyplot as plt
from scipy.stats import zscore
from scipy.stats.mstats import winsorize


df = pd.read_csv("../00_Shared_Datasets/raw/retail_operations_messy.csv")


Q1 = df["Profit"].quantile(0.25)
Q3 = df["Profit"].quantile(0.75)
IQR = Q3 - Q1

lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

outliers = df[(df["Profit"] < lower) | (df["Profit"] > upper)]

df["z_score"] = zscore(df["Profit"])
outliers_z = df[df["z_score"].abs() > 3]


print("Mean:", df["Profit"].mean())
print("Median:", df["Profit"].median())

df["Profit_Winsorized"] = winsorize(df["Profit"], limits=[0.05, 0.05])


outliers.to_csv("outputs/outlier_table.csv", index=False)

plt.figure(figsize=(8,5))
plt.boxplot(df["Profit"])
plt.title("Profit Boxplot")
plt.ylabel("Profit")
plt.savefig("outputs/profit_boxplot.png")
plt.show()


## 5. Statistical Interpretation

Explain the meaning of the numbers, not only the code output.

The analysis identified several extreme values in the **Profit** column using the IQR and z-score methods. The mean was more affected by these outliers than the median, showing that the median is a more reliable measure of central tendency when extreme values are present. The boxplot also confirmed the presence of outliers, indicating that these values should be reviewed before deciding whether to remove, cap, or retain them.

## 6. Conclusion

Write a decision-ready conclusion using this pattern:

- The main finding is:that the dataset contains outliers in the Profit column.
- The evidence is:the IQR and z-score results, along with the profit boxplot and outlier table.
- This matters because:outliers can affect the mean and lead to misleading analysis.
- One limitation is:that statistical methods cannot determine whether an outlier is a valid business value or a data error.
- My recommendation is:to review the outliers individually and use winsorization or remove only those that are confirmed to be incorrect.