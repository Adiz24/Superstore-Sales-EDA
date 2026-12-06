
# 📊 Superstore Sales Analysis Using Python

An Exploratory Data Analysis (EDA) project using Python to analyse the Sample Superstore dataset. This project explores sales, profit, discounts, customer segments and product performance through data cleaning, statistical analysis and visualisation to identify meaningful business insights.

## Project Overview

The objective of this project is to understand retail business performance, identify sales performance patterns and examine factors affecting profitability.

The analysis covers:
- Data exploration, cleaning and preprocessing.
- Sales performance across categories, sub-categories, segments and regions.
- Relationships between Sales, Profit and Discount.
- Statistical distributions, correlations and outlier detection.

## Technologies Used

- **Programming Language:** Python 3
- **Platform:** Google Colab
- **Libraries:**
  - `pandas` – Data manipulation and analysis.
  - `numpy` – Numerical operations.
  - `matplotlib` – Data visualisation.
  - `seaborn` – Statistical visualisation.
  - `openpyxl` – Reading Excel files.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Adiz24/Superstore-Sales-EDA.git
```

### 2. Navigate to the Project Folder

```bash
cd Superstore-Sales-EDA
```

### 3. Install Required Libraries

```bash
pip install -r Requirements.txt
```

### 4. Open the Notebook

Open `Superstore_Sales_EDA.ipynb` using Google Colab or Jupyter Notebook.

### 5. Load the Dataset

Upload `Superstore_Cleaned.xlsx` and update the file path in the notebook if required.

Run the notebook cells sequentially to reproduce the analysis and visualisations.

**Requirements:** Python 3.x and the libraries listed in `Requirements.txt`.

## Data Cleaning

The original dataset was inspected and cleaned before performing EDA.

| Details | Before Cleaning | After Cleaning |
|---|---:|---:|
| Rows | 9,994 | 9,994 |
| Columns | 21 | 21 |
| Missing Values | 11 | 0 |
| Duplicate Rows | 0 | 0 |

### Cleaning Steps

1. Inspected the dataset structure, dimensions and data types.
2. Identified 11 missing values in the Postal Code column.
3. Filled the missing Postal Code values for Burlington, Vermont, with `05401`.
4. Stored Postal Code as text to preserve leading zeros.
5. Checked for duplicate records.
6. Verified date and numerical data types.

## Key Insights

- **Category Performance:** Technology generated the highest total sales among the three product categories.
- **Sub-Category Performance:** Phones and Chairs were among the highest-selling sub-categories.
- **Customer Segments:** The Consumer segment contributed the highest total sales.
- **Regional Performance:** The West region recorded the highest total sales.
- **Sales and Profit:** Sales and Profit showed a positive correlation.
- **Discount and Profit:** Discount and Profit showed a negative correlation, indicating that higher discounts were generally associated with lower profitability.
- **Outlier Detection:** Boxplots revealed outliers in Sales and Profit distributions.

## What I Learned

- Identified and handled 11 missing Postal Code values while preserving the correct five-digit format for Burlington, Vermont.
- Observed a negative relationship between discounts and profit, highlighting the importance of analysing discounting strategies alongside sales performance.
- Gained practical experience in using Pandas for data cleaning, aggregation and analysis, and Matplotlib and Seaborn for visualisation.

## Future Improvements

- Develop an interactive dashboard using Power BI.
- Analyse monthly and yearly sales trends.
- Explore customer purchasing behaviour.
- Investigate the impact of discount levels on profitability.

## 👨‍💻 Author

**Aditya Gupta**

- GitHub: [@Adiz24](https://github.com/Adiz24)
- Project Repository: [Superstore Sales EDA](https://github.com/Adiz24/Superstore-Sales-EDA)
