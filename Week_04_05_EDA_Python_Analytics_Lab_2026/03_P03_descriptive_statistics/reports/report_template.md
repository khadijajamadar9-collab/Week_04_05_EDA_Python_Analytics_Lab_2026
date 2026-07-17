# Report Template - P03: Descriptive Statistics and Distribution Reading

## 1. Objective

Write the practical objective in 3-4 lines.

The objective of this practical is to analyze the numeric data using descriptive statistics such as mean, median, mode, standard deviation, quartiles, and IQR. This helps understand the data distribution and identify normal, high, low, and unusual values.


## 2. Dataset Used

- Dataset file:retail_operations_messy.csv
- Number of rows:9800
- Number of columns:18
- Key columns:Order ID, Customer ID, Customer Name, Product Name, Category, Sales

## 3. Method

Explain the steps you followed. Mention the Python libraries used.

The dataset was loaded using Pandas. The numeric columns were selected and descriptive statistics such as mean, median, mode, standard deviation, quartiles, and IQR were calculated. The results were analyzed and saved in the outputs folder. The Python libraries used were Pandas, NumPy, Matplotlib, and Seaborn.

## 4. Code and Outputs

Paste important code snippets or screenshots. Add tables/charts from `outputs/`.

import pandas as pd

df = pd.read_csv("../00_Sh
ared_Datasets/raw/retail_operations_messy.csv")
df.head()


## 5. Statistical Interpretation

Explain the meaning of the numbers, not only the code output.

The mean and median show the average and central values of the data. The standard deviation indicates how much the values are spread out from the average. The quartiles and IQR show the distribution of the data and help identify outliers or unusual values. These statistics provide a clear understanding of the overall pattern and variation in the dataset.

## 6. Conclusion

Write a decision-ready conclusion using this pattern:

- The main finding is:that the numeric data contains normal variation and some unusual values.
- The evidence is:the mean, median, standard deviation, quartiles, and IQR calculated from the dataset.
- This matters because:it helps understand the data distribution and supports better decision-making.
- One limitation is:that missing values and outliers may affect the accuracy of the analysis.
- My recommendation is:to clean the data and investigate the unusual values before performing further analysis.
