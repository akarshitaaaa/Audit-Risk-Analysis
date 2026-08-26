# 🧾 Audit Risk Executive Dashboard (Power BI)

This Power BI dashboard is a professional project designed to help auditors, analysts, and risk professionals **identify, monitor, and analyze audit risk indicators** across companies over multiple years.

The dashboard focuses on **Total Risk Score**, incorporating:
- Internal Control Weakness
- Audit Risk (High/Low)
- Related Party Transactions

It is built to align with **audit analytics and data assurance principles** and is fully interactive for dynamic filtering by company and year.

---

## 📊 Dashboard Overview

### 1️⃣ Executive Summary Page

- **KPIs Displayed:**
  - **Average Total Risk Score**: Summary of risk across all companies.
  - **High Risk Companies Count**: Number of companies with Total Risk Score above threshold.
  - **Total Number of Companies**: Dataset size over 3 years.

- **Visualizations:**
  - **Bar Chart** showing Total Risk Score by Company.
  - **Dual-Axis Line Chart**: Shows the opposing trends of a decreasing total company count versus an increasing high-risk company count over the years.
  - **Donut Charts**: Display the proportional breakdown of high-risk vs. low-risk companies and the composition of the high-risk group.
  - **Year and Company Filter Slicers** for interactive analysis.

![Executive Summary](Page 01 Executive Summary.png)

---

### 2️⃣ Risk Breakdown Page

- **Key Visuals**:
    - **Stacked Area Chart**: Deconstructs the Total Risk Score to show the trend and contribution of each risk component (Internal Control Weakness, Related Party Transactions) over time.
    - **Donut Chart**: Identifies the Top 10 companies contributing to Internal Control Weakness, highlighting significant concentrations of risk.
    - **Line Chart**: Clearly illustrates the sharp increase in the Average of Total Risk Score from 2021 to 2023.
    - **Treemap**: Visualizes high-revenue companies to analyze potential correlations with their risk status.
  
 - **Core Insight:**
The dashboard clearly identifies that Internal Control Weakness is the primary driver of the increasing overall audit risk, providing a clear area for strategic focus.
![Risk Breakdown](Page 02 Risk Breakdown.png)

---

## 📁 Files Included

- `A Multi-Year Analysis of Key Risk Factors Across Companies.pbix` – Power BI file.
- `Page 01 Executive Summary.png` – Executive Summary screenshot.
- `Page 02 Risk Breakdown.png` – Risk Breakdown screenshot.
- `enhanced_audit_dataset.csv` – Dummy data used for visualization.

---

## 🛠 Tools Used

- **Power BI Desktop**
- **Microsoft Excel (Data Prep)**
- **GitHub for documentation**

---


## 📜 ISA Standards Application
- Embedded audit logic consistent with:
  - **ISA 315** – Identifying and assessing risks of material misstatement.
  - **ISA 330** – Designing audit responses to assessed risks.
  - **ISA 240** – Considering fraud risks in audit procedures.
 
  ---
  ## 🧠 Skills Demonstrated

This project showcases a blend of audit expertise and technical proficiency, reflecting the competencies expected in modern audit analytics roles:

### 📊 Power BI & Data Visualization
- Designed an interactive dashboard with slicers, KPIs, and multi-year risk comparisons.
- Used cards, bar charts, and filters to present audit risk data in a clear, executive-ready format.

### 📂 Data Modeling & Transformation
- Imported and structured audit risk data for analysis across multiple entities and years.
- Demonstrated understanding of entity-level risk aggregation.

### 🧮 Audit Analytics & Professional Judgment
- Translated ISA-based audit risks into measurable indicators and visual summaries.
- Prioritized high-risk areas using visual cues aligned with risk-based auditing principles.

---

## 📷 Screenshots of the Power BI Dashboard
- Page 01 - Executive Summary:
- ![Executive Summary](images/Page_01_Executive_Summary.png)
- Page 02 Risk Breakdown:
- ![Risk Breakdown](images/Page_02_Risk_Breakdown.png)



## 🎯 Key Insights & Findings

- **Rising Risk Trend**: Internal Control Weakness and Total Risk Scores have shown a consistent upward trend from 2021 to 2023.
- **Outliers Detected**: A small number of companies (e.g., `Company_242`) exhibit disproportionately high risk scores, indicating a need for targeted audit focus.
- **High Revenue vs High Risk**: Treemap visual shows high-revenue companies are also associated with higher audit risk metrics, suggesting a potential link between scale and risk exposure.
- **Control Breakdown Emphasis**: Dashboard avoids traditional audit terms like “control risk” or “inherent risk” in favor of practical terms like “internal control weakness” and “related party transaction,” improving clarity for non-technical users.

---

## ✅ Conclusion

This Power BI dashboard serves as a powerful audit analytics tool that:
- **Simplifies complex audit metrics**
- **Visually identifies risk-heavy entities**
- **Empowers auditors to filter by year/company**
- **Supports data-driven audit planning and risk mitigation**

It is especially useful for internal auditors, digital assurance teams, and risk consultants looking to embed **data analytics in audit workflows** without relying on complex DAX formulas.

---



## 📌 How to Use

1. Download the `.pbix` file.
2. Open in Power BI Desktop.
3. Use slicers to filter by year or company name.
4. Explore KPIs and risk trends interactively.

---

## 👤 Author
**ASHIK THOMAS**  

ACCA Part Qualified,

---

## 📜 License

This project is for educational and demonstration purposes only.

---

