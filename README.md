# Global EV Infrastructure & Market Adoption Analysis

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Data Analysis](https://img.shields.io/badge/Data-Pandas%20%7C%20Seaborn-orange.svg)]()

A comprehensive data analysis repository examining global Electric Vehicle (EV) sales, infrastructure development, and brand adoption trends leading up to 2026. This project leverages Python, Pandas, Matplotlib, and Seaborn to process datasets, model correlation metrics, and generate production-ready visualizations that highlight the interplay between charging networks and EV market growth.

---

## 📌 Project Overview

As the global automotive sector shifts toward sustainable mobility, understanding the dynamics between charging infrastructure deployment and consumer EV adoption is critical. This project processes multi-year international datasets to:
1. **Analyze Charging Infrastructure Growth:** Map public charger expansion from 2023 through 2026.
2. **Evaluate EV Brand Performance:** Identify leading EV manufacturers by sales volume and market share.
3. **Model Infrastructure vs. Adoption Correlations:** Assess whether charging station availability directly correlates with sales.
4. **Examine Regional & Vehicle Distribution:** Uncover geographic sales profiles across different countries and vehicle segments (e.g., BEVs, PHEVs).

---

## 📂 Repository Structure

The codebase is organized according to professional, production-ready open-source standards:

```text
ev-infrastructure-analysis/
├── data/
│   ├── ev_infrastructure.csv                             # Multi-year public charger historical data (2023-2025)
│   └── global_ev_market_charging_infrastructure_2026.csv # Comprehensive global EV sales & charger network data (2026)
├── notebooks/
│   └── ev_infrastructure_analysis.ipynb                  # Fully-commented, interactive analysis & plotting notebook
├── .gitignore                                            # Pre-configured version control ignore profiles
├── LICENSE                                               # Standard open-source MIT License
├── README.md                                             # Project documentation and guide
└── requirements.txt                                      # Standard dependency manifest
```

---

## 📊 Analytical Core & Key Visualizations

The Jupyter Notebook is divided into streamlined phases representing an industry-standard analytical pipeline:

1. **Data Preprocessing & Standardizing:** Loading the datasets, cleansing white spaces from column headings, and standardizing snake_case identifiers.
2. **Infrastructure Expansion Modeling:** Aggregating historical public charger counts with 2026 projections to visualize expansion over time (using both line and filled area views).
3. **Brand Market Share & Volume:** Aggregating sales metrics to isolate top-tier brands and plot market share concentrations using pie charts and sorted bars.
4. **Bivariate & Correlation Analysis:** Mapping correlation coefficients across EV Sales Units, Charging Stations, and Battery Capacity using an annotated correlation heatmap and scatter plots.
5. **Distribution & Regional Profiles:** Profiling sales metrics via Histograms, Boxplots, and Violin plots to expose distribution skew, and generating stacked bar charts comparing sales across countries and vehicle types.

---

## 🚀 Getting Started

### 1. Prerequisites
Make sure you have **Python 3.8+** installed on your system.

### 2. Installation
Clone this repository to your local machine and install the required dependencies:

```bash
# Clone the repository (or extract files)
cd ev-infrastructure-analysis

# (Optional) Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install the required packages
pip install -r requirements.txt
```

### 3. Running the Analysis
Launch Jupyter Notebook or JupyterLab to interact with the visualizations:

```bash
jupyter notebook notebooks/ev_infrastructure_analysis.ipynb
```

Alternatively, you can open and run the notebook directly in **VS Code** with the Jupyter Extension enabled.

---

## 🛠️ Technologies & Libraries Used

* **Pandas**: High-performance data manipulation and aggregation.
* **Matplotlib**: Flexible, low-level plotting engine for line, bar, scatter, pie, and boxplots.
* **Seaborn**: High-level statistical visualization including heatmaps and violin plots.
* **Jupyter Notebook**: Interactive environment for reproducible research.

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.
