# Report Template - P01: Data Intake, Schema Reading and Data Dictionary

## 1. Objective

Write the practical objective in 3-4 lines.
The objective of this practical is to understand the dataset structure, identify data types, unique values, and missing values, and prepare a data dictionary before further analysis.

## 2. Dataset Used

- Dataset file: retail_operations_messy.csv
- Number of rows:9800
- Number of columns:18
- Key columns: Order ID, Customer ID, Customer Name, Product Name, Category, Sales

## 3. Method

Explain the steps you followed. Mention the Python libraries used.
The dataset was loaded using the Pandas library. The data types, unique values, and missing values were analyzed. A data dictionary and schema audit were generated and the results were saved in the outputs folder.

## 4. Code and Outputs

Paste important code snippets or screenshots. Add tables/charts from `outputs/`.
Important code snippets and output screenshots are included from the notebook. The generated files (data_dictionary.csv and schema_audit.csv) were saved in the outputs folder.


## 5. Statistical Interpretation

Explain the meaning of the numbers, not only the code output.
The dataset contains 9800 rows and 18 columns. It includes different data types and some missing values. This information helps understand the dataset structure and prepares it for further analysis.

## 6. Conclusion

Write a decision-ready conclusion using this pattern:

- The main finding is:that the dataset contains multiple data types and some missing values.
- The evidence is:the generated schema audit and data dictionary.
- This matters because:understanding the dataset improves data quality and analysis.
- One limitation is:is the presence of missing or inconsistent values.
- My recommendation is:to clean and validate the dataset before further analysis.
