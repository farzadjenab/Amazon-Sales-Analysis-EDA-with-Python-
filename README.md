# Amazon Sales Analysis – Exploratory Data Analysis (EDA)

A complete exploratory data analysis of Amazon product sales, pricing, discounts, ratings, and customer reviews. Includes data cleaning, preprocessing, derived features, and multiple visual insights using Python. Designed as a clear and beginner‑friendly data analysis project.

---

## Overview

This project performs an end‑to‑end exploratory data analysis (EDA) on an Amazon sales dataset containing product information, pricing metrics, discount percentages, customer ratings, and review metadata.  
The goal is to clean inconsistent fields, extract structured insights, and visualize meaningful patterns that help understand product behavior across categories.

---

## Dataset

The dataset includes **1,466 rows** and **16 columns**, containing:

- `product_id`  
- `product_name`  
- `category`  
- `discounted_price`  
- `actual_price`  
- `discount_percentage`  
- `rating`  
- `rating_count`  
- `about_product`  
- `user_id`  
- `user_name`  
- `review_id`  
- `review_title`  
- `review_content`  
- `img_link`  
- `product_link`  

A new column created during analysis:

- **`main_category`** — derived from the first segment of the `category` field

---

## Data Cleaning & Preprocessing

Key cleaning steps implemented in the notebook:

- Removed currency formatting from price fields and converted to float  
- Cleaned `discount_percentage` and converted to decimal values  
- Converted `rating_count` to numeric and filled missing values using median  
- Removed corrupted rating entries (e.g., “|”)  
- Added `main_category` using category splitting  
- Removed duplicate `product_id` entries  
- Checked for missing values across columns  
- Verified dataset integrity after cleaning

These steps ensured the dataset was fully standardized before analysis.

---

## Exploratory Data Analysis (EDA)

This notebook includes several visual analyses:

### Category Insights
- Count of products per main category  
- Average rating per category  

### Rating Behavior
- Rating distribution  
- Rating vs discounted price (log scale)  
- Rating vs number of ratings (log scale)  

### Price & Discount Analysis
- Correlation matrix of numerical features  
- Top 10 highest-discount products  
- Top 10 most-reviewed products  

These visuals provide a clear understanding of customer behavior, pricing effects, and category-level performance.

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

---

## Repository Structure
├── Amazon Sales.ipynb # Complete analysis notebook

├── amazon.csv # Raw dataset

└── README.md # Project documentation


---

## How to Run

1. Clone or download the repository  
2. Install dependencies:  
   `pip install pandas numpy matplotlib seaborn`  
3. Open the notebook in Jupyter  
4. Run each cell to reproduce the entire analysis  

---

## Contact

For improvements, suggestions, or collaboration opportunities:  
jenabfarzad@yahoo.com
