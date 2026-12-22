# 📉 Telecom Churn Analytics Dashboard (Power BI)

An interactive Power BI dashboard that analyzes customer churn for a telecom provider (Databel): who is leaving, when, and why. It covers customer risk, retention and revenue impact on one page, with filters for contract type, state and customer group.

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Questions](#-business-questions)
3. [Dataset](#-dataset)
4. [Tools Used](#-tools-used)
5. [Data Model](#-data-model)
6. [DAX Measures](#-dax-measures)
7. [Dashboard Design](#-dashboard-design)
8. [Key Insights](#-key-insights)
9. [Recommendations](#-recommendations)
10. [Repository Structure](#-repository-structure)
11. [How to Use](#-how-to-use)
12. [Future Improvements](#-future-improvements)

---

## 📖 Project Overview

Customer churn directly reduces revenue, and keeping an existing customer usually costs less than winning a new one. This project turns raw customer data into a one-page report that shows **how many customers are leaving, which segments are most at risk, and what drives churn**.

### Dashboard Preview

<img width="1252" height="948" alt="dashborad" src="https://github.com/user-attachments/assets/0dc7891d-d08b-424f-967c-61109a07c7f5" />


### Data Model View

<img width="949" height="677" alt="model view" src="https://github.com/user-attachments/assets/e1348e7a-5cfb-45b4-b532-a7dc2a2d58bd" />


---

## ❓ Business Questions

- What are the total, churned and retained customers, and what is the churn rate?
- How does churn change with the number of customer service calls?
- Why do customers leave (competitor, attitude, dissatisfaction, price)?
- Which specific reasons are cited most often?
- How does churn vary by age group?
- How does churn differ by contract type, state and customer group?
- What are the total and average monthly charges?

---

## 🗂 Dataset

Telecom customer data (Databel) with one row per customer. Fields used in the model include:

| Field | Description |
| --- | --- |
| `Account Length (in months)` | How long the customer has been with the company |
| `Age` / `Age (bins)` | Customer age and the age group used for analysis |
| `Avg Monthly GB Download` | Average monthly data usage |
| `Churn Label` | Whether the customer churned |
| `Churn Category` | Broad reason group (Competitor, Attitude, Dissatisfaction, Price, Other) |
| `Churn Reason` | Specific reason given for leaving |
| `churned` | Calculated column used for counting churned customers |
| `Contract Type` | Customer's contract type |

> Also used: state, customer group, customer service calls and charges. Add the data source and period: **[source, year]**.

---

## 🛠 Tools Used

- **Power BI Desktop**: report design and visuals
- **Power Query**: data cleaning and transformation
- **DAX**: calculated column and measures
- **Map visual**: churn rate by state

---

## 🧩 Data Model

The model is deliberately simple:

- **`Databel - Data`**: a single flat table holding all customer attributes
- **`_ Measures`**: a dedicated table that holds only the DAX measures, which keeps them organized and easy to find
- **Age (bins)**: a grouping on `Age` used for the age analysis

*(See the Data Model View screenshot above.)*

---

## 🧮 DAX Measures

```DAX
churned customer =
CALCULATE ( COUNTROWS ( 'Databel - Data' ), 'Databel - Data'[churned] = 1 )

Retained customer =
CALCULATE ( COUNTROWS ( 'Databel - Data' ), 'Databel - Data'[churned] = 0 )

Total customers = COUNTROWS ( 'Databel - Data' )

churn rate = DIVIDE ( [churned customer], [Total customers] )

Avg Monthly Charge = AVERAGE ( 'Databel - Data'[Monthly Charge] )
```

> Check these against the actual definitions in your report and adjust column names, such as the charge column.

---

## 🎨 Dashboard Design

**Filters:** Contract Type, State, Group, plus a clear-filters button.

**KPI cards**

| Total customers | Churned customers | Churn rate | Total charge | Avg monthly charge | Retained customers |
| --- | --- | --- | --- | --- | --- |
| 6,687 | 1,796 | 26.86% | $7M | $31 | 4,891 |

**Visuals**
- 📈 Area chart: churn rate by number of customer service calls
- 🍩 Donut chart: churned customers by churn category
- 🗺️ Map: churn rate by state
- 📊 Bar chart: churned customers by churn reason
- 📉 Combo chart: total customers (columns) and churn rate (line) by age bin

---

## 💡 Key Insights

| Area | Finding |
| --- | --- |
| **Overall churn** | 1,796 of 6,687 customers churned (**26.86%**); 4,891 were retained |
| **Customer service calls** | Churn climbs from 8.90% with 0 calls to 31.27% (1 call) and 36.62% (2 calls), then jumps to **87.54% at 3 calls**, 99.66% at 4 and 100% at 5 |
| **Main churn category** | **Competitor** accounts for 44.82% of churn. Attitude (15.98%) and Dissatisfaction (15.92%) follow, then Price (11.14%) and Other (10.63%) |
| **Top reasons** | "Competitor made better offer" (303) and "Competitor had better devices" (297) lead, followed by "Attitude of support person" (203) |
| **Competitor-related reasons** | Better offer, better devices, more data and higher download speeds together total 805 customers, or 44.8% of churn |
| **Age** | Churn is roughly 20–25% for ages 20–60, then rises sharply from 65 onward, reaching about 50% at the oldest age bin |

---

## ✅ Recommendations

- **Treat 3+ customer service calls as an alert.** Churn jumps from about 37% at 2 calls to about 88% at 3, so escalate these customers to a retention team.
- **Respond to competitor offers.** Review pricing, device and data/speed offers, since nearly half of churn is competitor-driven.
- **Improve support quality.** Attitude of support staff and service providers accounts for about 16% of churn, so training is a low-cost lever.
- **Build a retention plan for customers aged 65+**, where churn is highest.
- Track churn rate monthly with this dashboard as an early-warning tool.

---

## 📁 Repository Structure

```
telecom-churn-analytics-power-bi/
│
├── data/
│   └── databel_data.csv            # dataset (or a link to the source)
│
├── dashboard/
│   └── Churn_Analytics.pbix        # Power BI report
│
├── images/
│   ├── dashboard.png               # dashboard screenshot
│   └── model-view.png              # data model screenshot
│
└── README.md
```

---

## ▶️ How to Use

1. Clone the repository:
   ```
   git clone https://github.com/nabilkhalil1228-wq/telecom-churn-analytics-power-bi.git
   ```
2. Open `dashboard/Churn_Analytics.pbix` in **Power BI Desktop**.
3. Use the **Contract Type, State and Group** filters to explore segments.
4. To update the data, go to **Home → Refresh**.

---

## 🚀 Future Improvements

- Add a **churn prediction** model (Python or Azure ML) to flag at-risk customers
- Add **revenue lost to churn** and **customer lifetime value**
- Add **tenure (account length) analysis** to find when customers are most likely to leave
- Publish to **Power BI Service** with scheduled refresh

---

## 👤 Author

**Nabil Mohamed Khalil**
- LinkedIn: [add link]
- GitHub: [nabilkhalil1228-wq](https://github.com/nabilkhalil1228-wq)

⭐ If you found this project useful, please give it a star!
