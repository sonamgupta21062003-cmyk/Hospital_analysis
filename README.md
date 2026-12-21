<img width="2048" height="512" alt="image" src="https://github.com/user-attachments/assets/4cd8ed0f-0503-4de1-a619-23052beaffb0" />



# 🏥 Hospital Operations & Revenue Analytics

**An end-to-end business intelligence project: MySQL → Python → Power BI**

![MySQL](https://img.shields.io/badge/MySQL-Data%20Modelling-4479A1?logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20SciPy%20%7C%20Seaborn-3776AB?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Tables](https://img.shields.io/badge/Source%20tables-15-257de0)
![Patients](https://img.shields.io/badge/Patients-30-6a4ce2)

> **One-line summary:** A hospital billed **713.8K** across 30 patients and collected **98.1%** of it, but **13 patients generate about 83% of billing**, so performance depends on how well surgical and inpatient care is managed.

---
## Table of contents

[![1. Business background and problem](https://img.shields.io/badge/1-Business%20background%20and%20problem-257de0?style=for-the-badge)](#1-business-background-and-problem)<br>
[![2. Project structure](https://img.shields.io/badge/2-Project%20structure-257de0?style=for-the-badge)](#2-project-structure)<br>
[![3. Tools and workflow](https://img.shields.io/badge/3-Tools%20and%20workflow-257de0?style=for-the-badge)](#3-tools-and-workflow)<br>
[![4. Data description](https://img.shields.io/badge/4-Data%20description-257de0?style=for-the-badge)](#4-data-description)<br>
[![5. SQL workflow](https://img.shields.io/badge/5-SQL%20workflow-6a4ce2?style=for-the-badge)](#5-sql-workflow)<br>
[![6. Python workflow](https://img.shields.io/badge/6-Python%20workflow-6a4ce2?style=for-the-badge)](#6-python-workflow)<br>
[![7. Headline KPIs](https://img.shields.io/badge/7-Headline%20KPIs-00a383?style=for-the-badge)](#7-headline-kpis)<br>
[![8. Business insights](https://img.shields.io/badge/8-Business%20insights-00a383?style=for-the-badge)](#8-business-insights)<br>
[![9. Statistical testing](https://img.shields.io/badge/9-Statistical%20testing-00a383?style=for-the-badge)](#9-statistical-testing)<br>
[![10. Power BI dashboard](https://img.shields.io/badge/10-Power%20BI%20dashboard-f47230?style=for-the-badge)](#10-power-bi-dashboard)<br>
[![11. Recommendations](https://img.shields.io/badge/11-Recommendations-f47230?style=for-the-badge)](#11-recommendations)<br>
[![12. Data quality and limitations](https://img.shields.io/badge/12-Data%20quality%20and%20limitations-f47230?style=for-the-badge)](#12-data-quality-and-limitations)<br>
[![13. Future scope](https://img.shields.io/badge/13-Future%20scope-6c757d?style=for-the-badge)](#13-future-scope)<br>
[![14. How to reproduce](https://img.shields.io/badge/14-How%20to%20reproduce-6c757d?style=for-the-badge)](#14-how-to-reproduce)

---

## 1. Business background and problem

A hospital runs **15 departments** with 15 doctors and 20 support staff. Its patient, appointment, billing, bed, laboratory and pharmacy records sit in **separate tables**, with no single view of performance.

| # | Management question | Answered in |
|---|---|---|
| 1 | Which departments bring in the most revenue? | [8.1](#81-six-departments-earn-most-of-the-money) |
| 2 | How do patients pay, and how much is collected? | [8.2](#82-insurance-is-the-main-source-of-cash) |
| 3 | Which patients need the most resources? | [8.3](#83-a-minority-of-patients-drives-billing) |
| 4 | Who are the patients? | [8.4](#84-working-age-adults-are-the-core-group) |
| 5 | What do diagnostics contribute? | [8.5](#85-radiology-leads-laboratory-revenue) |
| 6 | Is the pharmacy at risk of shortage or expiry? | [8.6](#86-pharmacy-stock-was-healthy-at-the-cut-off) |
| 7 | Are patients satisfied? | [8.7](#87-ratings-are-good-but-incomplete) |

---

## 2. Project structure

```mermaid
flowchart LR
    R[Hospital-Analytics] --> S[sql/]
    R --> N[notebooks/]
    R --> P[scripts/]
    R --> I[images/]
    R --> A[assets/]
    R --> M[README.md and requirements.txt]
    S --> S0[00 schema and samples]
    S --> S1[01 auditing]
    S --> S2[02 cleaning]
    S --> S3[03 joins and view]
    S --> S4[04 business insights]
    N --> N1[hospital_management_analysis.ipynb]
    P --> P1[generate_charts.py]
    I --> I1[README charts]
    A --> A1[Dashboard screenshots]
```

**Folder tree**

```
Hospital-Analytics/
├── README.md
├── requirements.txt
├── sql/
│   ├── 00_schema_and_sample_output.txt   # table structures and 5-row previews
│   ├── 01_auditing.sql                   # null and duplicate checks
│   ├── 02_cleaning.sql                   # rename, realign, retype
│   ├── 03_joins.sql                      # vw_patient_360_master
│   └── 04_insights.sql                   # business questions
├── notebooks/
│   └── hospital_management_analysis.ipynb
├── scripts/
│   └── generate_charts.py                # rebuilds /images
├── images/                               # charts used in this README
└── assets/                               # dashboard screenshots
```

---

## 3. Tools and workflow

```mermaid
flowchart LR
    A[(MySQL<br/>15 tables)] --> B[Audit<br/>nulls, duplicates]
    B --> C[Clean<br/>names, dates, columns]
    C --> D[[vw_patient_360_master<br/>one row per patient]]
    D --> E[Python<br/>EDA, features, statistics]
    C --> F[Power BI<br/>dashboards]
    E --> G[Insights and<br/>recommendations]
    F --> G
```

| Layer | Used for |
|---|---|
| **MySQL** | Auditing, cleaning, joins, analytical view, business queries |
| **Python** (pandas, NumPy, SQLAlchemy, SciPy, Matplotlib, Seaborn) | EDA, feature engineering, segmentation, hypothesis tests |
| **Power BI** | Patient, doctor, clinical and finance views |

---

## 4. Data description

### 4.1 Source tables

| Area | Tables |
|---|---|
| People | `patient`, `doctor`, `staff` |
| Care | `appointment`, `surgery`, `patient_tests`, `medical_test`, `satisfaction_score` |
| Facilities | `department`, `rooms`, `beds` |
| Money and supply | `hospital_bill`, `medical_stock`, `medicine_patient`, `supplier` |

### 4.2 Data model (main relationships)

```mermaid
erDiagram
    patient ||--o{ appointment : books
    doctor ||--o{ appointment : attends
    patient ||--o{ hospital_bill : receives
    patient ||--o{ patient_tests : takes
    medical_test ||--o{ patient_tests : defines
    patient ||--o{ medicine_patient : buys
    medical_stock ||--o{ medicine_patient : supplies
    supplier ||--o{ medical_stock : provides
    department ||--o{ rooms : has
    rooms ||--o{ beds : contains
    patient |o--o{ beds : occupies
    patient ||--o{ satisfaction_score : rates
```

---

## 5. SQL workflow

```mermaid
flowchart TD
    A[(Raw tables<br/>Hospital_analysis)] --> B
    subgraph B[Step 1 · 01_auditing.sql]
        B1[Null checks] --> B2[Duplicate checks] --> B3[Invalid value checks]
    end
    B --> C
    subgraph C[Step 2 · 02_cleaning.sql]
        C1[Rename tables and columns] --> C2[Realign shifted and split fields] --> C3[Convert text to DATE and INT]
    end
    C --> D
    subgraph D[Step 3 · 03_joins.sql]
        D1[Aggregate each child table in a CTE] --> D2[LEFT JOIN to patient] --> D3[[vw_patient_360_master]]
    end
    D --> E[Step 4 · 04_insights.sql<br/>8 business questions]
    D --> F[Python notebook<br/>EDA and statistics]
```

### Step 1: Audit (`01_auditing.sql`)

- Null counts on every table and duplicate checks on ID columns.
- No duplicate primary IDs found.
- 12 repeated patient + medicine + date groups identified.

### Step 2: Clean (`02_cleaning.sql`)

| Problem found | Fix applied |
|---|---|
| Byte-order mark in ID column names (`ï»¿patient_id`) | `RENAME COLUMN` |
| Table names containing spaces | `RENAME TABLE` |
| `surgery` headers shifted against values | Realigned column names |
| Doctor email stored in phone field | Targeted `UPDATE` |
| Staff and supplier address fields split | `CONCAT_WS`, `TRIM`, drop extra columns |
| Text dates, some as `dd-mm-yyyy` | `STR_TO_DATE`, then `MODIFY ... DATE` |

### Step 3: Model (`03_joins.sql`)

Each child table is aggregated **before** joining, so a patient with three tests is not billed three times in the results.

```sql
WITH lab AS (
    SELECT patient_id, COUNT(*) AS total_tests,
           SUM(result = 'Abnormal') AS abnormal_tests
    FROM patient_tests GROUP BY patient_id
)
SELECT p.patient_id, COALESCE(lab.total_tests, 0) AS total_tests
FROM patient p LEFT JOIN lab ON lab.patient_id = p.patient_id;
```

### Step 4: Business questions (`04_insights.sql`)

| # | Question | SQL technique |
|---|---|---|
| 1 | Revenue share and rank by department | Window `SUM`, `DENSE_RANK` |
| 2 | Payer mix and collection rate | Grouped aggregation |
| 3 | Outstanding balances | Calculated filter |
| 4 | Bed occupancy by room type | Conditional average |
| 5 | Doctor workload and satisfaction | Multiple CTEs |
| 6 | Test demand and net revenue | Join with aggregation |
| 7 | Medicines needing action | `CASE`, date arithmetic |
| 8 | Month-over-month medicine units | `LAG` |

---

## 6. Python workflow

| Stage | What was done |
|---|---|
| **Connect and load** | SQLAlchemy + PyMySQL; 30 patients × 38 columns |
| **Quality checks** | Duplicates, nulls, paid-bill formula check (0 mismatches) |
| **Feature engineering** | Discount rate, collection rate, abnormal test ratio, surgery flag, age group |
| **Descriptive statistics** | Mean, median, standard deviation, IQR, skewness |
| **Visual EDA** | Histograms, boxplots, scatter, Spearman heatmap |
| **Domain analysis** | Pharmacy risk, department cost, lab performance, acuity tiers, feedback themes |
| **Statistical tests** | Spearman, Mann-Whitney U, Kruskal-Wallis |

**Why non-parametric tests?** The sample is small and billing is skewed:

| Variable | Mean | Median | Skewness |
|---|---|---|---|
| Gross billed amount | 23,794 | 8,868 | 1.30 |
| Amount paid | 23,350 | 8,818 | 1.26 |
| Discount | 443 | 0 | 3.20 |
| Age | 45.6 | 43.5 | 0.09 |

---

## 7. Headline KPIs

| KPI | Value |
|---|---|
| **Gross billed** | **713,805** |
| Discounts | 13,300 (1.9%) |
| **Collected** | **700,505 (98.1%)** |
| Patients / bills | 30 / 30 |
| Doctors / support staff | 15 / 20 |
| Average / median bill | 23,794 / 8,868 |
| Medicine units | 3,928 |
| Average rating | 4.16 / 5 (19 patients) |

---

## 8. Business insights

### 8.1 Six departments earn most of the money

<img width="772" height="533" alt="image" src="https://github.com/user-attachments/assets/294da63e-b707-4a92-865d-fa2f71395844" />


Urology, Oncology, Orthopedics, Cardiology, Neurology and Gastroenterology generate **77%** of billing.

**Business meaning.** Capacity problems in these six departments would affect most of the revenue. Each has only about two patients here, so rankings can change easily.

### 8.2 Insurance is the main source of cash

<img width="768" height="548" alt="image" src="https://github.com/user-attachments/assets/20a1af4b-858c-4768-b4d5-426d7655ebde" />


Insurance accounts for **58%** of billed value. Discounts total only 1.9%.

**Business meaning.** Claim processing matters more to cash flow than discount policy.

### 8.3 A minority of patients drives billing

<img width="1237" height="736" alt="image" src="https://github.com/user-attachments/assets/973f4e00-c532-4755-84e2-43b38bf6809f" />


Tiers 1 and 2 hold **13 of 30 patients** and about **83%** of billing. The average Tier 1 bill is 56.6K, against 7.9K for routine outpatients.

**Business meaning.** Plan theatre, bed and staff capacity around surgical and inpatient demand.

### 8.4 Working-age adults are the core group

<img width="1236" height="733" alt="image" src="https://github.com/user-attachments/assets/86c75c8d-468b-4c6c-b92a-2293c9f9c714" />


**23 of 30** patients are aged 31 to 60.

**Business meaning.** Preventive health packages for this group are worth testing.

### 8.5 Radiology leads laboratory revenue

<img width="1355" height="737" alt="image" src="https://github.com/user-attachments/assets/55dbd9c6-671c-4b6a-8bf2-61f90008397c" />


Radiology contributes about **68%** of the 39.4K net lab revenue in the test-level analysis.

**Business meaning.** Imaging equipment uptime directly protects diagnostic income.

### 8.6 Pharmacy stock was healthy at the cut-off

| Check (15 medicines, as of 31 Oct 2023) | Result |
|---|---|
| Below reorder level | None |
| Already expired | None |
| Expiring within 6 months | Ceftriaxone |

**Business meaning.** Expiry monitoring is a bigger need than emergency reordering.

### 8.7 Ratings are good but incomplete

| Feedback theme | Reviews | Average rating |
|---|---|---|
| Positive clinical care | 10 | 4.4 |
| General | 8 | 4.0 |
| Wait time | 1 | 3.0 |

**Business meaning.** 11 of 30 patients have no rating. Collect feedback at discharge before drawing conclusions about waiting times.

---

## 9. Statistical testing

Significance level: α = 0.05.

| Question | Test | Result | Verdict |
|---|---|---|---|
| Stay length vs bill (discharged patients) | Spearman | ρ = 0.78, p < 0.001 | ✅ Significant |
| Surgery charges vs total bill | Spearman | ρ = 0.81, p < 0.001 | ⚠️ Partly expected: surgery is part of the bill |
| Surgical vs non-surgical billing | Mann-Whitney U | U = 189, p < 0.001 | ⚠️ Same caveat |
| Billing across room types | Kruskal-Wallis | H = 14.3, p < 0.001 | ⚠️ Confounded by who currently holds a bed |
| Lab turnaround across categories | Kruskal-Wallis | H = 23.0, p < 0.001 | ✅ Significant, within a 0 to 1 day range |
| Lab turnaround vs satisfaction | Spearman | ρ = -0.39, p = 0.10 | ❌ Not significant |
| Wait-time vs positive-care ratings | Mann-Whitney U | p = 0.17 | ❌ Only one wait-time review |
| Stock value across medicine categories | Kruskal-Wallis | p = 0.71 | ❌ Not significant |

---

## 10. Power BI dashboard

| View | Purpose |
|---|---|
| Patient | Profile, diagnosis, charges, medicines and rating |
| Doctor | Appointments, patient spend, commission what-if |
| Clinical | Age mix, test results, beds, surgery list |
| Finance | Counts, total billing, medicine sales and stock |

![Patient view](assets/patient_dashboard.png)
![Doctor view](assets/doctor_dashboard.png)
![Clinical view](assets/clinical_dashboard.png)

---

## 11. Recommendations

| Priority | Recommendation | Evidence | KPI to track |
|---|---|---|---|
| 1 | Plan capacity around surgical and inpatient care | 8.3 | Revenue per bed-day |
| 2 | Track insurance claim ageing | 8.2 | Days to settlement |
| 3 | Require discharge dates to be recorded or status confirmed | Section 12 | Records complete (%) |
| 4 | Collect feedback at every discharge | 8.7 | Response rate |
| 5 | Run monthly first-expiry-first-out checks | 8.6 | Expired stock value |
| 6 | Pilot preventive packages for ages 31 to 60 | 8.4 | Package uptake |

---

## 12. Data quality and limitations

| Issue | Impact |
|---|---|
| Only 30 patients | Findings are indicative, not general |
| 8 patients have no discharge date | All-patient average stay is unreliable |
| `surgery` table mirrors appointment data | Surgery flag is based on billed surgery charges |
| Room type is known only for patients with a current bed | Room comparisons are not like-for-like |
| Salary period is not stated in the data | Department cost figures assume annual salaries |
| 12 repeated medicine records | Kept, pending confirmation that they are refills |

---

## 13. Future scope

- Add discharge and claim-settlement tracking.
- Forecast medicine demand once a longer history is available.
- Analyse readmissions and waiting times with timestamped visit data.
- Add automated data-quality checks before each dashboard refresh.

---

## 14. How to reproduce

```bash
# 1. Load the 15 tables into a MySQL 8 database named Hospital_analysis
# 2. Run the scripts in order (cleaning runs once, on a copy)
mysql -u root -p < sql/01_auditing.sql
mysql -u root -p < sql/02_cleaning.sql
mysql -u root -p < sql/03_joins.sql
mysql -u root -p < sql/04_insights.sql

# 3. Python
pip install -r requirements.txt
export DB_PASSWORD='<your password>'
jupyter notebook notebooks/hospital_management_analysis.ipynb

# 4. Rebuild the charts
python scripts/generate_charts.py
```

---

## Author

**[S.G.]** · Aspiring Data Analyst (SQL, Python, Power BI)

*If this project helped you, a ⭐ on the repo is appreciated.*
