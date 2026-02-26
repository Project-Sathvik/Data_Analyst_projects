📊 Data Analytics Portfolio — Sathvik Kumar Mannem

MS Computer Science · University of Dayton  
📧 mannemsathvikkumar@gmail.com · 🔗 [LinkedIn](www.linkedin.com/in/sathvik-mannem)

---
About This Repository

This portfolio contains three end-to-end data analytics projects demonstrating skills in SQL, Python, Power BI, statistical modeling, and business analysis — built to reflect the type of work I do professionally: taking messy, real-world data and turning it into decisions people can act on.

Each project includes:
- A full Python notebook runnable in Google Colab (no setup required)
- Real data generation, SQL analysis, visualizations, and a business summary report
- Clean, documented code written to production standards

---
Projects

Project 1 — Sales Performance Analytics Dashboard
`Project1_Sales_Analytics_Dashboard.ipynb`

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Project-Sathvik/data-analytics-projects/blob/main/Project1_Sales_Analytics_Dashboard.ipynb)

Business problem: A retail business needs visibility into 12 months of sales performance across 5 regions and 5 product categories — but existing reports don't surface YoY trends, regional gaps, or seasonal patterns clearly enough for leadership to act on.

What I built:
- Generated a realistic 12-month, multi-region sales dataset (300 records)
- Ran SQL analysis using `sqlite3` to compute YoY growth, regional rankings, gross margin, and monthly variance
- Built a **6-panel analytics dashboard** covering revenue trends, category performance, regional YoY growth, margin analysis, a region × month heatmap, and variance analysis
- Delivered a written business summary report with findings and recommendations

Tools: Python, Pandas, NumPy, Matplotlib, Seaborn, sqlite3 (SQL)

Key outputs:
- Overall YoY revenue growth calculation across all segments
- Identification of best-performing region and peak revenue month
- Actionable recommendations on where to invest and where to investigate

---

Project 2 — Customer Churn Analysis & Prediction
`Project2_Customer_Churn_Analysis.ipynb`

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Project-Sathvik/data-analytics-projects/blob/main/Project2_Customer_Churn_Analysis.ipynb)

Business problem: A telecom company is losing customers but doesn't know which customers are at risk or why. They need a way to identify churn drivers and prioritize retention efforts before customers leave.

What I built:
- Generated a realistic telecom dataset of **7,043 customer records** with demographicand service attributes
- Performed full **Exploratory Data Analysis (EDA)** across 9 visualizations — churn by contract type, tenure distribution, monthly charges, payment method, internet service, and more
- Identified key churn drivers: month-to-month contracts, fiber optic service, electronic check payment, and low tenure
- Built and evaluated two models: **Logistic Regression (82% accuracy)** and Random Forest
- Produced ROC curves, confusion matrix, and feature importance charts
- Delivered a written business report with 5 specific retention recommendations

Tools: Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn

Key outputs:
- 82% accuracy churn prediction model
- Top 4 churn risk factors quantified with churn rate per segment
- Prioritized recommendations for contract incentives, onboarding programs, and payment method nudges

---
Skills Demonstrated

| Area | Tools & Techniques |
|---|---|
| **Data Analysis** | SQL (sqlite3), Pandas, NumPy, EDA, statistical analysis |
| **Machine Learning** | scikit-learn, logistic regression, random forest, model evaluation |
| **Visualization** | Matplotlib, Seaborn, multi-panel dashboards, process flow diagrams |
| **Business Analysis** | KPI design, gap analysis, BRD writing, process mapping, stakeholder recommendations |
| **BI & Reporting** | Power BI (professional work), Tableau (professional work), Excel |

---
How to Run Any Project

All notebooks are designed to run in **Google Colab** with zero setup:

1. Click the "Open in Colab" badge above the project
2. Click Runtime → Run all
3. All charts, outputs, and reports generate automatically

All libraries used (Pandas, NumPy, Matplotlib, Seaborn, scikit-learn) are pre-installed in Colab — no pip installs needed.

---
Professional Background

I'm a Data Analyst , pursuing an MS in Computer Science at the University of Dayton( December 2025). My professional work focuses on:

- Building Power BI dashboards and KPI frameworks for cross-functional operations teams
- Writing SQL and Python pipelines to extract, validate, and transform data from enterprise systems
- Translating analytical findings into clear recommendations that business stakeholders act on
- Automating repetitive reporting processes to create more reliable, scalable data foundations

I'm actively looking for Data Analyst roles where I can apply these skills to help teams make better, faster decisions with their data.

---

#All datasets in this portfolio are synthetically generated for demonstration purposes.#
