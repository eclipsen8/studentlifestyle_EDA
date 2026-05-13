# Student Depression and Lifestyle: Statistical Data Analysis

## Project Overview
This repository contains a comprehensive statistical analysis of the relationship between student lifestyle habits, academic performance, and mental well-being. Using a dataset of 100,000 university students, the project explores how factors like sleep, study hours, and social media usage correlate with CGPA and depression levels.

## Key Research Questions
* Do lifestyle habits (sleep, study, physical activity) significantly impact stress or depression?
* Is there a gender-based difference in depression indicators?
* Can academic performance and lifestyle factors predict student stress levels?

## Methodology
The analysis follows a structured data science workflow:
1.  **Exploratory Data Analysis (EDA):** Visualization of sleep distributions, stress vs. CGPA, and depression trends.
2.  **Hypothesis Testing:**
    * **One-sample t-test:** Comparing average sleep to recommended hours.
    * **Two-sample t-test:** Analyzing CGPA differences between depressed and non-depressed students.
    * **Paired t-test:** Comparing study time vs. social media consumption.
    * **ANOVA & Correlation:** Examining links between stress, gender, and depression.
3.  **Regression Analysis:**
    * **Ordinary Least Squares (OLS):** Modeling CGPA variation.
    * **Multiple Logistic Regression:** Predicting the probability of depression based on lifestyle factors.

## Technologies Used
* **Python:** Main programming language.
* **Pandas:** Data manipulation and cleaning.
* **SciPy / Statsmodels:** Statistical testing and regression modeling.
* **Matplotlib / Seaborn:** Data visualization.

## Main Findings
* Students' average sleep generally aligns with the 7-hour recommendation.
* A significant link exists between depression and lower academic performance (CGPA).
* While some factors show statistical significance, lifestyle variables often have limited individual predictive power, suggesting a more complex interplay of mental health factors.

## Academic Context
* **Course:** Statistics and Data Science 1
* **Institution:** Astana IT University (AITU)
* **Author:** Nazar Nurzhankyzy (Group BDA 2409)
* **Instructor:** Dilnaz Omarova
