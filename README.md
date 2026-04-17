# 🧪 A/B Testing Project — Recommender System

> Statistical analysis of an A/B test for an international e-commerce platform, evaluating the impact of an improved recommendation system on user behavior and conversion rates across the purchase funnel.

---

## 🛠️ Tools & Technologies

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

---

## 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bladimir-andres-hernandez-a1764a2b7)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:bladimir4hernandez@gmail.com)

---

## 📌 Project Overview

An international e-commerce platform tested a new **recommendation system** to determine whether it improves user conversion rates. This project analyzes the results of the A/B test by evaluating user behavior across the purchase funnel — from product page visits to actual purchases.

The analysis includes data quality validation, funnel analysis, and **statistical hypothesis testing** using a z-test for proportions to determine whether the observed differences are statistically significant.

---

## 🎯 Key Questions Answered

- Does the new recommendation system improve conversion rates?
- How do Groups A and B compare across the purchase funnel?
- Are the differences in conversion statistically significant or due to chance?
- Were there any data quality issues that could affect the validity of the test?

---

## 🔍 Methodology

```
1. Data Loading & Exploration
   - 4 datasets: marketing events, new users, events log, participants

2. Data Cleaning
   - Converted date columns to datetime format
   - Checked for duplicates and null values
   - Detected and removed 441 users who appeared in both groups
     (sample contamination — critical for test validity)

3. Funnel Analysis (product_page → product_cart → purchase)
   - Calculated conversion rates at each funnel stage
   - Compared Group A vs. Group B performance

4. Statistical Hypothesis Testing
   - Z-test for proportions (statsmodels)
   - Significance level: α = 0.05
   - Evaluated p-value to accept or reject the null hypothesis
```

---

## 📊 Key Findings & Conclusions

### 🚨 Data Quality Issue Detected
- **441 users appeared in both groups A and B** — a critical sample contamination problem.
- These users were removed before running the statistical analysis to ensure test validity.

### 🛒 Funnel Analysis
- **Group A** had significantly more visitors but low cart-to-purchase conversion.
- **Group B** had fewer visitors but a **higher page-to-cart conversion rate**, meaning the new recommendation system was more effective at guiding users through the funnel.
- An inconsistency was detected: the number of purchases exceeded cart events in some cases, suggesting possible tracking system failures.

### 📈 Conversion Rates
- **Group A conversion rate: 34.37%**
- **Group B conversion rate: 32.63%**
- Difference: ~1.74 percentage points

### 🧮 Statistical Test Result
- **Z-test p-value: 0.035** (< 0.05 significance level)
- ✅ **The null hypothesis is rejected** — the difference in conversion rates between groups is **statistically significant**.
- Although Group A showed a slightly higher final conversion rate, the funnel analysis revealed that Group B (new recommender system) was more efficient at moving users from product page to cart.

---

## 📁 Project Structure

```
📦 ab-testing-recommender-system
 ┣ 📓 A-B_Testing_Project___Recommender_System.ipynb   # Main notebook
 ┗ 📄 README.md
```

---

⭐ *If you found this project useful, feel free to leave a star!*
