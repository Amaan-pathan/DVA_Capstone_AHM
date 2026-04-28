# E-Commerce Sales & Product Performance Analysis

**Capstone Project 2 | Data Analytics Program**

---

## 📌 Business Problem

**"Which products drive the highest revenue, and how do sales trends vary over time in an e-commerce platform?"**

E-commerce businesses generate large volumes of transactional data but often struggle to extract meaningful insights. This project focuses on analyzing order and product-level data to identify top-performing products, revenue trends, and seasonal patterns that can support better business decisions.

---

## 👥 Team

| Member        | Role                                      |
|-------------- |-------------------------------------------|
| Amaan Pathan  | ETL Pipeline, Data Cleaning & EDA          |
| Harshit Jain  | Tableau Dashboard & Visualization          |
| Manish Balayan| Business Insights, Report & Presentation   |

---

## 📊 Dataset

* **Source:** Kaggle (E-commerce transactional dataset)
* **Files Used:** `orders.csv`, `order_items.csv`
* **Size:** ~43,000+ rows × 12+ columns (after merge)
* **Sector:** Retail / E-Commerce

---

## 📈 Key KPIs

| KPI             | Value       |
| --------------- | ----------- |
| Total Revenue   | ₹11.9M+     |
| Total Orders    | 43,000+     |
| Unique Products | 5,000+      |
| Time Features   | Month, Year |

---

## 📂 Repository Structure

```
DVA_Project/
├── README.md
├── data/
│   ├── raw/              ← Original dataset (never edited)
│   └── processed/        ← Cleaned dataset
│       └── cleaned_data.csv
├── notebooks/
│   ├── 02_cleaning.ipynb
│   └── 03_eda.ipynb
├── tableau/
│   ├── screenshots/
│   └── dashboard_links.md
├── docs/
│   └── data_dictionary.md
├── reports/
│   ├── project_report.pdf
│   └── presentation.pdf
```

---

## 🛠 Tools Used

* **Python (Pandas)** — Data Cleaning & ETL
* **Google Colab / Jupyter Notebook** — Analysis
* **Tableau Public** — Dashboard Visualization
* **GitHub** — Version Control

---

## 🔄 Project Workflow

1. Data Collection from raw CSV files
2. Data Cleaning and merging using Python
3. Feature Engineering (month, year extraction)
4. Exploratory Data Analysis (EDA)
5. Dashboard creation in Tableau
6. Insight generation and business recommendations

---

## 📊 Key Insights

* Revenue is concentrated among a small set of top-performing products
* Sales show clear variation across different months
* A large number of products contribute minimal revenue
* Revenue trends help identify peak sales periods

---

## 📉 Tableau Dashboard

Interactive dashboard includes:

* Total Revenue KPI
* Sales Over Time (Line Chart)
* Top 10 Products (Bar Chart)
* Monthly Revenue Distribution

👉 See `tableau/dashboard_links.md` for the dashboard link

---

## 📌 Conclusion

This project demonstrates how raw transactional data can be transformed into meaningful insights using Python and Tableau. The analysis helps businesses identify revenue drivers and optimize product strategies.

---

## ⚠️ Limitations

* No product category data available
* Limited time range for trend analysis
* No customer demographic data

---

## 🚀 Future Scope

* Add customer segmentation analysis
* Include product categories for deeper insights
* Apply predictive models for sales forecasting

---
