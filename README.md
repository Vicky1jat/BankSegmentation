# Bank Customer Segmentation Dashboard

## 📌 Project Overview
This project analyzes bank marketing data to segment customers into **High-Potential**, **Medium-Potential**, and **Low-Potential** groups using **rule-based SQL logic**. The segmentation is based on factors like **age**, **loan status**, and **contact history**.  
The results are visualized in an **interactive Power BI dashboard** to help marketing teams target the right audience, improve campaign performance, and increase conversion rates.

**Timeline:** June 2025 – July 2025  
**Tech Stack:** SQL (MySQL), Power BI, GitHub


## 📊 Dashboard Preview
![Bank Customer Segmentation Dashboard](Bank%20Customer%20Segmentation%20Dashboard.png)

> *The dashboard allows filtering by segment, job, education, and contact type while displaying KPIs, conversion trends, and campaign performance.*

---

## 🎯 Objectives
- Segment **45K+ customers** using SQL rules to identify high-value leads.
- Build a dashboard for **conversion rates**, **segment profiles**, and **campaign performance**.
- Enable deep filtering by **job**, **education**, **contact type**, and **customer segment**.

---

## 🛠️ Data Source
The dataset contains marketing campaign details, customer demographics, financial status, and campaign outcomes.  
**Sample Columns:**
| Column        | Description |
|---------------|-------------|
| age           | Customer's age |
| job           | Occupation type |
| marital       | Marital status |
| education     | Education level |
| default       | Credit default status |
| balance       | Average yearly balance |
| housing       | Housing loan status |
| loan          | Personal loan status |
| contact       | Contact communication type |
| pdays         | Days since last contact |
| poutcome      | Outcome of previous campaign |
| y             | Subscription to term deposit (target) |

---

## 📈 Segmentation Logic (SQL)
**High-Potential Customers**:
- Age between 25 and 60  
- No personal or housing loan  
- No credit default  
- Contact via `cellular` and recently contacted (or previous success)  
- Balance in top 50% (Q3/Q4 quartiles)  

**Medium-Potential Customers**:
- No credit default  
- Contact via `cellular` or `telephone`  
- Balance in mid-to-high quartiles or mid-age range  

**Low-Potential Customers**:
- Everyone else

---

## 📈 Power BI Dashboard Features
- **KPI Cards** – Total Leads, Conversions, Conversion Rate
- **Conversion Rate by Segment** – High, Medium, Low potential
- **Conversion by Job & Education**
- **Campaign Performance** – Avg. duration, avg. campaign touches, conversion %
- **Recency Bucket Analysis** – Never contacted, 0–7 days, 8–30 days, 31–90 days, 90+ days
- **Interactive Slicers** – Filter by segment, job, education, contact type, age group

---

💡 Key Insights
->High-Potential customers have 3x higher conversion rate than Low-Potential customers.
->Recency of contact and contact method strongly influence conversions.
->Certain jobs and education levels show much higher responsiveness to campaigns.
