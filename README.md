# Retail EDA Analysis

## Objective
The objective of this analysis is to explore and understand sales patterns across different retail stores by examining weekly sales behavior, the impact of holidays, store types, and store sizes. The goal is to identify key drivers of sales variability and uncover structural differences among stores that can support data-driven business insights and strategic decision-making.

## Dataset Source
The dataset used in this analysis is sourced from Kaggle:  
https://www.kaggle.com/datasets/manjeetsingh/retaildataset

The dataset contains weekly sales data along with store-level attributes such as store type, store size, and holiday indicators.

## Analysis Overview
The analysis includes:
- Data loading and validation
- Data cleaning and missing value handling
- Exploratory Data Analysis (EDA)
- Distribution analysis of weekly sales
- Impact analysis of holidays on sales
- Comparative analysis across store types and store sizes

## Key Insights
- Weekly sales exhibit a heavily right-skewed distribution, with a small number of weeks contributing disproportionately high sales.
- Holiday weeks are associated with higher and more variable weekly sales compared to non-holiday weeks.
- Store type is strongly associated with sales performance, with Types A and B showing higher sales levels and greater variability than Type C.
- Store size shows a positive but non-linear relationship with weekly sales, indicating that size alone does not fully explain sales differences.
- Store sizes and sales patterns suggest the presence of distinct store formats rather than a uniform retail structure.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
