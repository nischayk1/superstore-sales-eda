# Superstore Sales — Exploratory Data Analysis

An end-to-end exploratory data analysis (EDA) of US retail transactions using Python to understand sales performance, profitability, customer segments, regional trends and the relationship between discounts and profit.

## Business Objectives

- Identify the most profitable products, categories and regions.
- Understand customer purchasing patterns and segment performance.
- Explore seasonal sales trends and year-over-year performance.
- Identify loss-making products and discount levels associated with losses.
- Develop data-driven recommendations for retail decision-making.

## Dataset

[Sample Superstore — Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

| Attribute | Details |
| --- | --- |
| Period | 2014–2017 |
| Order lines | 9,994 |
| Original columns | 21 |
| Unique orders | 5,009 |
| Unique customers | 793 |
| Geography | United States |
| Product categories | Furniture, Office Supplies, Technology |

## Key Performance Indicators

| Metric | Value |
| --- | ---: |
| Total sales | $2,297,200.86 |
| Total profit | $286,397.02 |
| Overall profit margin | 12.47% |
| Units sold | 37,873 |
| Loss-making order lines | 1,871 |

## Tools and Technologies

Python · Pandas · NumPy · Matplotlib · Seaborn · Plotly · Jupyter Notebook

## Analysis Workflow

| Stage | Analysis |
| --- | --- |
| Data exploration | Dataset shape, data types and missing-value checks |
| Data preparation | Removed the constant Country column, converted dates and extracted year and month features |
| Sales and profit | Revenue, profit, quantity and transaction-level performance |
| Category and regional analysis | Compared sales and profitability across categories and regions |
| Product analysis | Ranked products by sales, profit, losses and quantity |
| Customer analysis | Compared customer performance and segment-level metrics |
| Time-series exploration | Monthly and annual sales and profit trends |
| Discount analysis | Compared total and average profit across discount levels |
| Shipping analysis | Compared shipping modes by sales, profit and unique orders |
| Statistical analysis | Descriptive statistics, quartiles and Pearson correlations |
| Visualization | Bar charts, line charts, scatter plots, heatmaps and an interactive Plotly chart |

The supplied dataset contains no missing values.

## Key Findings

- **Technology leads:** Generated $836,154 in sales and $145,455 in profit, leading all three categories.
- **Furniture underperforms:** Despite approximately $742,000 in sales, it generated only $18,451 in profit.
- **Regional differences:** West led with $725,458 in sales and $108,418 in profit. Central recorded the lowest total profit ($39,706).
- **Discounts and profitability:** Every observed discount level of 30% or more had negative average profit. Non-discounted order lines averaged $66.90 in profit.
- **Product performance:** The Canon imageCLASS 2200 Advanced Copier led product-level sales and profit, while the Cubify CubeX 3D Printer Double Head Print generated approximately $8,880 in losses.
- **Seasonality:** 2017 was the strongest year for sales and profit; November recorded the highest combined sales across the four years.
- **Customer segments:** Consumer generated the highest total sales and profit.
- **Shipping:** Standard Class generated the highest total sales and profit among shipping modes.

## Business Recommendations

- Review pricing and promotional strategies for low-margin furniture products.
- Investigate loss-making products and regional profitability gaps.
- Test tighter discount limits while monitoring sales volume and profit.
- Use historical seasonal patterns to inform inventory and promotional planning.

These recommendations are based on historical descriptive analysis, not causal evidence or forecasts.

## Repository Structure

```text
superstore-sales-eda/
├── Sales_Analysis.ipynb
├── Sample_Superstore.csv
├── requirements.txt
└── README.md
```

## How to Run

Download or clone this repository using its GitHub **Code** menu, then open a terminal in the project directory.

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook Sales_Analysis.ipynb
```

Ensure the CSV is named `Sample_Superstore.csv` and is in the same directory as the notebook. Run all cells from top to bottom.

## Future Improvements

- Build an interactive Power BI dashboard.
- Explore customer segmentation and repeat purchasing behaviour.
- Investigate product-level discount strategies and profitability.
- Explore sales forecasting with appropriate validation.

## Project Contributor

**[Nischay Kumar](https://github.com/nischayk1)**

[GitHub](https://github.com/nischayk1) · [LinkedIn](https://www.linkedin.com/in/nischay-kumar-0121252b9/)

This repository documents a collaboratively developed EDA project.
