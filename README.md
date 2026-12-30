# Task 001 – E-commerce Order, Customer & Revenue Analysis

## Project Overview

This project analyzes an e-commerce dataset using Python in Jupyter Notebook. It combines customer, order, and order-item information to examine sales performance, customer value, delivery delays, returns, and payment-related order outcomes.

The analysis is documented in `Task_001.ipynb`, and the Excel workbook used by the notebook is provided as `Task_001_Dataset.xlsx`.

## Dataset

The Excel workbook contains three worksheets:

| Worksheet | Records | Description |
|---|---:|---|
| `customers` | 600 | Customer details, city, age, signup date, and referral source |
| `orders` | 4,000 | Order dates, delivery dates, order status, and payment mode |
| `order_items` | 9,896 | Product, category, quantity, and price details |

The order dates in the dataset range from 1 January 2022 to 10 March 2024.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Excel (`.xlsx`)

## Analysis Performed

The notebook includes:

1. Loading and inspecting the three Excel worksheets.
2. Checking missing values and reviewing order statuses and payment modes.
3. Calculating item and order values.
4. Combining customer, order, and order-item data.
5. Calculating delivery delays and identifying repeat customers.
6. Segmenting customers by net revenue and return risk.
7. Comparing customer value and repeat-customer behaviour.
8. Comparing return-related value by product category.
9. Evaluating return and cancellation rates by payment mode.
10. Exploring business questions and presenting data-backed recommendations.

## Visualizations

The notebook creates the following charts:

- Monthly delivered revenue trend
- Customer value segmentation
- Value-weighted return rate by product category
- Delivery delay versus order value
- City versus category delivered-revenue heatmap

## Selected Findings

Based on the calculations in the notebook:

- UPI has the highest combined return and cancellation rate among the three payment modes, at approximately 30.11%.
- Mumbai has the highest average delivery delay among the cities in the dataset, at approximately 5.34 days.
- Pune has the highest return-related order-value loss, approximately ₹1,299,663.
- Electronics has the highest returned item value, approximately ₹1,502,914, and a value-weighted return rate of approximately 18.79%.
- The customer-level comparison shows 587 repeat customers and 13 one-time customers in this dataset.

These are descriptive findings from the supplied dataset; they do not by themselves establish the causes of returns, cancellations, or delivery delays.

## How to Run the Notebook

1. Download or clone this repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl
   ```

4. Keep `Task_001.ipynb` and `Task_001_Dataset.xlsx` in the same directory.
5. Open `Task_001.ipynb` in Jupyter Notebook or JupyterLab.
6. Run the notebook cells from top to bottom.

## Repository Structure

```text
Task-001-Order-Analysis/
├── README.md
├── Task_001.ipynb
└── Task_001_Dataset.xlsx
```

## Author

**Aditya Rajabansi**

Data Analytics Project
