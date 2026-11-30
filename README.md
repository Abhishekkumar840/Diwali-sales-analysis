# Diwali Sales Data Analysis

An exploratory data analysis (EDA) project in Python examining customer demographics, geographic distribution, occupational trends, and product performance from Diwali sales data (`Diwali Sales Data.csv`).

## Project Overview

The goal of this analysis is to understand buyer behavior and sales revenue across different customer segments during the Diwali sales period so marketing and merchandising teams can target high-value cohorts more effectively.

### Tech Stack & Libraries
* **Python**
* **Pandas & NumPy** — data cleaning, aggregation, and summary statistics
* **Matplotlib & Seaborn** — count plots and bar charts for exploratory visualization

---

## Data Cleaning & Preparation

1. **Initial Inspection:** Loaded `11,251` rows and `15` columns using `unicode_escape` encoding.
2. **Dropped Blank Columns:** Removed `Status` and `unnamed1` (both contained `0` non-null values).
3. **Handled Missing Values:** Identified `12` null entries in `Amount` and dropped incomplete rows, leaving `11,239` records across `13` columns.
4. **Type Casting:** Converted `Amount` from `float64` to integer (`int32`).
5. **Column Naming:** Demonstrated renaming `Marital_Status` to `Shaadi` for readability.

---

## Exploratory Data Analysis & Key Findings

* **Gender:** Female shoppers account for the majority of buyers and generate higher total sales (`Amount`) than male shoppers.
* **Age Group:** The **26–35 years** age bracket is the largest buyer segment—especially among women—and contributes the highest total sales value.
* **Geography (State):** **Uttar Pradesh**, **Maharashtra**, and **Karnataka** lead in both total order volume (`Orders`) and total revenue (`Amount`) among the top 10 states.
* **Marital Status:** Married buyers—particularly married women—represent a larger share of customers and total spending than unmarried buyers.
* **Occupation:** Customers employed in **IT**, **Healthcare**, and **Aviation** make up the largest share of buyers and spending across occupations.
* **Product Category & Top Products:** **Food**, **Clothing & Apparel**, and **Electronics & Gadgets** drive the highest order counts and sales amounts, alongside top-selling individual `Product_ID` items by order volume.

---

## Conclusion

**Married women aged 26–35 years from Uttar Pradesh, Maharashtra, and Karnataka working in IT, Healthcare, and Aviation** are the primary customer segment most likely to purchase products from the **Food**, **Clothing**, and **Electronics** categories.

---

## How to Run

1. Place `Diwali Sales Data.csv` in your working directory.
2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn
