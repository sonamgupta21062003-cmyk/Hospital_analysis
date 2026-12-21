<div align="center">

# 🏥 Hospital Management Analytics
### End-to-End Healthcare Analytics: MySQL → Python → Power BI

![MySQL](https://img.shields.io/badge/MySQL-Data%20Audit%20%26%20Modelling-4479A1?logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20SciPy%20%7C%20Seaborn-3776AB?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-6%20Page%20Dashboard-F2C811?logo=powerbi&logoColor=black)
![Statistics](https://img.shields.io/badge/Statistics-Non--Parametric%20Testing-success)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

**15 relational tables · 30 patients · ₹713.81K billed revenue · 8 hypothesis tests · 6-page interactive dashboard**

</div>

---

## 📌 TL;DR (for the 30-second reader)

I took a raw, messy 15-table hospital dataset and ran the full analyst workflow: **audited data quality in SQL, built a single patient-360 master view, engineered healthcare and financial KPIs in Python, validated findings with statistical tests, and delivered an interactive Power BI dashboard** for patients, doctors, hospital operations and finance.

| Headline finding | Evidence |
|---|---|
| **Surgery and room charges drive ~84% of revenue** | Surgery ₹0.43M + Room ₹0.17M of ₹0.71M total billed |
| **Surgery charges are the single strongest billing driver** | Spearman ρ = **0.81**, p < 0.0001 |
| **Surgical patients bill significantly more** | Mann-Whitney U = 189, p < 0.0001 |
| **Billing differs significantly by room type** | Kruskal-Wallis H = 14.28, p = 0.0008 |
| **Collections are healthy** | ~99% average collection rate across Cash, Card and Insurance |
| **Insurance is the biggest payer channel** | 11 patients, ₹412.5K billed (58% of revenue) |

---

## 🎯 Business Problem

> *Analyse hospital operations, patient management, financial performance and resource utilisation to identify inefficiencies and recommend improvements.*

The project answers eight business questions:

| # | Area | Key question |
|---|------|--------------|
| 1 | **Patient Analytics** | Who are the patients (age, diagnosis, visit trends)? |
| 2 | **Doctor Performance** | What is each doctor's workload, revenue and satisfaction? |
| 3 | **Department Analytics** | Which departments carry demand and revenue? |
| 4 | **Bed Management** | How are beds and rooms occupied and available? |
| 5 | **Revenue Analytics** | Where does money come from, and how much is collected? |
| 6 | **Diagnostic Analytics** | Which tests are performed, how fast, how often abnormal? |
| 7 | **Medicine Inventory** | What is low on stock, expiring, or tying up capital? |
| 8 | **Surgery Analytics** | What do surgeries cost and how do they affect billing? |

---

## 🧰 Tech Stack & Skills Demonstrated

| Layer | Tools | What I did |
|---|---|---|
| **Database** | MySQL | Schema inspection, NULL and duplicate audit across 15 tables, joins, master view |
| **Analysis** | Python (Pandas, NumPy, SciPy) | Feature engineering, aggregation, segmentation, hypothesis testing |
| **Visualisation** | Matplotlib, Seaborn | Distribution, outlier, comparison and correlation charts |
| **Integration** | SQLAlchemy + PyMySQL | Pulled SQL views straight into Python |
| **BI** | Power BI | 6-page dashboard, DAX measures, what-if commission calculator |
| **Statistics** | Spearman, Mann-Whitney U, Kruskal-Wallis | Non-parametric tests suited to small, skewed data |

---

## 🗂️ Dataset: 15 Relational Tables

```
patient ──< appointment >── doctor ──> department <── staff
   │                                       │
   ├──< hospital bills                     └──< rooms ──< beds
   ├──< patient_tests >── medical tests
   ├──< medicine_patient >── medical stock >── supplier
   ├──< satisfaction score
   └──< surgery
```

| Table | Purpose |
|---|---|
| `patient` | Demographics, admission/discharge, status |
| `appointment` | Visits, reason, diagnosis, fees |
| `doctor` / `department` / `staff` | Workforce, salaries, specialisations |
| `hospital bills` | Itemised charges, discounts, payments |
| `rooms` / `beds` | Capacity, daily charge, occupancy |
| `medical tests` / `patient_tests` | Test catalogue, results, turnaround |
| `medical stock` / `supplier` / `medicine_patient` | Pharmacy inventory and dispensing |
| `satisfaction score` | Ratings and free-text feedback |
| `surgery` | Surgical procedures |

---

## 🔄 Project Workflow

```
 Raw CSVs ─► MySQL ─► Data Audit ─► Cleaning ─► patient-360 View ─► Python EDA & Stats ─► Power BI ─► Insights
```

### 1️⃣ SQL: Data Audit (`auditing.sql`)
Systematic quality checks on **every one of the 15 tables**:

- **NULL scan** using `SUM(col IS NULL)` per column. Most tables were clean; `beds` held structural NULLs (unoccupied beds have no patient or dates).
- **Duplicate scan** on every primary key, plus composite-key checks. **12 duplicate rows found in `medicine_patient`.**
- **Misaligned columns detected**: e-mail values landed in `phone` fields (`doctor`), and address/state columns shifted in `supplier`, `staff` and `surgery` (`MyUnknownColumn`, `state_[0]`).
- **Encoding issue**: a UTF-8 BOM prefix (`ï»¿`) corrupted the first column name of every table.
- Validity checks, e.g. no negative ages.

### 2️⃣ SQL: Cleaning, Joins and Insights
`cleaning.sql` → standardise columns, fix misalignment, remove duplicates.
`joins.sql` → build **`vw_patient_360_master`**: one row per patient, **38 columns**, combining demographics, department, doctor, bed/room, billing, tests, pharmacy and satisfaction.
`insights.sql` → business queries feeding the dashboard.

### 3️⃣ Python: Analysis (`hospital_management_analysis.ipynb`)

**Integrity checks**
- 0 duplicate patients
- Structural NULLs explained, not blindly dropped: `discharge_date` (8, still admitted), `bed_id` (21, outpatients), `satisfaction` (11, no feedback yet)
- **Billing formula validated: `gross − discount = paid` → 0 mismatches on paid bills**

**Feature engineering**

| Feature | Logic |
|---|---|
| `discount_rate_pct` | discount ÷ gross billed × 100 |
| `collection_rate_pct` | paid ÷ gross billed × 100 |
| `abnormal_test_pct` | abnormal tests ÷ total tests × 100 |
| `had_surgery` | Surgical vs Non-Surgical flag |
| `age_group` | Pediatric / Young Adult / Middle-Aged / Senior |
| `patient_risk_tier` | Rule-based acuity score (see below) |

**Catching a trap in the data** 🔎
Raw `length_of_stay_days` showed a mean of **332 days vs a median of 9.5**, with skewness > 1. Investigation showed still-admitted patients (no discharge date) were inflating the metric. I **re-ran the analysis on discharged patients only** to get a true length-of-stay correlation, and used medians and IQR instead of means throughout.

### 4️⃣ Power BI: Dashboard
Six navigable pages (Home · Overview · Patient · Doctor · Hospital · Finance), described in the dashboard section below.

---

## 📊 Key Insights

### 💰 Revenue and Billing
- **Surgery ≈ 60% of revenue, rooms ≈ 24%.** Together they make up about 84% of the ₹713.81K billed. Test, fees and medicine charges are small by comparison.
- **Top revenue departments:** Urology (₹122.7K), Oncology (₹95.1K), Orthopedics (₹92.5K), Cardiology (₹84.0K), Neurology (₹80.0K).
- **Payer mix:**

| Payment method | Patients | Total billed | Avg discount | Avg collection |
|---|---|---|---|---|
| Insurance | 11 | ₹412,520 | 1.05% | 98.95% |
| Credit Card | 9 | ₹206,515 | 0.40% | 99.60% |
| Cash | 10 | ₹94,770 | 0.81% | 99.19% |

- Discounts are minimal and collections are ~99%, so **revenue leakage is low**; growth levers lie in case-mix, not collections.

### 🧪 Diagnostics
- **Radiology (10), Biochemistry (6) and Cardiology (3) tests were 100% abnormal**, while Hematology was 25% and Pathology 0%.
- Radiology generated the largest lab revenue (₹26.8K).
- Turnaround differs significantly by category (Kruskal-Wallis, p = 0.0001): Radiology and Cardiology report same-day, while Biochemistry, Hematology and Pathology take ~1 day.

### 🛌 Patient Segmentation (rule-based acuity tiers)

| Tier | Definition | Patients | Avg billed |
|---|---|---|---|
| **1: High-Acuity** | Surgery + ≥2 abnormal tests | 7 | ₹56,603 |
| **2: Inpatient / Surgical** | Surgery or ICU/Private room | 6 | ₹33,107 |
| **3: Diagnostic Monitoring** | ≥1 abnormal test | 4 | ₹3,910 |
| **4: Routine Outpatient** | Everything else | 13 | ₹7,947 |

A small high-acuity group (23% of patients) accounts for the bulk of per-patient revenue.

### 😊 Patient Experience (NLP keyword tagging on feedback)
- *Positive Clinical Care* reviews: avg rating **4.4** (10 reviews)
- *General* feedback: **4.0** (8 reviews)
- *Wait-time / delay* complaint: **3.0**, the lowest rating, pointing at operational delay rather than clinical quality.

### 💊 Pharmacy and Inventory
- All 15 medicines carry a **uniform 50% margin**, so pricing is not a differentiator across categories.
- All SKUs sit above reorder level; **Ceftriaxone was flagged as expiring within 6 months**.
- Inventory capital value does not differ significantly by category (p = 0.71), so stock is evenly distributed.

### 🏢 Department Cost Structure
Monthly operating cost run-rate was built per department from **doctor payroll + support-staff payroll + room maintenance** and benchmarked against revenue collected. Cardiology, Neurology, Orthopedics, Gynecology and Pediatrics run ~₹30K/month with 3 support staff each. **Urology runs the leanest cost base (~₹12K/month, no support staff) yet leads in collected revenue**, a candidate for capacity expansion.

---

## 🧪 Statistical Validation

With a small (n = 30), right-skewed sample, I used **non-parametric tests** rather than assuming normality.

| # | Hypothesis | Method | Statistic | p-value | Significant (α = 0.05) |
|---|---|---|---|---|---|
| 1 | Length of stay vs billing (discharged only) | Spearman | ρ = 0.783 | < 0.0001 | ✅ Yes |
| 2 | Surgery charges vs gross billed | Spearman | ρ = 0.811 | < 0.0001 | ✅ Yes |
| 3 | Lab turnaround vs satisfaction | Spearman | ρ = −0.387 | 0.1013 | ❌ No |
| 4 | Surgical vs non-surgical billing | Mann-Whitney U | U = 189 | < 0.0001 | ✅ Yes |
| 5 | Billing across room types | Kruskal-Wallis | H = 14.28 | 0.0008 | ✅ Yes |
| 6 | Lab turnaround across test categories | Kruskal-Wallis | H = 23.00 | 0.0001 | ✅ Yes |
| 7 | Rating: wait-time vs positive feedback | Mann-Whitney U | U = 0.5 | 0.1723 | ❌ No (n = 1 in one group) |
| 8 | Inventory value across medicine categories | Kruskal-Wallis | H = 5.45 | 0.7085 | ❌ No |

**Analyst judgement calls**
- My first pharmacy test (margin % by category) returned NaN because margin is constant at 50%. I recognised the variable had no variance and **replaced it with inventory capital value**, a meaningful test.
- The first surgical-billing test used a flag that left one group too small. I **redefined groups using `surgery_charges > 0`** to get a valid comparison.
- Non-significant results are reported honestly, not hidden.

---

## 📈 Power BI Dashboard

> 📸 Add your screenshots to an `images/` folder using the names below.

### Patient Dashboard: individual patient 360
![Patient Dashboard](images/patient_dashboard.png)
Per-patient view: demographics, diagnosis, assigned doctor, star rating and feedback, admission/discharge dates, total bill, medicines dispensed (month × weekday heatmap), charges by type and medicine quantities.

### Doctor Dashboard: performance and commission calculator
![Doctor Commission](images/doctor_commission.png)
Doctor profile, salary, specialisation, appointments, patients' spend, commission earned and a **what-if commission calculator** (commission-rate and patient-spend sliders driving live DAX measures).

### Clinical Operations Dashboard
![Doctor Operations](images/doctor_operations.png)
Patients by age category (31–45 is the largest group at 13, then 46–60 at 10), bed availability by room type (General / ICU / Private), abnormal test results and doctor appointments.

### Hospital and Finance Dashboards
![Hospital Overview](images/hospital_overview.png)
![Finance](images/finance.png)

| KPI | Value |
|---|---|
| Patients / Doctors / Staff | 30 / 15 / 20 |
| Bills / Total billed | 30 / **₹713.81K** |
| Medicine units sold | **3,928** |
| Doctor payroll | ~₹4M |
| Charge mix | Surgery ₹0.43M · Room ₹0.17M · Test ₹0.05M · Other ₹0.03M · Fees ₹0.02M |
| Pharmacy | Monthly medicine sales (peak in June), stock vs sale by medicine and by supplier |

---

## 💡 Recommendations

1. **Protect and grow surgical throughput.** Surgery is ~60% of revenue and the strongest billing driver (ρ = 0.81). Prioritise OT scheduling and surgeon availability.
2. **Expand capacity in high-yield, low-cost departments** such as Urology, which shows the best revenue-to-opex ratio in this sample.
3. **Address wait-time friction.** The only wait-related review scored the lowest rating (3.0); introduce queue tracking and appointment-slot optimisation.
4. **Reduce diagnostic delay** in Biochemistry, Hematology and Pathology, which lag same-day Radiology and Cardiology.
5. **Pharmacy:** act on the Ceftriaxone near-expiry flag; review the flat 50% margin for price-sensitive fast movers.
6. **Fix data capture at source**: unify phone/e-mail fields, enforce discharge dates, and de-duplicate dispensing records (12 duplicates found).

---

## ⚠️ Limitations (being upfront)

- **Small sample** (30 patients, 30 bills). Findings are directional, not population-level; this is why non-parametric methods were used.
- Only one wait-time feedback record exists, so the feedback-theme comparison is underpowered.
- NLP tagging is keyword-based, not a trained model.
- Pharmacy margin is uniform across SKUs, limiting profitability analysis.

---

## 📁 Repository Structure

```
Hospital-Management-Analytics/
│
├── README.md
├── hospital_management_analysis.ipynb     # Python EDA, feature engineering, statistics
│
├── sql/
│   ├── auditing.sql                       # NULL, duplicate and validity checks (15 tables)
│   ├── cleaning.sql                       # Standardisation and fixes
│   ├── joins.sql                          # vw_patient_360_master
│   └── insights.sql                       # Business queries
│
├── data/
│   ├── 1_patient_360_enriched.csv
│   ├── 5_hospital_statistical_results.csv
│   ├── 7_department_opex_pnl.csv
│   ├── lab_diagnostics_summary.csv
│   ├── patient_feedback_themes.csv
│   └── pharmacy_inventory_analysis.csv
│
├── powerbi/
│   └── Hospital_Dashboard.pbix
│
└── images/                                # Dashboard screenshots
```

---

## ▶️ How to Reproduce

```bash
# 1. Load the 15 CSVs into MySQL database `Hospital_analysis`
# 2. Run sql/auditing.sql → cleaning.sql → joins.sql

# 3. Python environment
pip install pandas numpy matplotlib seaborn scipy sqlalchemy pymysql

# 4. Set credentials as environment variables (never hard-code them)
export DB_USER=your_user
export DB_PASSWORD=your_password

# 5. Run the notebook
jupyter notebook hospital_management_analysis.ipynb
```

---

## 👩‍💻 About Me

**Sonam Gupta**: Computer Science student and aspiring Data Analyst skilled in **SQL, Python, Power BI and Machine Learning**.

📫 **Connect:** [LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username) · your.email@example.com

> *Open to Data Analyst opportunities. If this project resonates with what your team is building, I'd love to talk.*

⭐ If you found this project useful, please star the repo!
