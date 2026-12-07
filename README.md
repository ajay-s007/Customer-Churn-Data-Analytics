Customer Churn Data Quality and Exploratory Analysis

Project Overview

This project focuses on customer churn data quality assessment, data validation, cleaning, and exploratory data analysis (EDA).

The goal is to identify customer groups that may need attention and provide data-driven recommendations to reduce customer churn.

Objectives

- Inspect dataset structure and data types.
- Identify missing values and duplicate records.
- Detect potential outliers using the IQR method.
- Validate customer data.
- Perform exploratory data analysis.
- Identify churn patterns and business insights.

Tools and Technologies

- Python
- Google Colab
- Pandas
- Matplotlib
- Jupyter Notebook

Dataset

The project uses a small synthetic customer churn dataset containing 15 customer records and 11 columns.

Data Quality Results

- Total records: 15
- Total columns: 11
- Missing values: 0
- Duplicate rows: 0
- Duplicate Customer IDs: 0
- Detected numeric outliers: 0
- Invalid values in checked numeric fields: 0

No cleaning changes or row deletions were required because the validation checks passed.

Key Findings

- Total customers: 15
- Churned customers: 7
- Retained customers: 8
- Churn rate: 46.67%
- Average support tickets for churned customers: 4.29
- Average support tickets for retained customers: 1.00
- Average tenure of churned customers: 7 months
- Average tenure of retained customers: 29.13 months

All 7 month-to-month customers in this sample churned. No churn was observed among the one-year and two-year contract customers in this small dataset.

Recommendations

1. Review month-to-month customers and understand their reasons for leaving.
2. Monitor customers with frequent support tickets.
3. Improve customer support response and resolution.
4. Track customer retention and churn regularly.

Limitations

This analysis uses only 15 synthetic customer records. The findings are descriptive and do not establish causation or predict future churn. A larger real-world dataset is needed for stronger conclusions.

Project Files

- "Customer_Churn_Analysis.ipynb" – Analysis notebook
- "Cleaned_Customer_Churn.csv" – Validated dataset
- "Customer_Churn_Data_Quality_Analysis_Report.pdf" – Project report

Author

Ajay S
B.E. Computer Science and Engineering
Mahendra College of Engineering
