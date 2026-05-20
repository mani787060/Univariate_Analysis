# Exploratory Data Analysis: Univariate Statistical Profiling
[![Data Science](https://img.shields.io/badge/Domain-Exploratory%20Data%20Analysis-blue)](https://pandas.pydata.org/)
[![Statistics](https://img.shields.io/badge/Math-Descriptive%20Statistics-orange)](https://en.wikipedia.org/wiki/Univariate_analysis)
[![Visualization](https://img.shields.io/badge/Suite-Seaborn%20/%20Matplotlib-green)](https://seaborn.pydata.org/)

## 🏗️ Project Overview
Before exploring how variables interact or training predictive estimators, a data engineer must understand the isolated behavior of every individual feature. Univariate analysis is the practice of auditing, profiling, and visualizing single variables to uncover their underlying data structures.

This repository contains a dedicated **Univariate Analysis Workflow** applied to the **Titanic Dataset**. By decoupling numerical and categorical attributes, this project establishes a clear statistical baseline—quantifying skewness, tracking dispersion, identifying class imbalances, and screening for anomalies that dictate downstream preprocessing and feature engineering strategies.

---

## 🛠️ Core Analytical Pillars

### 1. Numerical Distribution Profiling
Numerical features (e.g., `Age`, `Fare`) are systematically broken down to assess their mathematical characteristics:
*   **Central Tendency & Dispersion:** Calculating mean, median, mode, variance, and standard deviation to locate the data's center and spread.
*   **Shape & Skewness:** Utilizing **Histograms** paired with **Kernel Density Estimate (KDE)** plots to determine if a feature follows a normal distribution or exhibits significant skewness (e.g., the heavy right-skew of ticket fares).

### 2. Anomaly & Outlier Isolation
*   **The IQR Framework:** Utilizing the Interquartile Range ($IQR = Q3 - Q1$) to establish mathematical boundaries for outliers:
    $$\text{Lower Bound} = Q1 - 1.5 \times IQR$$
    $$\text{Upper Bound} = Q3 + 1.5 \times IQR$$
*   **Boxplot Auditing:** Rendering box-and-whisker plots to visually isolate data points sitting outside the statistical fences, flagging variables that might require log transformations or robust scaling.

### 3. Categorical Cardnalities & Imbalance Analysis
Categorical features (e.g., `Survived`, `Pclass`, `Sex`, `Embarked`) are analyzed to understand structural proportions:
*   **Frequency Mapping:** Using frequency tables and count plots to quantify the density of each unique category.
*   **Class Imbalance Identification:** Evaluating target variables (`Survived`) to check for disproportionate distributions that could skew down-stream classification algorithms.

---

## 💻 Tech Stack
*   **Language:** Python 3.9+
*   **Data Structures:** Pandas, NumPy
*   **Visualization Engine:** Seaborn, Matplotlib
*   **Environment:** Jupyter Notebook

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/statistical-univariate-analysis-eda.git](https://github.com/your-username/statistical-univariate-analysis-eda.git)

2. **Install Dependencies:**
   ```bash
   pip install pandas numpy seaborn matplotlib

3. **Run the Analysis:**

   Open `univariate_analysis.ipynb` to step through the single-variable feature profiles and statistical distributions.
   
