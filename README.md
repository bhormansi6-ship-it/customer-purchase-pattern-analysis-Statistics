# 🛍️ Customer Behavior & Purchase Pattern Analysis | Statistical Analysis in Python

A statistical analysis of online retail transactions to understand purchase amounts, quantity patterns, outliers and country-wise sales.

## 📌 Project Overview
This project applies descriptive and inferential statistics to an online retail dataset (**541,909 transactions**, 8 columns) to understand how customers buy, how purchase values are distributed and where the sales come from.

## 🎯 Objectives
- Clean the data (duplicates, missing values, date formats)
- Summarize purchase amounts using descriptive statistics
- Detect outliers using Z-Score and IQR methods
- Measure relationships between Quantity, Unit Price and Total Price
- Apply probability, hypothesis testing and confidence intervals
- Find the top countries by sales

## 🛠️ Tools & Libraries
- **Python**
- **pandas, NumPy**: data cleaning and analysis
- **SciPy**: t-test, confidence interval, Z-Score
- **Matplotlib, Seaborn**: visualization
- **Jupyter Notebook**

## 🧹 Data Cleaning
- Removed **5,268 duplicate rows** (541,909 → 536,641)
- Removed rows with missing product descriptions
- Converted `InvoiceDate` to datetime
- Created `TotalPrice = Quantity × UnitPrice`
- `CustomerID` is missing in about **25%** of rows (kept, since it isn't needed for the transaction-level analysis)

## 📊 Statistical Techniques Used
| Category | Techniques |
|----------|-----------|
| Descriptive | Mean, Median, Mode, Min/Max, Variance, Std Dev, Skewness, Kurtosis |
| Position | Quartiles, Percentiles, IQR |
| Outliers | Z-Score, IQR method, Box Plot |
| Relationships | Correlation, Covariance |
| Inference | Probability, Welch's T-Test, 95% Confidence Interval |
| Other | Frequency distribution, Random sampling |

## 💡 Key Findings
- **Typical purchase is small:** the median line value is about **₹/£9.90**, while the mean is **18.17**. A few very large values pull the average up.
- **Quantity drives total price:** correlation between Quantity and TotalPrice is **0.89**, while Unit Price has almost no relationship with Quantity.
- **Bulk buying is common:** about **24.7%** of transactions have a quantity above 10.
- **95% confidence interval** for the average positive purchase value: **19.54 to 21.01**.
- **Outliers:** Z-Score flagged **530** extreme purchases; the IQR method flagged **42,624** (the IQR method is much stricter on skewed data).
- **Purchases vs returns:** Welch's t-test (p = 0.003) shows a significant difference in quantity between purchase and return transactions.
- **UK dominates sales** (about 8.17M), far ahead of the Netherlands, EIRE, Germany and France.

## 🖼️ Visualizations
- Purchase amount distribution (histogram)
- Correlation heatmap
- Top 10 countries by sales
- Quantity frequency distribution
- Box plot of purchase amounts

## 📂 Dataset
Online Retail dataset (`online_retail.csv`), the UCI Online Retail dataset, also available on Kaggle. Not included in this repo due to file size. Download it and place it in the project folder.

## ▶️ How to Run
1. Clone the repo
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scipy`
3. Download `online_retail.csv` and place it in the same folder
4. Open the notebook in Jupyter and run all cells

## ⚠️ Limitations
- Negative quantities (returns/cancellations) are kept in the data, which creates negative `TotalPrice` values and extreme min/max values (±168,469.60)
- Analysis is at the transaction level; no customer segmentation (e.g. RFM) is done yet

## 🚀 Future Work
- Separate returns from sales
- Customer segmentation using RFM analysis
- Monthly/seasonal sales trends

## 👤 Author
Mansi Bhor
**bhormansi6-ship-it** 
