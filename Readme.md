# Telecom Customer Churn Analysis

### Exploratory Data Analysis and Statistical Hypothesis Testing Using R

## 1. Project Overview

Customer churn is an important challenge in the telecommunications industry. Understanding why customers discontinue their services helps businesses identify customer behaviour patterns and develop effective retention strategies.

This project investigates customer churn using the IBM Telco Customer Churn dataset. It applies Exploratory Data Analysis (EDA), statistical analysis and data visualisation to examine the relationship between customer churn and selected variables, including monthly charges, customer tenure, contract type and gender.

The project focuses on identifying meaningful patterns and statistically examining relationships within the customer data.

## 2. Project Objectives

- Explore customer characteristics and identify patterns associated with customer churn.
- Examine differences in monthly charges between customers who churned and those who remained.
- Investigate the relationship between customer tenure and churn.
- Analyse whether contract type is associated with customer churn.
- Examine whether gender is associated with customer churn.
- Interpret statistical findings and develop data-driven customer retention insights.

## 3. Dataset Description

**Dataset:** IBM Telco Customer Churn

The dataset contains 7,043 customer records and 33 variables in the version used for this project.

Selected variables include:

- **TenureMonths:** Number of months a customer has remained with the company.
- **MonthlyCharges:** Monthly amount charged to the customer.
- **Contract:** Customer's contract type.
- **ChurnLabel:** Indicates whether the customer discontinued the service.
- **ChurnValue:** Numerical representation of churn status.
- **Gender:** Customer gender.

## 4. Technologies and Tools

- **Programming Language:** R
- **Data Manipulation:** dplyr
- **Data Visualisation:** ggplot2
- **Statistical Analysis:** R statistical testing functions
- **Reporting:** R Markdown and HTML

## 5. Project Methodology

### 5.1 Data Preparation

The dataset was examined and relevant variables were selected for analysis. Numerical and categorical variables were handled according to their data types to support subsequent statistical analysis.

### 5.2 Exploratory Data Analysis (EDA)

Exploratory analysis was conducted to understand customer characteristics and identify differences between churned and retained customers.

The analysis included:

- Descriptive statistics.
- Frequency distributions.
- Monthly charge distributions.
- Customer tenure comparisons.
- Contract type comparisons.
- Churn distribution analysis.

### 5.3 Data Visualisation

Visualisations were used to communicate customer behaviour and identify patterns.

Techniques included:

- Histograms.
- Boxplots.
- Density plots.
- Bar charts.
- Mosaic plots.
- Scatterplots.

### 5.4 Statistical Hypothesis Testing

Statistical tests were used to investigate relationships between selected customer characteristics and churn.

The research areas included:

1. Monthly charges and customer churn.
2. Customer tenure and customer churn.
3. Contract type and customer churn.
4. Gender and customer churn.

The coursework analyses include independent-sample comparisons, Chi-square tests and ANOVA/Tukey analysis as documented in the respective submissions.

## 6. Key Findings

The analysis identified several important patterns:

- The overall customer churn rate was approximately 26.54%.
- Customers who churned had higher average monthly charges than customers who remained.
- Customers who churned had shorter average tenure.
- Contract type showed a strong association with customer churn.
- Gender did not show a statistically significant association with churn in the reported analysis.

### Contract Type and Churn

Observed churn rates:

| Contract Type | Churn Rate |
|---|---:|
| Month-to-month | 42.71% |
| One year | 11.27% |
| Two year | 2.83% |

These findings indicate that contract type is an important factor to investigate when examining customer retention.

*Note: Statistical associations do not establish causation.*

## 7. Project Files

The repository contains the original coursework outputs and final project documentation.

| File | Description |
|---|---|
| CW01.html | First coursework analysis and visualisations |
| CW02.html | Second coursework analysis and statistical testing |
| Customer_Churn_Analysis_Report.pdf | Final project report documenting methodology and findings |

## 8. Conclusion

This project demonstrates the application of R programming, exploratory data analysis, statistical hypothesis testing and data visualisation to a telecommunications customer churn dataset.

The findings highlight differences in monthly charges and customer tenure between churned and retained customers, as well as the association between contract type and churn.

The analysis provides an understanding of how statistical techniques can be used to explore customer behaviour and support evidence-based customer retention decisions.

## 9. Individual Contribution

I independently completed the analytical work involved in this project, including data preparation, exploratory data analysis, R programming, statistical hypothesis testing, data visualisation, interpretation of findings and preparation of the final report.

## 10. Author

**Fathima Imam**

GitHub: https://github.com/imaamfathima8-bit