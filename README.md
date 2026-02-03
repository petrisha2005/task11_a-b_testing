📊 Task 11 – A/B Testing Analysis

1. Objective
The objective of this task is to perform A/B testing to compare the performance of two versions (Control and Treatment) using an E-commerce conversion dataset, and to make a data-driven recommendation based on statistical analysis.

2.Dataset
Dataset Used: Udacity E-commerce A/B Test Dataset
Source: Udacity Data Analyst Nanodegree Project
Description:
The dataset contains user-level data where users are randomly assigned to either a control group or a treatment group, along with whether they converted or not.

3.Key Columns:
user_id – Unique identifier for each user
group – Control or Treatment group
landing_page – Old page or New page
converted – Conversion outcome (1 = Yes, 0 = No)

4.Tools & Libraries Used
Python
pandas – Data manipulation and aggregation
scipy.stats – Chi-Square hypothesis testing
seaborn & matplotlib – Data visualization

 5.Methodology
1. Data Loading & Cleaning
Loaded the dataset using pandas
Verified group distribution and conversion values
2. Hypothesis Formulation
Null Hypothesis (H₀):
There is no significant difference in conversion rates between the control and treatment groups.
Alternative Hypothesis (H₁):
There is a significant difference in conversion rates between the control and treatment groups.
3. Conversion Rate Calculation
Conversion rates were calculated using the mean of the converted column for each group.
4. Statistical Test
Chi-Square Test was used because:
The data is categorical (converted vs not converted)
The goal is to compare proportions between two groups
5. Visualization
A bar chart was used to visually compare conversion rates between the control and treatment groups.

 6.Results
Conversion rates for both groups were summarized in ab_test_summary.csv
Statistical significance was evaluated using the p-value from the Chi-Square test
