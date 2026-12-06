# Customer Churn Analysis (Python & Power BI)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen)]()

An end-to-end Exploratory Data Analysis (EDA) and business intelligence project investigating customer churn, tenure patterns, service/contract risk, and monthly recurring revenue leakage in a telecom customer dataset (`Customer Churn Analysis.xlsx`).

---

## Executive Summary & Key Findings

The analysis evaluates **50 customer records** across 12 core attributes (`Customer_ID`, `Gender`, `Age`, `Tenure_Months`, `Contract_Type`, `Internet_Service`, `Monthly_Charges`, `Total_Charges`, `Payment_Method`, `Support_Calls`, `Satisfaction_Score`, and `Churn`) after auditing the `customer_churn` sheet and identifying two trailing stray Excel columns (`Unnamed: 12` and `Unnamed: 13`)[cite: 1].

| Metric / Segment | Finding | Business Implication |
| :--- | :--- | :--- |
| **Overall Churn Rate** | **20.0%** (10 churned vs. 40 retained)[cite: 1] | Moderate baseline churn; requires targeted retention rather than blanket discounting. |
| **Monthly Revenue Lost** | **₹12,471 / month** (avg. **₹1,247.10** per churned user)[cite: 1] | Direct monthly recurring revenue (MRR) leakage from lost accounts. |
| **Tenure Gap** | **9.3 months** (churned) vs. **44.7 months** (retained)[cite: 1] | Early-lifecycle drop-off is sharp; onboarding and first-year engagement are critical. |
| **Internet Service Risk** | **Cable: 33.3%** (6/18) vs. **DSL: 16.7%** (3/18) vs. **Fiber: 7.1%** (1/14)[cite: 1] | Cable customers churn at nearly **4.7x** the rate of Fiber users—check network reliability & value. |
| **Contract Type Churn** | **Two Year: 28.6%** (4/14), **Month-to-Month: 21.1%** (4/19), **One Year: 11.8%** (2/17)[cite: 1] | Long-term contract churn warrants reviewing renewal friction, pricing shifts, or early-exit issues. |
| **Payment Method Churn** | **Bank Transfer: 25.0%** (4/16), **UPI: 25.0%** (2/8), **Credit/Debit Card: 15.4%** each[cite: 1] | Manual/alternative payment rails show higher churn than card payments—test autopay incentives. |
| **Support & Satisfaction** | **6.8 avg support calls** (churned) vs. **5.0** (retained); avg satisfaction **3.0** vs. **2.73**[cite: 1] | Repeat support tickets correlate with churn; satisfaction scores alone do not capture full risk. |

> **Sample Size Note:** Because this dataset contains **50 records**, segment percentages (such as UPI at 2/8 = 25.0% or Two-Year contracts at 4/14 = 28.6%) serve as **directional hypotheses** rather than statistically large-sample proof. Validate on a larger production cohort before rolling out major product or billing changes.

---

## Repository Structure

```text
├── Customer Churn Analysis.xlsx     # Source Excel workbook (Sheet1 & customer_churn)
├── customer_churn_analysis.ipynb    # Python EDA & visualization notebook
├── PowerBI_Churn_Dashboard.pbix     # Power BI report (if included)
├── PowerBI_Churn_Dashboard_Mockup.png
└── README.md
