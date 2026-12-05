
# 📊 Superstore Sales Analysis Using Python

A beginner-friendly **Exploratory Data Analysis (EDA)** project using Python. This project focuses on analysing the Sample Superstore dataset to understand sales, profit, discounts, customer segments and product performance through data cleaning, statistical analysis and visualizations.

## ✨ Features

- 📂 Load and explore the Sample Superstore dataset.
- 🔍 Understand dataset structure, dimensions and data types.
- 🧹 Identify and handle missing values.
- 🔄 Check duplicate records.
- 🔢 Convert columns into appropriate data types.
- 📊 Analyse sales across different product categories.
- 🏆 Identify top-performing sub-categories.
- 👥 Analyse sales across customer segments.
- 🌍 Compare sales across different regions and states.
- 📈 Explore the relationship between Sales and Profit.
- 💰 Analyse the relationship between Discounts and Profit.
- 📉 Study data distributions using histograms.
- 🔥 Perform correlation analysis using a heatmap.
- 📦 Identify outliers using boxplots.

## 🛠️ Technologies Used

- **Programming Language:** Python 3
- **Platform:** Google Colab
- **Libraries:**
  - `pandas` – Data manipulation and analysis.
  - `numpy` – Numerical operations.
  - `matplotlib` – Data visualization.
  - `seaborn` – Statistical data visualization.
  - `openpyxl` – Reading Excel files.

### Python Concepts Used

- Variables and Data Types
- Data Loading and Inspection
- Data Cleaning and Preprocessing
- Missing Value Handling
- Duplicate Value Checking
- Data Type Conversion
- GroupBy and Aggregation
- Statistical Analysis
- Data Visualization
- Correlation Analysis
- Outlier Detection

## 📂 Project Structure

```text
Superstore-Sales-EDA/
│
├── Dataset/
│   ├── Sample_Superstore_Raw.xlsx
│   └── Superstore_Cleaned.xlsx
│
├── Notebook/
│   └── Superstore_Sales_EDA.ipynb
│
├── Documentation/
│   ├── Problem_Statement.md
│   ├── Business_Questions.md
│   └── Data_Dictionary.md
│
├── README.md
└── Requirements.txt
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Adiz24/Superstore-Sales-EDA.git
```

### 2. Navigate to the Project Folder

```bash
cd Superstore-Sales-EDA
```

### 3. Open the Notebook

Open the `.ipynb` file using Google Colab or Jupyter Notebook.

### 4. Upload the Dataset

Upload `Superstore_Cleaned.xlsx` and update the file path in the notebook if required.

### 5. Run the Notebook

Execute the notebook cells step by step to perform data analysis and generate visualizations.

**Requirements:** Python 3.x. Required libraries are listed in `Requirements.txt`.

## 📊 Exploratory Data Analysis

The following analyses and visualizations were performed:

### Sales Analysis

- Total Sales by Category
- Total Sales by Sub-Category
- Total Sales by Customer Segment
- Total Sales by Region
- Total Sales by State

### Relationship Analysis

- Sales vs Profit
- Discount vs Profit

### Distribution Analysis

- Sales Distribution
- Profit Distribution
- Quantity Distribution
- Discount Distribution

### Statistical Analysis

- Correlation Heatmap
- Boxplot of Sales
- Boxplot of Profit
- Boxplot of Discount

## 🧹 Data Cleaning Summary

The original dataset was checked and cleaned before performing EDA.

| Details | Before Cleaning | After Cleaning |
|---|---:|---:|
| Rows | 9,994 | 9,994 |
| Columns | 21 | 21 |
| Missing Values | 11 | 0 |
| Duplicate Rows | 0 | 0 |

### Cleaning Steps

1. Checked the dataset structure and dimensions.
2. Identified 11 missing values in the Postal Code column.
3. Filled the missing Postal Code values with 5401 for Burlington, Vermont.
4. Converted Postal Code into integer data type.
5. Checked duplicate records.
6. Verified date and numerical data types.

## 💡 Key Insights

- Technology generated the highest total sales among the three product categories.
- Phones and Chairs were among the highest-selling sub-categories.
- The Consumer segment contributed the highest total sales.
- The West region recorded the highest total sales.
- Sales and Profit showed a positive correlation.
- Discount and Profit showed a negative correlation.
- Several outliers were identified in Sales and Profit.
- Higher discount levels were generally associated with lower profits.

## 🧠 What I Learned

Through this project, I gained practical experience in:

- Loading and exploring real-world datasets.
- Cleaning and preprocessing data using Pandas.
- Handling missing values and checking duplicates.
- Performing data analysis using GroupBy and aggregation.
- Creating different types of visualizations.
- Understanding correlation between numerical variables.
- Identifying outliers using boxplots.
- Extracting useful insights from business data.
- Working with Google Colab and Jupyter Notebook.

## 🔮 Future Improvements

- 📊 Create an interactive dashboard using Power BI.
- 📈 Perform deeper sales and profit analysis.
- 📅 Analyse monthly and yearly sales trends.
- 👥 Explore customer purchasing behaviour.
- 🔍 Perform more detailed statistical analysis.
- 📉 Investigate the impact of discounts on profitability.

## 👨‍💻 Author

**Aditya Gupta**

- GitHub: [@Adiz24](https://github.com/Adiz24)
- Project Repository: [Superstore Sales EDA](https://github.com/Adiz24/Superstore-Sales-EDA)
