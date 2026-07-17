# Report Template - P08: Sampling, Standard Error and Confidence Intervals

## 1. Objective

Write the practical objective in 3-4 lines.

The objective of this practical is to understand sampling, standard error, and confidence intervals using a dataset. It aims to estimate population parameters from sample data and measure the accuracy of the estimates. The practical also helps interpret confidence intervals for informed statistical decision-making.

## 2. Dataset Used

- Dataset file:retail_operations_messy.csv
- Number of rows:9800
- Number of columns:18
- Key columns:Order ID, Customer ID, Customer Name, Product Name, Category, Sales

## 3. Method

Explain the steps you followed. Mention the Python libraries used.

The dataset was loaded using pandas and the required sample data was selected. The sample mean, standard error, and confidence interval were calculated using NumPy and SciPy. The results were displayed and interpreted to estimate the population parameter.

## 4. Code and Outputs

Paste important code snippets or screenshots. Add tables/charts from `outputs/`.

## 4. Code and Outputs

**Important Code Snippet:**

```python
import pandas as pd
import numpy as np
from scipy import stats

sample_mean = sample.mean()
standard_error = stats.sem(sample)
confidence_interval = stats.t.interval(
    0.95,
    len(sample)-1,
    loc=sample_mean,
    scale=standard_error
)
```

## 5. Statistical Interpretation

Explain the meaning of the numbers, not only the code output.

The sample mean represents the average value of the selected sample. The standard error measures how accurately the sample mean estimates the population mean, with a smaller value indicating a more reliable estimate. The confidence interval provides a range in which the true population mean is likely to lie with the chosen confidence level. These results help assess the reliability of the sample for making decisions about the population.

## 6. Conclusion

Write a decision-ready conclusion using this pattern:

The main finding is: The sample provides a reliable estimate of the population mean within the calculated confidence interval.
The evidence is: The sample mean, standard error, and 95% confidence interval calculated during the analysis.
This matters because: It helps make reliable decisions about the population without collecting data from every individual.
One limitation is: The accuracy depends on the sample size and whether the sample is representative of the population.
My recommendation is: Use a larger and randomly selected sample to improve the accuracy and reliability of the estimates.