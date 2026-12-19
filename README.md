# 📊 Telco Customer Churn Analysis & Prediction

<p align="center">
  <img src="https://img.shields.io/badge/Data_Science-Project-2563EB?style=for-the-badge">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Machine_Learning-FF6F00?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Completed-16A34A?style=for-the-badge">
</p>

<h3 align="center">Turning Customer Data into Meaningful Business Insights</h3>

<p align="center">
  A Data Science project focused on understanding customer behavior,
  analyzing churn patterns, and predicting customer attrition
  using data analysis and machine learning techniques.
</p>

---

# 📌 01. Project Overview

Customer churn is one of the major challenges facing telecommunications companies.

Losing customers directly affects revenue, profitability, and long-term business growth.

This project explores the factors influencing customer churn through a complete Data Science workflow, starting with raw data preparation and exploratory analysis, followed by machine learning model development and evaluation.

Our goal is to transform raw customer information into meaningful insights that support better business decisions and customer retention strategies.

# 🎯 02. Project Objectives

- Understand customer demographics and service usage.
- Identify the main factors associated with customer churn.
- Analyze relationships between customer tenure and monthly charges.
- Perform data cleaning and preprocessing.
- Explore customer behavior through visualizations.
- Build a machine learning classification model.
- Evaluate model performance using appropriate metrics.
- Provide actionable business recommendations.

# 📂 03. Dataset Description

**Dataset:** IBM Telco Customer Churn Dataset

The dataset contains telecommunications customer information, including:

| Category | Description |
|---|---|
| Customer Information | Gender, senior citizen status, dependents |
| Account Information | Tenure, contract type, payment method |
| Services | Internet, phone, and additional services |
| Financial Information | Monthly Charges, Total Charges |
| Target Variable | Churn (Yes / No) |

The original dataset was inspected, cleaned, and prepared before being used for analysis and modeling.

# 🧹 04. Data Cleaning & Preprocessing

Data quality is an essential step before performing any analysis.

The preprocessing stage included:

- Inspecting dataset structure and data types.
- Identifying missing and inconsistent values.
- Converting numerical columns into appropriate formats.
- Removing unnecessary columns.
- Preparing categorical variables for analysis.
- Separating features and target variables.

**Result:** A cleaned and structured dataset ready for exploratory analysis and machine learning.

# 📊 05. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was conducted to discover patterns and understand the relationship between customer characteristics and churn behavior.

## 5.1 Customer Churn Distribution

<p align="center">
  <img src="./download.png" width="100%" alt="Customer Churn Distribution">
</p>

**Analysis & Insights**

- Most customers continue using the company's services.
- A significant proportion of customers discontinue their subscriptions.
- Customer churn represents an important challenge for the business.

**Business Insight:** Understanding the characteristics of customers who leave is essential for developing effective retention strategies.

---

## 5.2 Customer Tenure vs Churn

<p align="center">
  <img src="./download%20%281%29.png" width="100%" alt="Customer Tenure vs Churn">
</p>

**Analysis & Insights**

- Customers who leave generally have shorter subscription periods.
- Customers who remain tend to have longer relationships with the company.
- New customers appear to be more vulnerable to churn.

**Business Insight:** Improving the onboarding experience and providing early engagement offers can help reduce customer attrition.

---

## 5.3 Monthly Charges vs Churn

<p align="center">
  <img src="./download%20%282%29.png" width="100%" alt="Monthly Charges vs Churn">
</p>

**Analysis & Insights**

- Customers who leave generally show higher monthly charges.
- Customers who stay tend to have lower monthly charges.
- Pricing and perceived service value may influence customer decisions.

**Business Insight:** Reviewing pricing plans and providing suitable service packages may improve customer satisfaction and retention.

---

# 🤖 06. Machine Learning & Model Evaluation

After completing data preparation and exploratory analysis, a classification approach was used to predict customer churn.

The model aims to distinguish between:

- Customers who are likely to stay.
- Customers who are likely to leave.

Model performance was evaluated using a confusion matrix.

## 6.1 Confusion Matrix

<p align="center">
  <img src="./download%20%283%29.png" width="100%" alt="Machine Learning Confusion Matrix">
</p>

**Confusion Matrix Results**

| Metric | Value |
|---|---:|
| True Negatives (TN) | 860 |
| False Positives (FP) | 173 |
| False Negatives (FN) | 174 |
| True Positives (TP) | 200 |

**Model Performance**

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 75.34% |
| Precision | 53.62% |
| Recall | 53.48% |
| F1-Score | 53.55% |

**Interpretation**

- **True Negatives:** Customers correctly predicted to stay.
- **True Positives:** Customers correctly predicted to leave.
- **False Positives:** Customers predicted to leave but actually stayed.
- **False Negatives:** Customers who left but were predicted to stay.

**Evaluation Insight:**

The model achieved 75.34% accuracy. However, its recall indicates that further improvements are needed to identify a larger proportion of customers at risk of leaving.

# 💡 07. Key Business Findings

Based on the exploratory analysis and model evaluation:

1. Customer tenure is an important factor associated with churn.
2. Customers with higher monthly charges tend to show greater churn risk.
3. Early customer engagement is important for long-term retention.
4. Predictive analytics can help businesses identify customers who may leave.
5. Data-driven retention strategies can support better customer relationship management.

# 🚀 08. Business Recommendations

Based on the findings, the following recommendations can help improve customer retention:

- Introduce special offers for new customers.
- Develop loyalty programs for long-term customers.
- Review pricing strategies and service packages.
- Identify high-risk customers using predictive models.
- Improve customer support and service quality.
- Monitor customer behavior regularly.

# 🛠️ 09. Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Data analysis and machine learning |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and model evaluation |
| Jupyter Notebook | Development and experimentation |

# 📁 10. Project Structure

```text
Data-Science-Project/
│
├── DS_Project.ipynb
├── DS_Project_Report.pdf
├── Data_Science_Presentation.html
├── README.md
│
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── Telco_Customer_Churn_Cleaned.csv
│
├── download.png
├── download (1).png
├── download (2).png
└── download (3).png
```

# 👥 11. Meet Our Team

<p align="center">
  <b>THE PEOPLE BEHIND THE PROJECT</b>
  <br>
  <i>Collaborating to turn data into meaningful insights.</i>
</p>

<table width="100%">
  <tr>
    <td align="center" width="50%">
      <h3>👨‍💻 Hossam Hisham</h3>
      <sub>Data Science Project Team</sub>
    </td>
    <td align="center" width="50%">
      <h3>👨‍💻 Assam Mostafa</h3>
      <sub>Data Science Project Team</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>👨‍💻 Mohamed Omar</h3>
      <sub>Data Science Project Team</sub>
    </td>
    <td align="center">
      <h3>👩‍💻 Farida Omar</h3>
      <sub>Data Science Project Team</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <h3>👩‍💻 Rana Diaa</h3>
      <sub>Data Science Project Team</sub>
    </td>
  </tr>
</table>

# 🎓 12. Academic Information

<p align="center">
  <b>Faculty of Computers and Artificial Intelligence</b>
  <br>
  Beni-Suef University
  <br>
  Information Systems (IS)
  <br><br>
  <b>Project Domain:</b> Data Science & Machine Learning
  <br>
  <b>Year:</b> 2026
</p>

---

<p align="center">
  <h3>✨ Turning Data into Decisions</h3>
  <b>Data Science Project | 2026</b>
  <br>
  Made with dedication and teamwork.
</p>
