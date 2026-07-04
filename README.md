# Marketing Campaign Performance Analysis using Python (EDA)

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on a **Marketing Campaign Performance** dataset using Python. The objective is to analyze campaign performance, identify business trends, compare marketing objectives, and generate insights that can help improve future marketing strategies.

---

## 📂 Dataset

The dataset contains marketing campaign information, including:

* Objective
* Total Cost
* Total Revenue
* Total Profit
* ROI (Return on Investment)
* Clicks
* CTR (Click Through Rate)
* Conversion Rate
* Conversions
* Month_Year

---

## 🛠 Technologies Used

* Python
* Pandas
* Matplotlib
* Seaborn

---

## 📚 Libraries

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

---

## 🔍 Exploratory Data Analysis Performed

### 1. Data Inspection

* Display first and last records
* Check dataset information
* Generate descriptive statistics
* Detect missing values
* Detect duplicate records

---

### 2. Univariate Analysis

Performed analysis on individual columns using:

* Count Plot for Campaign Objectives
* Histogram of ROI
* Histogram of Total Revenue
* Histogram of Total Profit
* Box Plot for Conversions
* Box Plot for ROI

---

### 3. Bivariate Analysis

Studied relationships between two variables using:

* Scatter Plot: Total Profit vs Clicks
* Scatter Plot: Total Cost vs Total Revenue
* Bar Plot: Average ROI by Objective
* Bar Plot: Average Conversion Rate by Objective

---

### 4. Correlation Analysis

* Selected all numerical columns
* Generated a correlation heatmap
* Identified positive and negative relationships among numerical features

---

### 5. Business Insights

Calculated average values grouped by campaign objective for:

* Total Cost
* Total Revenue
* Total Profit
* ROI
* CTR
* Conversion Rate

---

### 6. Monthly Performance Analysis

Grouped data by **Month_Year** and visualized:

* Total Cost
* Total Revenue
* Total Profit

to understand monthly business trends.

---

### 7. Top Performing Campaigns

Identified:

* Top 10 campaigns based on ROI
* Top 10 campaigns based on Total Profit

---

### 8. Overall Performance Metrics

Calculated overall averages for:

* ROI
* Total Revenue
* Total Profit
* CTR
* Conversion Rate

---

## 📊 Visualizations Included

* Count Plot
* Histogram
* Box Plot
* Scatter Plot
* Bar Plot
* Correlation Heatmap
* Monthly Trend Line Chart

---

## 📈 Key Business Insights

* Identified the most common campaign objectives.
* Analyzed the distribution of ROI, revenue, and profit.
* Detected outliers in ROI and conversions.
* Compared campaign objectives based on ROI and conversion rate.
* Examined the relationship between marketing cost and revenue.
* Identified top-performing campaigns using ROI and profit.
* Observed monthly trends in marketing performance.
* Evaluated overall campaign effectiveness using average performance metrics.

---

## 🚀 How to Run

1. Clone the repository.

2. Install the required libraries:

```bash
pip install pandas matplotlib seaborn openpyxl
```

3. Place the dataset in the project folder or update the file path.

4. Run the Python script:

```bash
python marketing_eda.py
```

---

## 📁 Project Structure

```
Marketing-Campaign-EDA/
│
├── marketing_eda.py
├── marketing database.xlsx
├── README.md
└── images/
```

---

## 🎯 Conclusion

This project demonstrates how Exploratory Data Analysis (EDA) can be used to understand marketing campaign performance. By analyzing campaign objectives, ROI, revenue, profit, conversion rates, and monthly trends, businesses can identify successful strategies, optimize marketing budgets, and improve future campaign performance.
