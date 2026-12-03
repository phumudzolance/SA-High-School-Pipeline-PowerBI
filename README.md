# South Africa High School Subject-to-Employment Pipeline Analysis (Power BI & Business Case)

An end-to-end **Data & Business Analytics portfolio project** examining how Grade 10–12 Pure Mathematics attrition impacts Bachelor-level National Senior Certificate (NSC) pass rates and youth unemployment across South Africa's 9 provinces.

---

## Executive Summary
Across the 2023–2025 matriculation cohort (**746,110** Grade 12 candidates writing in 2025), **25.8%** of learners enrolled in Grade 10 Pure Mathematics dropped the subject before Grade 12—while national youth unemployment (ages 15–24) sits at **63.1%** (Stats SA QLFS Q3 2026).

Using an interactive **2-page Power BI dashboard** and a **2-page Strategic Business Case**, this project models the provincial relationship between gateway-subject retention and university-qualifying Bachelor passes (**46.2%** national weighted average), showing that a targeted **+10% Bachelor pass rate lift** unlocks **+34,451 additional Bachelor passes** annually.

---

## Repository Contents
* `SA_High_School_Pipeline_Analysis.pbix` — Interactive 2-page Power BI report (`Executive Overview` & `Intervention Simulator`).
* `SA_High_School_Pipeline_Business_Case.pdf` — 2-page executive Business Case with root-cause analysis, provincial scenario table, and 4-phase rollout roadmap.
* `Executive_Overview.png` — Screenshot of Page 1 (KPI summary, provincial scatter plot, and Pure Maths attrition rankings).
* `Intervention_Simulator.png` — Screenshot of Page 2 (What-If parameter slider and provincial pass-lift simulator).

---

## Dashboard Architecture & Technical Stack
* **Power Query (ETL):** Cleaned and standardized multi-source 2021–2025 DBE NSC cohort results and Stats SA QLFS Q3 2026 provincial labor metrics.
* **DAX & Data Modeling:** Built dynamic measures (`Pure Maths Attrition %`, `Weighted Bachelor Pass %`, `Simulated Additional Passes`) and a live **What-If Parameter (`Target Lift %`)** to simulate `+5%`, `+10%`, and `+15%` intervention tiers.
* **Business Analysis:** Translated analytical findings into a 3-pillar school retention program and phased governance roadmap.

---

## Key Provincial Findings (2025 NSC & Q3 2026 QLFS)

| Metric | National Baseline | Highest Provinces | Lowest Provinces |
| :--- | :--- | :--- | :--- |
| **Pure Maths Attrition (Gr10 → Gr12)** | **25.8%** | Northern Cape (30.3%), Eastern Cape (30.2%) | Gauteng (21.4%), Western Cape (23.3%) |
| **Weighted Bachelor Pass Rate (2025)** | **46.2%** | Western Cape (51.0%), Gauteng (49.6%) | Eastern Cape (40.1%), Northern Cape (41.6%) |
| **Youth Unemployment (Ages 15–24)** | **63.1%** | Eastern Cape (71.4%), North West (68.2%) | Western Cape (46.8%), Gauteng (61.9%) |
| **+10% Lift Yield (Additional Passes)** | **+34,451** | KwaZulu-Natal (+8,749), Gauteng (+7,048) | Northern Cape (+619), Free State (+1,788) |

---

## Author
**Phumudzo Lance Nemudivhiso**  
BCom Information Systems Student (Class of 2026) — University of Fort Hare  
[LinkedIn](https://www.linkedin.com/in/phumudzo-nemudivhiso-6a0b40339/) | [GitHub](https://github.com/phumudzolance)
