# 🏥 Healthcare Operations Intelligence: Reducing Patient Readmissions
### *A SQL-Based Analysis of Hospital Efficiency & Revenue Cycle Management*

---

## 1. The Strategic Context (The "Why")

**Why this project exists:**
In the healthcare industry, **Data Integrity** is paramount. Unlike Tech, where data often lives in clean JSON files, Healthcare data lives in complex, relational SQL databases (EMR systems like Epic or Cerner).

**The Business Problem:**
* **The 30-Day Readmission Penalty:** Hospitals are penalized by insurance providers (like Medicare) if a patient returns with the same issue within 30 days of discharge. This represents a massive operational bleed.
* **Resource Allocation:** Identifying which doctors are efficient (low stay duration) vs. which are profitable (high revenue) is critical for staffing strategy.

**My Role:**
I acted as an **Operations Analyst**, using **Advanced SQL** to query the raw database directly. I identified "At Risk" patients and ranked physician performance without relying on pre-built reports.

---

## 2. Data Architecture (The "What")

To simulate a real hospital environment, I architected a Relational Database using **SQLite** (In-Memory). I didn't just analyze a CSV; I built the schema itself.

### The Schema Design
* **`Patients` Table:** Demographics and Chronic Conditions.
* **`Doctors` Table:** Specialties and IDs.
* **`Admissions` Table:** The transactional core—linking patients to doctors with `Admission_Date`, `Discharge_Date`, and `Billing_Amount`.

**Exhibit 1: Database Generation Log**
This log confirms the successful creation of a relational schema with **Foreign Keys** intact, ensuring data integrity across 3 connected tables.
![Database Setup](01_database_setup_log.png)

---

## 3. The Analysis: Operational Efficiency

### Investigation A: The "30-Day Readmission" Flag
**The Challenge:**
To find readmissions, we cannot simply look at a single row. We must look at a patient's *history* to compare their current admission date with their *previous* discharge date.

**The SQL Solution (Window Functions):**
I used the `LAG()` window function to "look back" at the previous row for each specific patient.
* **Logic:** `julianday(Admission_Date) - LAG(Discharge_Date) <= 30`
* **The Insight:** The query successfully flagged patients who returned within the danger window (e.g., Patient 196 returned after only 10 days).
* **Operational Action:** These flagged patients require immediate intervention by a Case Manager to prevent a penalty.

![Readmission Risk Table](02_readmission_risk_analysis.png)

---

## 4. The Analysis: Physician Performance

### Investigation B: Doctor Revenue & Efficiency Ranking
**The Challenge:**
Revenue alone is a bad metric; a doctor might generate high revenue just by keeping patients in beds longer (which is bad for capacity). We needed a balanced scorecard.

**The SQL Solution (Ranking Algorithms):**
I calculated `Avg_Length_Of_Stay` and `Total_Revenue`, then used `RANK() OVER (PARTITION BY Specialty)` to compare doctors only against their peers (Apples-to-Apples).

**The Findings:**
* **Dr. 13 (Cardiology):** Ranked #1 in revenue ($423k) but has a high Length of Stay (8.0 days).
* **Dr. 14 (General):** High volume (43 patients) with efficient turnover (7.4 days).
* **Strategy:** Dr. 13 needs support to reduce bed occupancy, while Dr. 14 is a model for operational efficiency.

![Doctor Performance KPI](03_doctor_performance_kpi.png)

---

## 5. Technical Justification: Why SQL?

While Python is excellent for predictive modeling, **SQL is the language of truth** in operations.
* **Direct Access:** This project demonstrates the ability to query the source of truth directly, bypassing reliance on Data Engineering teams.
* **Complex Logic:** The use of `CTEs` (Common Table Expressions) and `Window Functions` proves the ability to handle complex, multi-row logic that simple Excel pivot tables cannot handle.

### Tech Stack
* **SQLite:** Relational Database Management System.
* **Advanced SQL:** `LAG()`, `RANK()`, `PARTITION BY`, `CTEs`.
* **Python (Pandas):** Used only for the final rendering of the SQL output tables.