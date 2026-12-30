# Olist Delivery Investigation

## Project Overview

An exploratory data analysis project investigating e-commerce delivery performance, seller outcomes, and customer satisfaction using the Brazilian Olist E-Commerce Public Dataset.

The project uses Python to examine delivery delays, identify differences in seller delivery outcomes, and explore the relationship between delivery performance and customer review scores.

## Objectives

- Analyse overall delivery performance against estimated delivery dates.
- Identify patterns in late deliveries and their severity.
- Examine monthly delivery trends.
- Compare seller delivery performance.
- Investigate customer satisfaction across on-time and late deliveries.
- Derive actionable business insights from the analysis.

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Key Findings

- **91.89%** of analysed orders were delivered on or before their estimated delivery dates.
- **8.11%** of analysed orders were delivered late.
- Among late orders, **34.01%** were delayed by up to 3 days, while **4.60%** experienced delays exceeding 30 days.
- March 2018 recorded the highest late-delivery rate (approximately **21.36%**) among months with at least 100 delivered orders.
- Seller late-delivery rates varied, with the highest observed rate among sellers meeting the 30-delivered-order threshold reaching **36.36%**.
- Average customer review scores were **4.30** for on-time deliveries and **2.57** for late deliveries.
- Delivery delay and review score showed a weak negative Spearman correlation of approximately **-0.176**.

## Methodology

1. **Data Cleaning & Preparation:** Loaded datasets, inspected missing values, converted date columns, and investigated data quality issues.
2. **Delivery Analysis:** Calculated delivery duration and delays relative to estimated delivery dates.
3. **Seller Analysis:** Examined single-seller orders and compared delivery outcomes for sellers with at least 30 delivered orders.
4. **Customer Review Analysis:** Investigated review-score distributions and compared customer satisfaction across delivery statuses.
5. **Visualisation:** Created charts using Matplotlib and Seaborn to communicate key findings.
6. **Business Insights:** Summarised findings and developed recommendations based on observed patterns.

## Project Structure

```text
Olist_Delivery_Investigation/
│
├── data/                  # Raw datasets (not included)
│
├── notebooks/
│   └── 01_Exploratory_Data_Analysis.ipynb
│
├── README.md
└── .gitignore
```

## How to Run

1. Clone this repository.
2. Download the Brazilian E-Commerce Public Dataset by Olist from Kaggle.
3. Place the extracted CSV files inside a folder named `data/` in the project root.
4. Open the notebook using Jupyter Notebook.
5. Run the notebook cells sequentially.

## Limitations

- The analysis uses historical Brazilian e-commerce data and may not represent current delivery conditions.
- Delivery performance is measured against estimated delivery dates, which are used as the dataset's benchmark.
- Delivered orders without valid customer delivery timestamps were excluded from delivery analysis.
- Seller analysis focuses on single-seller orders to avoid attributing an order's delivery outcome to multiple sellers.
- The 30-order seller threshold is an analytical choice and does not guarantee statistical reliability.
- The observed relationship between delivery delays and review scores does not establish causation.

## Dataset & Attribution

**Dataset:** Brazilian E-Commerce Public Dataset by Olist

**Source:** [Kaggle – Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset is used for educational and analytical purposes. Please refer to the original dataset's licence and attribution requirements.

---

**Project Focus:** Exploratory Data Analysis | E-commerce | Delivery Performance | Seller Analysis | Customer Satisfaction
