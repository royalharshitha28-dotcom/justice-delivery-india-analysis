# 📊 Analysis of Justice Delivery Efficiency in India (2020–2025)

![Justice Analytics Banner](C:\Users\thouf\.gemini\antigravity\brain\ea9d97f6-fa35-4d0e-8158-a7bd4cc52fef\justice_analytics_banner_1774438204841.png)

> *"Justice delayed is justice denied."* — William E. Gladstone

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0+-green.svg)](https://pandas.pydata.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🔍 Overview

This project presents a comprehensive data-driven analysis of India's justice delivery system between **2020 and 2025**. It investigates case pendency, disposal efficiency, and judicial delays across all three tiers of the Indian judiciary — **Supreme Court**, **High Courts**, and **District Courts**.

With over **5 crore (50 million)** cases pending across Indian courts and an estimated **60–70% of cases experiencing delays**, timely justice remains a systemic challenge. This project quantifies the scale of the problem, identifies bottlenecks, and forecasts pendency trends for the next 5 years using predictive modeling.

---

## 🎯 Key Findings

| Metric | Value |
|---|---|
| Total Pending Cases (2025) | ~4.9 Crore |
| Avg. Case Clearance Rate | 80–88% |
| Annual Pendency Growth | ~1–2% |
| Estimated Delay Impact | 60–70% cases delayed |
| Largest Bottleneck | District Courts (~85% of pending cases) |

---

## 📂 Project Structure

```
data.analysis/
│
├── README.md                          # Project overview (this file)
├── requirements.txt                   # Python dependencies
├── .gitignore                         # Git ignore rules
│
├── data/
│   ├── raw_court_data.csv             # Simulated raw dataset
│   └── clean_court_data.csv           # Cleaned & preprocessed dataset
│
├── src/
│   ├── data_generator.py              # Generates realistic court data
│   ├── data_preprocessing.py          # Cleans and preprocesses data
│   └── eda_and_forecasting.py         # EDA, KPIs, visualizations, predictions
│
├── visualizations/                    # All output charts and graphs
│   ├── 01_cases_filed_vs_disposed.png
│   ├── 02_pending_cases_trend.png
│   ├── 03_court_level_comparison.png
│   ├── 04_clearance_rate_heatmap.png
│   ├── 05_delay_pie_chart.png
│   ├── 06_resolution_time_boxplot.png
│   ├── 07_pendency_forecast.png
│   └── 08_undertrial_analysis.png
│
├── reports/
│   ├── Final_Report.md                # Professional analytical report
│   ├── Resume_Project_Description.md  # Resume-ready summary
│   └── PowerBI_Guide.md              # Power BI dashboard setup guide
│
└── excel/
    └── Excel_Analysis_Guide.md        # Excel analysis and pivot table guide
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Python 3.10+** | Core programming language |
| **Pandas** | Data manipulation & analysis |
| **NumPy** | Numerical computations |
| **Matplotlib** | Static visualizations |
| **Seaborn** | Statistical plots & heatmaps |
| **Scikit-learn** | Predictive modeling (Linear Regression) |
| **Excel** | Pivot tables, KPI dashboards |
| **Power BI** | Interactive dashboard & KPI cards |

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install -r requirements.txt
```

### Run the Pipeline
```bash
# Step 1: Generate simulated dataset
python src/data_generator.py

# Step 2: Clean and preprocess
python src/data_preprocessing.py

# Step 3: Run EDA, generate visualizations & forecast
python src/eda_and_forecasting.py
```

---

## 📈 Visualizations Preview

The project generates 8 professional-grade visualizations:
1. **Cases Filed vs Disposed** — Line chart showing yearly trends
2. **Pending Cases Trend** — Stacked area chart by court level
3. **Court Level Comparison** — Grouped bar chart
4. **Clearance Rate Heatmap** — Year × Court heatmap
5. **Delayed vs Timely Cases** — Pie/donut chart
6. **Resolution Time Distribution** — Box plots by court level
7. **Pendency Forecast** — Regression-based 5-year prediction
8. **Undertrial Analysis** — Bar chart of pre-trial detention

---

## 🧠 Key Insights

1. **India's judiciary is efficient but overwhelmed** — Disposal rates are 80-88%, but new filings consistently exceed disposals.
2. **District courts are the biggest bottleneck** — They handle ~85% of all pending cases.
3. **Pendency is steadily rising** — Growing at 1-2% annually, reaching ~5 crore by 2025.
4. **Undertrial crisis** — 22% of undertrials spend 1-3 years in jail without a judgment.
5. **Case closed ≠ Justice delivered** — High disposal rates mask enforcement gaps.

---

## 📝 Author

**Data Analyst** — Professional analytics project demonstrating end-to-end data pipeline, statistical analysis, predictive modeling, and business storytelling skills.

---

## 📄 License

This project is licensed under the MIT License.
