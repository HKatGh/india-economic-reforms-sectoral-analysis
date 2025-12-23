# india-economic-reforms-sectoral-analysis
# 📊 Impact of Economic Policy Phases on Sectoral Growth in India

## 📌 Project Overview

This project examines how major **economic policy phases** in India have influenced **sectoral growth patterns** over the long run. Using **GDP and Gross Value Added (GVA)** data from **1950 to 2024**, the study evaluates whether policy regime shifts significantly affected growth in the **Services, Manufacturing, and Agriculture** sectors.

The analysis is conducted within a **multivariate statistical framework**, employing **ANOVA** and **Bonferroni post-hoc tests** to compare sectoral performance across distinct policy phases.

---

## 🎯 Objectives

* Analyze long-run sectoral growth trends in India
* Classify economic history into meaningful **policy phases**
* Test whether sectoral growth differs significantly across phases
* Identify which policy regimes contributed to statistically different outcomes
* Apply multivariate hypothesis testing techniques in an economic context

---

## 📂 Data Description

* **Variables:** GDP, GVA (sector-wise)
* **Sectors Covered:**

  * Services
  * Manufacturing
  * Agriculture
* **Frequency:** Annual
* **Time Period:** 1950–2024
* **Source:** Official national accounts data (RBI / MOSPI / World Bank)

---

## 🧩 Policy Phase Classification

The dataset is divided into three historically and economically distinct phases:

| Policy Phase | Period    | Description                                        |
| ------------ | --------- | -------------------------------------------------- |
| Phase I      | 1950–1991 | Pre-liberalization, planning and control regime    |
| Phase II     | 1991–2000 | Liberalization and structural reform transition    |
| Phase III    | 2000–2024 | Post-reform, globalization and services-led growth |

---

## 🧠 Methodology

### 1️⃣ Multivariate Analysis Framework

Sectoral growth rates are analyzed jointly to capture cross-sectoral differences and policy impacts over time.

---

### 2️⃣ Analysis of Variance (ANOVA)

One-way ANOVA is applied to test:

[
H_0: \mu_1 = \mu_2 = \mu_3
]

where (\mu_i) represents mean sectoral growth under each policy phase.

---

### 3️⃣ Bonferroni Post-Hoc Test

* Conducted following significant ANOVA results
* Controls for **Type I error** due to multiple comparisons
* Identifies **which specific policy phases differ** statistically

---

## 📈 Key Findings

* Statistically significant differences in **sectoral growth** across policy regimes
* Services sector shows **strong acceleration** in the post-2000 period
* Manufacturing exhibits uneven growth response to reforms
* Agricultural growth remains comparatively less sensitive to policy changes
* Bonferroni tests confirm **regime-specific growth differentials**

---

## 🛠️ Tools & Techniques

* Multivariate Analysis
* One-Way ANOVA
* Bonferroni Post-Hoc Test
* Statistical Hypothesis Testing

---

## 🧪 Technologies Used

* Python
* NumPy
* Pandas
* SciPy
* Statsmodels
* Matplotlib / Seaborn
* Jupyter Notebook

---

## 📁 Repository Structure

```
├── data/
│   └── sectoral_gdp_gva.csv
├── notebooks/
│   ├── data_preprocessing.ipynb
│   ├── policy_phase_classification.ipynb
│   └── anova_bonferroni_analysis.ipynb
├── results/
│   ├── tables/
│   └── plots/
├── README.md
```

---

## 🚀 How to Run the Project

### Clone the repository

```bash
git clone https://github.com/your-username/policy-phases-sectoral-growth.git
cd policy-phases-sectoral-growth
```


### Run analysis

Open Jupyter Notebook and execute notebooks in the `notebooks/` directory.

---

## 📌 Applications

* Economic Policy Analysis
* Development Economics
* Multivariate Statistics
* Applied Econometrics
* Academic & Policy Research

---

## 👤 Author

**Himanshu Kushwaha**
BS Economics, IIT Patna
Interests: Econometrics, Policy Analysis, Quantitative Methods

---

## 📜 License

This project is intended for **academic and research purposes**.

---

### 🔥 Why This Project Matters

This study demonstrates how **statistical inference tools** can be used to evaluate long-term policy effectiveness, offering a data-driven perspective on India’s structural transformation.
