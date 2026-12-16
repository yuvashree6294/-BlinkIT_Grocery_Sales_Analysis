# 🛒 BlinkIT Grocery Sales Analysis

### Data Cleaning | Exploratory Data Analysis | Business Insights

## 📌 About the Project

The **BlinkIT Grocery Sales Analysis** project focuses on analysing grocery sales data to identify sales patterns, product performance, outlet performance and customer preferences.

The project uses Python and its data analysis libraries to clean, process and explore a dataset containing 8,523 records and 12 columns.

Through Exploratory Data Analysis (EDA) and data visualisation, the project identifies important business insights that can support better inventory planning, outlet management and data-driven decision-making.

## 🎯 Project Objectives

- Analyse overall grocery sales performance.
- Identify the highest and lowest performing product categories.
- Evaluate sales across different outlet types and locations.
- Analyse sales distribution based on item fat content.
- Examine customer ratings across product categories.
- Identify and handle missing values and inconsistent data.
- Explore relationships between numerical variables and sales.
- Present findings through meaningful visualisations.

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Programming and data analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Jupyter Notebook | Code execution and analysis |

## 📂 Dataset Overview

The project uses the BlinkIT Grocery Sales dataset in Excel format.

| Dataset Information | Details |
|---|---:|
| Total Records | 8,523 |
| Total Columns | 12 |
| Unique Products | 1,559 |
| Product Categories | 16 |
| Outlet Types | 4 |
| Outlet Location Tiers | 3 |

The dataset contains information about:

- Item Identifier
- Item Fat Content
- Item Type
- Item Weight
- Item Visibility
- Outlet Identifier
- Outlet Establishment Year
- Outlet Size
- Outlet Location Type
- Outlet Type
- Sales
- Rating

## 🧹 Data Cleaning & Preprocessing

The following data preprocessing techniques were performed:

- Identified and handled 1,463 missing values in the Item Weight column using median imputation.
- Verified duplicate records.
- Standardised inconsistent Item Fat Content labels.
- Examined potential outliers using the Interquartile Range (IQR) method.
- Performed final data quality verification.

**Final Dataset Status:**
- Total Records: 8,523
- Missing Values: 0
- Duplicate Records: 0

## 📊 Exploratory Data Analysis

The project explores sales performance across multiple business dimensions:

1. Sales by Product Category
2. Sales by Outlet Type
3. Sales by Outlet Location
4. Sales by Item Fat Content
5. Sales by Outlet Size
6. Average Sales by Product Category
7. Customer Ratings by Product Category
8. Sales by Outlet Establishment Year
9. Correlation Analysis
10. Outlet and Product Category Comparisons

## 📈 Data Visualisations

The following visualisations were generated using Matplotlib and Seaborn:

- Total Sales by Product Category
- Total Sales by Outlet Type
- Total Sales by Outlet Location
- Sales Distribution by Fat Content
- Average Customer Rating by Category
- Sales by Outlet Establishment Year
- Sales by Outlet Size
- Average Sales by Product Category
- Records by Product Category
- Records by Outlet Type
- Correlation Heatmap
- Sales Comparison Heatmaps

## 🔍 Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Sales | 1,201,681.49 |
| Average Sales | 140.99 |
| Average Customer Rating | 3.97 / 5 |
| Unique Products | 1,559 |
| Product Categories | 16 |
| Outlet Types | 4 |

*Sales values are reported in the units provided by the dataset.*

## 💡 Key Insights

- **Top Product Category:** Fruits and Vegetables recorded the highest total sales of 178,124.08.
- **Second Highest Category:** Snack Foods recorded total sales of 175,433.92.
- **Top Outlet Type:** Supermarket Type1 generated the highest total sales of 787,549.89.
- **Top Outlet Location:** Tier 3 outlets recorded the highest total sales of 472,133.03.
- **Fat Content Analysis:** Low Fat products contributed approximately 64.6% of total sales.
- **Outlet Size:** Medium-sized outlets recorded the highest total sales.
- **Customer Ratings:** Meat recorded the highest average rating of 4.02.
- **Correlation Analysis:** The selected numerical variables showed very weak linear relationships with sales.

## 📁 Project Structure

```text
BlinkIT-Grocery-Sales-Analysis/
│
├── BlinkIT_Analysis.py
│
├── Dataset/
│   └── BlinkIT_Grocery_Data.xlsx
│
├── output/
│   ├── BlinkIT_Cleaned_Data.csv
│   ├── Sales_by_Product_Category.png
│   ├── Sales_by_Outlet_Type.png
│   ├── Sales_by_Outlet_Location.png
│   ├── Sales_by_Fat_Content.png
│   ├── Average_Rating_by_Category.png
│   ├── Sales_by_Establishment_Year.png
│   ├── Sales_by_Outlet_Size.png
│   ├── Average_Sales_by_Category.png
│   ├── Records_by_Product_Category.png
│   └── Records_by_Outlet_Type.png
│
├── Report/
│   └── BlinkIT_Grocery_Sales_Analysis_Report.docx
│
├── requirements.txt
│
└── README.md
```

## ⚙️ How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/YOUR-USERNAME/BlinkIT-Grocery-Sales-Analysis.git
```

**Step 2:** Navigate to the project directory.

```bash
cd BlinkIT-Grocery-Sales-Analysis
```

**Step 3:** Install the required libraries.

```bash
pip install -r requirements.txt
```

**Step 4:** Open the Python file or Jupyter Notebook and execute the analysis.

Make sure the dataset is placed in the correct folder and the dataset path in the code matches its location.

## 📌 Conclusion

The BlinkIT Grocery Sales Analysis project demonstrates how Python-based data analytics can transform raw retail data into meaningful business insights.

Through data cleaning, exploratory analysis and visualisation, the project identifies important sales patterns, evaluates product and outlet performance, and examines customer ratings.

The findings provide a foundation for understanding retail sales performance and supporting data-driven business decisions.

---

### 👩‍💻 Project Domain

**Data Analytics**

**Technologies:** Python | Pandas | NumPy | Matplotlib | Seaborn | Jupyter Notebook
