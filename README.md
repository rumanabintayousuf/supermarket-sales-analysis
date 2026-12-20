# Supermarket Sales Data Analysis

<p align="center">
  <strong>Exploratory Data Analysis · Retail Analytics · Business Insights</strong>
</p>

<p align="center">
  A Python-based analysis of 1,000 supermarket transactions to understand revenue patterns, product performance, customer behaviour, and operational trends.
</p>

---

## Project Overview

This project analyzes transaction-level supermarket sales data to uncover patterns that can support data-driven retail decisions. The workflow combines data inspection, exploratory data analysis (EDA), statistical analysis, outlier detection, correlation analysis, and business-focused visualizations.

The goal is not only to describe what happened, but also to translate the findings into practical questions and recommendations for retail management.

## Business Questions

- Which product lines generate the highest and lowest revenue?
- How do the supermarket branches compare in total and average sales?
- Do Member customers generate more sales per transaction than Normal customers?
- At what time of day are sales highest?
- Which payment methods are used most frequently?
- How are numerical sales variables related to one another?
- Are there unusually high or low transaction values that deserve investigation?
- Do customer ratings appear to move with transaction sales?

## Dataset

| Attribute | Description |
|---|---|
| Source | [Kaggle – Supermarket Sales](https://www.kaggle.com/datasets/faresashraf1001/supermarket-sales) |
| Records | 1,000 transactions |
| Features | 17 columns |
| Domain | Retail / Supermarket Analytics |
| Granularity | One row per transaction |

The dataset includes invoice identifiers, branch and city, customer type, gender, product line, unit price, quantity, sales, date and time, payment method, cost of goods sold, gross income, and customer rating.

## Technology Stack

- **Python** – analysis and programming
- **Pandas** – data manipulation and aggregation
- **NumPy** – numerical operations
- **Matplotlib** – chart construction
- **Seaborn** – statistical visualization
- **Jupyter Notebook** – interactive analysis

## Analysis Workflow

1. **Data loading and inspection** – reviewed dataset dimensions, columns, data types, and descriptive statistics.
2. **Data quality checks** – checked missing values and duplicate records.
3. **Exploratory analysis** – compared sales by product line, branch, customer type, payment method, and transaction hour.
4. **Statistical analysis** – calculated measures of central tendency, dispersion, quartiles, and the interquartile range (IQR).
5. **Outlier investigation** – used IQR boundaries to flag unusual sales observations for review.
6. **Correlation analysis** – examined Pearson correlations among selected numerical variables.
7. **Business interpretation** – summarized performance patterns and developed practical recommendations.

## Key Findings

### Overall Performance

| KPI | Result |
|---|---:|
| Total sales revenue | 322,966.75 |
| Number of transactions | 1,000 |
| Quantity sold | 5,510 |
| Total gross income | 15,379.37 |
| Average sales per transaction | 322.97 |
| Average customer rating | 6.97 / 10 |

### Product Line Performance

- **Food and beverages** recorded the highest total sales: **56,144.84**.
- **Health and beauty** recorded the lowest total sales: **49,193.74**.
- **Home and lifestyle** had the highest average transaction sales: **336.64**.

### Branch Performance

| Branch | Total sales | Average sales per transaction |
|---|---:|---:|
| Giza | 110,568.71 | 337.10 |
| Alex | 106,200.37 | 312.35 |
| Cairo | 106,197.67 | 319.87 |

Giza led the branches in both total sales and average transaction value.

### Customer Segments

- Member customers generated **58.74%** of total sales; Normal customers generated **41.26%**.
- Average sales per Member transaction were **335.74**, compared with **306.37** for Normal customers.
- Normal customers had a slightly higher average rating (**7.04**) than Member customers (**6.92**).

### Transaction Time and Payments

- The highest hourly sales occurred at **7 PM**, with **39,699.51** in sales.
- The lowest recorded hourly sales occurred at **8 PM**, with **22,969.53**.
- **Ewallet** was the most frequently used payment method (**345 transactions**).
- **Cash** generated the highest total sales among payment methods (**112,206.57**).

### Statistical and Relationship Analysis

- The IQR method flagged **9 transactions (0.9%)** as potential high-value outliers. These observations were retained; statistical outliers are not automatically data errors.
- Quantity and Sales had a positive correlation of **0.706**.
- Unit Price and Sales had a positive correlation of **0.634**.
- Sales and Customer Rating had a correlation of **-0.036**, indicating almost no linear relationship in this dataset.
- Sales, COGS, and Gross Income are mathematically related fields. Their perfect correlations should not be interpreted as independent causal evidence.

## Visualizations

The figures below are exported from the analysis notebook.

### 1. Key Performance Indicator Dashboard

A compact overview of branch revenue, product-line revenue, customer segments, and rating distribution.

![KPI dashboard](images/kpi_dashboard.png)

### 2. Product Line Sales

Compares total sales across product lines. Food and beverages leads, while Health and beauty has the lowest total sales.

![Total sales by product line](images/product_line_sales.png)

### 3. Branch Sales Performance

Compares total sales generated by each branch. Giza records the highest branch revenue.

![Total sales by branch](images/branch_sales.png)

### 4. Hourly Sales Trend

Shows how sales vary throughout the trading day and highlights the 7 PM peak.

![Hourly sales performance](images/hourly_sales.png)

### 5. Customer Segment Comparison

Compares average transaction sales between Member and Normal customers.

![Average sales by customer type](images/customer_type_average_sales.png)

### 6. Sales Distribution and Outliers

The histogram shows the shape of transaction sales, while the boxplot helps identify unusually high observations.

| Sales distribution | Outlier analysis |
|---|---|
| ![Sales distribution](images/sales_distribution.png) | ![Sales boxplot](images/sales_boxplot.png) |

### 7. Correlation Heatmap

Visualizes Pearson correlations among selected numerical variables. The strong relationships among Sales, COGS, and Gross Income reflect their mathematical connection.

![Correlation heatmap](images/correlation_heatmap.png)

### 8. Payment Method Usage

Compares transaction counts by payment method. Ewallet is the most frequently used method; transaction count and total sales are different measures.

![Payment method transaction counts](images/payment_method_transactions.png)

### 9. Sales and Customer Rating

The scatter plot shows the relationship between transaction sales and customer ratings. The observed correlation is close to zero.

![Sales versus customer rating](images/sales_vs_rating.png)

## Business Recommendations

1. **Build on customer loyalty:** Member customers contribute a larger share of revenue and have a higher average transaction value. Review loyalty benefits and repeat-purchase behaviour to understand what drives this difference.
2. **Plan for evening demand:** The 7 PM sales peak can inform staff scheduling, replenishment, and checkout capacity. Validate the pattern over a longer period before making permanent staffing changes.
3. **Investigate lower-revenue categories:** Review pricing, product availability, promotions, and customer preferences in Health and beauty rather than assuming low revenue has a single cause.
4. **Study high-performing branch practices:** Investigate what contributes to Giza's stronger sales performance and assess whether those practices can be applied elsewhere.
5. **Separate payment frequency from value:** Ewallet leads by transaction count, while Cash leads by total sales. Track both metrics when making payment or checkout decisions.
6. **Use ratings with context:** Since sales and ratings have almost no linear relationship, evaluate customer satisfaction using product-line and branch-level feedback rather than transaction value alone.

## Repository Structure

```text
Supermarket-Sales-Data-Analysis/
├── README.md
├── Sales_Analysis.ipynb
├── supermarket_sales.csv
└── images/
    ├── branch_sales.png
    ├── correlation_heatmap.png
    ├── customer_type_average_sales.png
    ├── hourly_sales.png
    ├── kpi_dashboard.png
    ├── payment_method_transactions.png
    ├── product_line_sales.png
    ├── sales_boxplot.png
    ├── sales_distribution.png
    └── sales_vs_rating.png
```

## How to Run

1. Clone or download this repository.
2. Install the required packages:

   ```bash
   pip install numpy pandas matplotlib seaborn jupyter
   ```

3. Place `supermarket_sales.csv` in the project directory.
4. Open `Sales_Analysis.ipynb` in Jupyter Notebook.
5. Update the dataset-loading path in the notebook to the location of the CSV file on your computer.
6. Run the notebook cells in order.

## Skills Demonstrated

`Python` · `Pandas` · `NumPy` · `EDA` · `Data Cleaning` · `Statistical Analysis` · `Data Visualization` · `Correlation Analysis` · `Outlier Detection` · `Customer Segmentation` · `Business Insights`

## Limitations

- This is a descriptive analysis of a single 1,000-transaction dataset; it does not establish causation.
- The dataset covers a limited time period and a small number of branches.
- Recommendations should be validated with additional operational, inventory, and customer data before implementation.
- Potential outliers were identified for investigation, not removed automatically.

## Conclusion

This project demonstrates an end-to-end exploratory analysis of retail transaction data, from data inspection and statistical investigation to visual storytelling and business recommendations. It provides a practical foundation for applying Python analytics to retail decision-making.

---

**Project type:** Data Analytics / Exploratory Data Analysis  
**Status:** Completed
