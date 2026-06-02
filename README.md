# Rogers Communications — Customer Experience Optimization
### Churn Analysis & Friction Point Identification using Databricks & PySpark

---

## Problem Statement

Rogers Communications serves 5 million mobile customers across Canada. This project analyzes the post-purchase customer journey to identify key friction points across activation, billing, support, and promotions — and quantifies the revenue impact of addressing them.

**Goal:** Reduce churn, improve first-call resolution, and proactively address service issues using data-driven recommendations.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Databricks | Cloud data platform & notebook environment |
| PySpark | Large-scale data processing (5M rows) |
| Delta Lake | Versioned, ACID-compliant data storage |
| PySpark MLlib | Machine learning pipeline |
| Pandas & Matplotlib | Visualization and reporting |
| GitHub | Version control |

---

## Dataset

- **5,000,000** customer records
- **77 features** across activation, billing, support, satisfaction, and fraud
- Churn distribution: NOT CHURNED (96.95%) | VOLUNTARY DISCONNECT (2.39%) | NON-PAID DISCONNECT (0.66%)
- Source: `workspace.default.rogers_raw` (Databricks)

---

## Notebooks

| Notebook | Description |
|---|---|
| `01_data_ingestion.ipynb` | Schema enforcement, data quality checks, Delta Lake setup |
| `02_data_cleaning.ipynb` | Null handling, mixed-type column fixes, feature engineering (77 columns) |
| `03_eda.ipynb` | Exploratory analysis — activation, billing, support, satisfaction friction |
| `03b_diagnostic.ipynb` | Root cause analysis — causal chains, issue types, segment breakdowns |
| `04_modeling.ipynb` | Random Forest churn prediction model, feature importances, risk scoring |
| `05_recommendations.ipynb` | Business recommendations with projected revenue impact |

---

## Key Findings

### EDA
- Churned customers take **3–3.4x longer to activate** (94–105h vs 31h)
- **CSAT drops by half** for churned customers (1.5–1.85 vs 3.78)
- Billing dispute rate jumps from **31% → 43–45%** for churned
- Promotion applied correctly drops from **92% → 67–69%** for churned

### Diagnostic Analysis
- **66.9% of churned customers had 2+ simultaneous friction points** — churn is rarely caused by one problem
- Two distinct churn pathways identified:
  - **Path A (Activation-driven):** Slow activation → repeated support calls → low CSAT → churn
  - **Path B (Billing-driven):** Billing dispute unresolved → low CSAT → churn
- Fraud incidents carry the highest churn rate at **27.9%**
- Churn is **operational, not demographic** — all customer segments churn at ~3%

### Modeling
- **Random Forest** (PySpark MLlib) with class weights to handle 96.95/3.05% imbalance
- **AUC-ROC: 0.9437** | F1-Score: 0.9076
- Top 3 churn drivers:
  1. Customer Satisfaction Score (importance: 0.288)
  2. Support Interaction Count (importance: 0.242)
  3. Activation Time / Issue Type (importance: 0.055–0.162)

### Risk Tier Breakdown
| Tier | Customers | Avg Churn Prob | Annual Revenue |
|---|---|---|---|
| High Risk | 746,690 | 86.5% | $1.14B |
| Medium Risk | 524,968 | 24.4% | $708M |
| Low Risk | 3,728,342 | 0.4% | $5.1B |

---

## Recommendations & Projected Impact

| Recommendation | Customers Affected | Est. Annual Savings |
|---|---|---|
| Fix activation delays (target <48h) | 513,085 | $17.2M |
| Proactive support outreach for high-risk customers | 746,690 | $229.0M |
| Fix promotion application errors (target 98%+ correct) | 242,424 | $114.5M |
| **Total** | | **$360.7M/year** |

---

## How to Run

1. Import notebooks into your Databricks workspace
2. Ensure source data is available at `workspace.default.rogers_raw`
3. Run notebooks in order: `01 → 02 → 03 → 03b → 04 → 05`
4. Each notebook saves its output as a Delta table for the next stage

---

## Author

**Nintu Biju**  
Data Analyst | [GitHub](https://github.com/NintuBiju)
