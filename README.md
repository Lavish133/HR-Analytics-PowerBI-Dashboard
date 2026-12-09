# HR Analytics Dashboard: Employee Attrition & Performance Analysis (Power BI)

An interactive two-page **Power BI Capstone Project** analyzing employee attrition, workforce distribution, compensation, and performance ratings across **1,470 employee records**. Designed to help HR leaders identify key drivers of turnover and build targeted retention strategies.

---

## Dashboard Preview

### Page 1: Attrition Overview
![Attrition Overview](images/page1_attrition_overview.png)

### Page 2: Performance & Workforce Analysis
![Performance & Workforce Analysis](images/page2_performance_workforce.png)

---

## Key Performance Indicators (KPIs)

| Metric | Value |
| :--- | :---: |
| **Total Employees** | 1,470 |
| **Active Employees** | 1,233 |
| **Employees Left** | 237 |
| **Overall Attrition Rate** | 16.12% |
| **Average Monthly Income** | $6,502.93 |

---

## Project Objectives

1. Measure overall employee turnover and track active vs. separated headcount.
2. Identify high-risk segments across **Department**, **Job Role**, **OverTime**, **Business Travel**, **Marital Status**, **Tenure**, and **Job Satisfaction**.
3. Evaluate workforce composition, monthly income distribution, and how **Performance Rating** and **Job Involvement** correlate with attrition.
4. Provide interactive cross-filtering via synced slicers (`JobRole`, `Department`, `Gender`, and `OverTime`) across both report pages.

---

## Key Insights & Findings

* **Overtime Is a Primary Turnover Driver:** Employees working overtime experience a **30.53%** attrition rate—nearly **3x higher** than employees not working overtime (**10.44%**).
* **Sales & Entry-Level Roles Face Highest Risk:** **Sales** leads departmental attrition at **20.63%** (followed by HR at **19.05%** and R&D at **13.84%**). By role, **Sales Representatives** face the sharpest turnover at **39.76%** and also earn the lowest average monthly income (**$2,626**), compared to Managers (**$17,182**, **4.90%** attrition) and Research Directors (**$16,034**, **2.50%** attrition).
* **Frequent Travel & Single Employees Leave More Often:** Employees who travel frequently show **24.91%** attrition vs. **8.00%** for non-travelers. Single employees record **25.53%** attrition compared to **12.48%** for married and **10.09%** for divorced employees.
* **Engagement & Satisfaction Strongly Impact Retention:** Attrition drops from **33.73%** at the lowest Job Involvement level (`1`) to **9.03%** at the highest (`4`), and from **22.84%** at the lowest Job Satisfaction level (`1`) to **11.33%** at the highest (`4`).
* **Performance Rating Does Not Differentially Drive Attrition:** Attrition rates are nearly identical between Rating 3 (**16.08%**) and Rating 4 (**16.37%**), indicating that high performers are leaving at the same rate as standard performers—signaling a risk of losing top talent.

---

## Actionable Recommendations

1. **Audit Overtime & Workload Distribution:** Cap excessive overtime or introduce compensatory time-off and overtime incentives, especially in Sales and Laboratory Technician teams.
2. **Revise Sales Representative Compensation & Onboarding:** Review base pay, commission structures, and early-tenure support for Sales Representatives to curb the 39.76% turnover rate.
3. **Target Low-Involvement & Frequent-Travel Employees:** Implement quarterly check-ins, flexible travel policies, and career-growth plans for employees scoring `1` or `2` in Job Involvement and Job Satisfaction.
4. **Protect High Performers:** Since Rating 4 employees leave at 16.37%, establish dedicated retention plans and clear promotion pathways for top performers.

---

## Tools & Skills Used

* **Power BI Desktop:** Data modeling, Power Query cleaning, interactive 2-page report design, synced slicers, and custom formatting.
* **DAX (Data Analysis Expressions):** Custom KPI measures for headcount, attrition rate, active employees, and average monthly income.
* **Exploratory Data Analysis:** Identifying statistical drivers of attrition and workforce distribution patterns.

---

## How to Use

1. Clone or download this repository:
   ```bash
   git clone https://github.com/Lavish133/HR-Analytics-PowerBI-Dashboard.git
   ```
2. Open `dashboard/HR_Analytics_Dashboard.pbix` in **Power BI Desktop**.
3. If prompted to update the data source path, point it to `data/HR_Project_Power_BI.csv` via **Transform data → Data source settings**.
4. Use the top-right slicers (`JobRole`, `Department`, `Gender`, `OverTime`) to dynamically filter both pages.

---

## Author

**Lavish Sharma**  
Junior Data Analyst | Power BI · SQL · Python · Excel
