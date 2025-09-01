# Retail Sales Data Analysis & Reporting – SQL, Python & Excel  

_Analyzing sales transactions to uncover customer behavior, revenue trends, and business insights using SQL, Python, and Excel._  

---

## Table of Contents
- [Overview](#overview)  
- [Business Problem](#business-problem)  
- [Dataset](#dataset)  
- [Tools & Technologies](#tools--technologies)  
- [Project Structure](#project-structure)  
- [Data Cleaning & Preparation](#data-cleaning--preparation)  
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)  
- [Research Questions & Key Findings](#research-questions--key-findings)  
- [How to Run This Project](#how-to-run-this-project)  
- [Final Recommendations](#final-recommendations)  
- [Author & Contact](#author--contact)  

---

## Overview  

This project demonstrates **end-to-end sales data analysis** for a retail chain. Using **SQL, Python, and Excel**, the project uncovers customer purchase patterns, revenue insights, and prepares interactive reports for decision-making.  

---

## Business Problem  

Retail businesses struggle to optimize operations without clear visibility into sales data. This project addresses:  
- Identifying **sales trends** across time, countries, and products  
- Detecting **high-selling items** and low performers  
- Understanding **customer purchase behavior**  
- Measuring **total sales and revenue by location**  
- Preparing **tabular & visual reports** for stakeholders  

---

## Dataset  

- Source: [Retail Transaction Data – Kaggle](https://www.kaggle.com/regivm/retailtransactiondata)  
- Fields include:  
  - `TransactionID` – Unique transaction identifier  
  - `TransactionTime` – Timestamp of purchase  
  - `ItemCode` – Product code  
  - `ItemDescription` – Description of purchased item  
  - `NumberOfItemsPurchased` – Quantity per transaction  
  - `CostPerItem` – Price per unit  
  - `Country` – Purchase location  

---

## Tools & Technologies  

- **SQL** → Database setup, cleaning, and tabular reports  
- **Python (pandas, matplotlib, seaborn)** → Data preparation, EDA, advanced analysis, visualization  
- **Excel** → Processed data reports & dashboards  

---

## Project Structure  

---

```
# RETAIL-DATA-ANALYSIS

RETAIL-DATA-ANALYSIS/
│
├── data/
│ ├── raw/ # Raw input datasets
│ │ ├── Retail_Data_Response.csv
│ │ ├── Retail_Data_Transactions.csv
│ ├── processed/ # Cleaned & processed outputs
│ │ ├── AddAnlys.xlsx
│ │ ├── MainData.xlsx
│
├── notebooks/
│ ├── Data Cleaning and Preparation.ipynb # Python notebook for cleaning & EDA
│
├── .gitignore # Ignored files
├── README.md # Project documentation

---


---

## Data Cleaning & Preparation  

- Removed duplicates & missing values  
- Converted `TransactionTime` to **datetime**  
- Created derived fields:  
  - `TotalSales = NumberOfItemsPurchased × CostPerItem`  
  - Extracted **month/year** for trend analysis  
- Saved cleaned datasets to `data/processed/` as Excel files  

---

## Exploratory Data Analysis (EDA)  

- **Sales Trends**: Monthly/Yearly sales growth  
- **Top Products**: Highest-selling items by quantity and revenue  
- **Country-wise Sales**: Identified top contributing markets  
- **Customer Behavior**: Buying patterns, transaction frequency  
- **Profitability Analysis**: Revenue contribution by item category  

---

## Research Questions & Key Findings  

1. **Which products contribute most to revenue?**  
   → A small group of items contributes to majority sales.  
2. **What are peak sales periods?**  
   → Seasonal spikes during holidays and weekends.  
3. **Which countries show highest sales?**  
   → UK and Germany are top contributors.  
4. **How do customers purchase?**  
   → Frequent small orders dominate, but bulk orders drive revenue.  
5. **Are there declining products/markets?**  
   → Identified items with year-over-year decline.  

---

## How to Run This Project  

1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd RETAIL-DATA-ANALYSIS

---
2. Install Python libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Set up your Kaggle API, download the data, and follow the steps to load and analyze.

<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

Balaji
Aspiring Data Analyst | Fresher  
Email: balaji.analytics2k@gmail.com  
GitHub: https://github.com/MrCoder2K  

*About Me:*  
- Recently completed hands-on projects in **SQL, Python, and Power BI**  
- Strong interest in **data analysis, business intelligence, and visualization**  
- Currently building a portfolio of **real-world analytics projects**  
- Open to **internship and entry-level opportunities** in data analytics