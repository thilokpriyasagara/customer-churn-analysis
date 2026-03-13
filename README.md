# 📊 Customer Churn Analysis — Power BI Dashboard

![Dashboard Preview](dashboard_preview.png)

## 🔍 Project Overview

This project presents an end-to-end **Customer Churn Analysis** built in **Power BI**, using a dataset of over **440,000 customer records**. The dashboard helps business stakeholders identify churn patterns, understand customer behavior, and take data-driven retention actions.

> **Churn Rate: 46.51%** | **Total Revenue: $68.54M** | **ARPU: $650.14**

---

## 📁 Repository Structure

```
customer-churn-analysis/
│
├── 📊 Customer_Churn_Analysis.pbix       # Power BI Dashboard file
├── 📄 customer_churn_dataset.csv         # Source dataset (440K+ records)
├── 🖼️ dashboard_preview.png              # Dashboard screenshot
├── 📋 README.md                          # Project documentation
└── 📂 insights/
    └── key_findings.md                   # Written summary of insights
```

---

## 📌 Dashboard Pages & Visuals

### Page 1 — Executive Overview
| Visual | Description |
|--------|-------------|
| KPI Cards | Total Customers, ARPU, Total Revenue, Churn Rate |
| Donut Chart | Active vs Churned customer split |
| Bar Chart | Churn by Subscription Type (Standard / Premium / Basic) |
| Bar Chart | Churn by Contract Length (Annual / Quarterly / Monthly) |

### Page 1 — Customer Demographics
| Visual | Description |
|--------|-------------|
| Horizontal Bar | Total Customers by Age Group and Customer Status |
| Line Chart | Churn Customers by Tenure |
| Slicers | Gender filter, Customer Segment filter (Loyal / New / Regular) |

---

## 📊 Dataset

| Field | Description |
|-------|-------------|
| `CustomerID` | Unique customer identifier |
| `Age` | Customer age |
| `Gender` | Male / Female |
| `Tenure` | Months as a customer |
| `Usage Frequency` | How often the customer uses the service |
| `Support Calls` | Number of support calls made |
| `Payment Delay` | Days payment was delayed |
| `Subscription Type` | Basic / Standard / Premium |
| `Contract Length` | Monthly / Quarterly / Annual |
| `Total Spend` | Total amount spent by customer |
| `Last Interaction` | Days since last interaction |
| `Churn` | 1 = Churned, 0 = Active |

- **Total Records:** 440,833
- **Source:** Synthetic training dataset for churn prediction modeling

---

## 💡 Key Insights

1. **46.51% overall churn rate** — nearly 1 in 2 customers is churning, indicating a critical retention problem.
2. **Monthly contract customers churn the most** — short-term commitments correlate strongly with higher churn versus Annual contracts.
3. **Age group 35–44 has the highest churn volume** — this segment should be prioritized for retention campaigns.
4. **All subscription types show similar churn rates** — churn is not driven by plan tier alone; behavioral factors matter more.
5. **Churn is consistent across tenure** — customers don't stabilize over time, suggesting onboarding and ongoing engagement need improvement.

---

## 🛠️ Tools & Technologies

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![CSV](https://img.shields.io/badge/Dataset-CSV-green?style=for-the-badge)

- **Power BI Desktop** — Dashboard design and visualization
- **DAX** — Calculated columns and measures (Age Groups, Customer Status, Churn Rate %)
- **Power Query** — Data transformation and cleaning

---

## 🧮 DAX Measures Used

```dax
-- Churn Rate
Churn Rate % = 
    DIVIDE(
        COUNTROWS(FILTER('customer_churn', 'customer_churn'[Churn] = 1)),
        COUNTROWS('customer_churn')
    )

-- Total Revenue
Total Revenue = SUM('customer_churn'[Total Spend])

-- ARPU (Average Revenue Per User)
ARPU = AVERAGE('customer_churn'[Total Spend])

-- Age Group (Calculated Column)
Age Group = 
    IF([Age] < 25, "18-24",
    IF([Age] < 35, "25-34",
    IF([Age] < 45, "35-44",
    IF([Age] < 55, "45-54",
    IF([Age] < 65, "55-64", "65+")))))

-- Customer Status (Calculated Column)
Customer Status = IF([Churn] = 1, "Churned", "Active")
```

---

## 🚀 How to Run This Project

1. **Clone the repository**
   ```bash
   git clone https://github.com/thilokpriyasagara/customer-churn-analysis.git
   ```

2. **Open the dashboard**
   - Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
   - Open `Customer_Churn_Analysis.pbix`

3. **Refresh data** (if needed)
   - Go to **Home → Transform Data → Data Source Settings**
   - Update the path to `customer_churn_dataset.csv`
   - Click **Refresh**

---

## 📈 Future Enhancements

- [ ] Page 2: Customer Behavior Analysis (Support Calls, Payment Delay, Usage Frequency)
- [ ] Page 3: Revenue & Spend Analysis
- [ ] Page 4: At-Risk Customer Action List with drill-through
- [ ] Churn Risk Score using weighted DAX formula
- [ ] Power BI Service publish

---

## 👤 Author

**Sagara Wijesundara**  
📧 [thilokpriyasagara@gmail.com]  
🔗 [LinkedIn Profile](https://linkedin.com/in/sagarawijesundara) 


---

*⭐ If you found this project useful, please give it a star!*
