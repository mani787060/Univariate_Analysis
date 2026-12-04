# Univariate Analysis – Exploratory Data Analysis on Titanic Dataset

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Domain](https://img.shields.io/badge/Domain-Data%20Science-blue)
![Analysis](https://img.shields.io/badge/Analysis-Univariate%20EDA-orange)
![Libraries](https://img.shields.io/badge/Libraries-Pandas%20%7C%20Seaborn%20%7C%20Matplotlib-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

Exploratory Data Analysis (EDA) is an important step in understanding a dataset before applying Machine Learning algorithms.

This project focuses on **Univariate Analysis**, a statistical technique used to examine one variable at a time. It helps identify the distribution, frequency, central tendency, spread, and potential outliers of individual features.

Using the **Titanic Dataset**, this project explores both numerical and categorical variables through statistical summaries and data visualizations.

The objective is to understand the characteristics of individual features and develop a foundation for further data analysis and preprocessing.

## 🎯 Project Objectives

- Understand the structure and characteristics of the Titanic dataset.
- Perform univariate analysis on numerical and categorical features.
- Analyze categorical variables using frequency counts and visualizations.
- Study numerical distributions using histograms and distribution plots.
- Understand central tendency and data dispersion.
- Examine skewness and identify potential outliers.
- Build practical experience with Pandas, Seaborn, and Matplotlib.

## 🚢 About the Dataset

This project uses the Titanic passenger dataset, which contains information about passengers aboard the RMS Titanic.

The dataset includes demographic information, passenger class, ticket details, family information, and survival status.

### Important Features

| Feature | Description |
|---|---|
| `PassengerId` | Unique passenger identifier |
| `Survived` | Survival status (0 = No, 1 = Yes) |
| `Pclass` | Passenger class (1st, 2nd, or 3rd) |
| `Name` | Passenger name |
| `Sex` | Passenger sex |
| `Age` | Passenger age |
| `SibSp` | Number of siblings or spouses aboard |
| `Parch` | Number of parents or children aboard |
| `Ticket` | Ticket number |
| `Fare` | Passenger ticket fare |
| `Cabin` | Cabin identification |
| `Embarked` | Port of embarkation |

**Dataset file:** `Titanic-Dataset.csv`

## 🔍 What Is Univariate Analysis?

Univariate analysis examines a single variable independently to understand its properties and distribution.

For example:
- Analyzing `Age` helps understand the age distribution of passengers.
- Analyzing `Fare` helps identify typical ticket prices and unusually high fares.
- Analyzing `Survived` helps understand the number of survivors and non-survivors.
- Analyzing `Pclass` helps identify the distribution of passengers across ticket classes.

Unlike bivariate or multivariate analysis, this approach does not investigate relationships between multiple variables.

## 🛠️ Analytical Workflow

### 1. Data Loading and Initial Inspection

The dataset is loaded using Pandas.

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

df = pd.read_csv("Titanic-Dataset.csv")

df.head()
df.sample(5)
```

This helps inspect the dataset and understand the available features.

### 2. Categorical Feature Analysis

Categorical variables represent groups or labels rather than continuous numerical measurements.

The notebook explores categorical features such as:

- `Survived`
- `Pclass`
- `Sex`
- `Embarked`

**Visualization techniques:**

- Count plots
- Frequency distributions
- Pie charts

These visualizations help understand how observations are distributed across different categories.

### 3. Numerical Feature Analysis

Numerical variables contain measurable quantities.

The notebook examines features such as:

- `Age`
- `Fare`

**Visualization techniques:**

- Histograms
- Distribution plots
- Kernel Density Estimation (KDE)
- Boxplots

These visualizations help understand the shape, spread, concentration, and potential outliers in numerical data.

### 4. Descriptive Statistical Analysis

Descriptive statistics summarize the main characteristics of numerical variables.

| Statistical Measure | Purpose |
|---|---|
| Mean | Average value |
| Median | Middle value |
| Mode | Most frequent value |
| Variance | Measure of dispersion |
| Standard Deviation | Spread around the mean |
| Minimum | Smallest observed value |
| Maximum | Largest observed value |
| Skewness | Measures distribution asymmetry |

Example:

```python
df["Age"].mean()
df["Age"].median()
df["Age"].mode()
df["Age"].min()
df["Age"].max()
df["Age"].skew()
```

### 5. Understanding Skewness

Skewness describes the asymmetry of a numerical distribution.

- **Positive skewness:** The distribution has a longer right tail.
- **Negative skewness:** The distribution has a longer left tail.
- **Approximately zero skewness:** The distribution is relatively symmetric.

Understanding skewness can help determine whether transformations may be useful during later preprocessing.

### 6. Outlier Detection Using IQR

The Interquartile Range (IQR) is a statistical measure used to identify potential outliers.

\[
IQR = Q3-Q1
\]

The commonly used lower and upper boundaries are:

\[
Lower = Q1-1.5 \times IQR
\]

\[
Upper = Q3+1.5 \times IQR
\]

Values outside these boundaries are flagged as potential outliers.

Boxplots provide a visual way to inspect these observations.

**Note:** An IQR-based outlier is not automatically an incorrect observation. It should be investigated before deciding whether to remove or transform it.

## 📊 Key Observations

The notebook's executed outputs demonstrate several useful characteristics of the Titanic dataset:

- **Survival distribution:** 549 passengers did not survive, while 342 survived.
- **Age distribution:** The observed age values range from approximately 0.42 to 80 years.
- **Age distribution shape:** The histogram helps examine the concentration and spread of passenger ages.
- **Fare distribution:** The boxplot helps identify unusually high ticket fares and potential outliers.
- **Categorical distributions:** Count plots help compare the frequencies of passenger classes, survival categories, and other categorical features.

These observations describe individual variables; they do not establish relationships between features or causal explanations for survival.

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.9+ | Programming language |
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Seaborn | Statistical visualization |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive analysis environment |

## 📁 Repository Structure

```text
Univariate_Analysis/
│
├── Univariate_Analysis.ipynb
├── Titanic-Dataset.csv
└── README.md
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/mani787060/Univariate_Analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd Univariate_Analysis
```

### 3. Install Dependencies

```bash
pip install pandas numpy seaborn matplotlib jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Univariate_Analysis.ipynb` and execute the cells to explore the complete analysis.

**Important:** Keep `Titanic-Dataset.csv` in the same directory as the notebook, because the notebook loads the dataset using its filename directly.

## 📚 Key Learning Outcomes

Through this project, you can learn:

- How to load and inspect real-world datasets.
- How to distinguish numerical and categorical variables.
- How to perform univariate exploratory data analysis.
- How to interpret frequency distributions.
- How to visualize numerical distributions.
- How to calculate descriptive statistics.
- How to understand skewness and dispersion.
- How to identify potential outliers using boxplots and IQR.
- How to use Pandas, Seaborn, and Matplotlib for practical data analysis.

## 🔮 Future Improvements

Potential extensions to this project include:

- Add missing-value analysis for every feature.
- Compare mean and median to understand the effect of extreme values.
- Explore bivariate analysis between passenger features and survival.
- Investigate relationships between passenger class, age, fare, and survival.
- Compare distributions across different passenger groups.
- Build a complete EDA workflow with automated profiling.

## 👨‍💻 Author

**Mani Ratan**

- GitHub: https://github.com/mani787060
- LinkedIn: https://www.linkedin.com/in/mani-ratan-159963289
- Kaggle: https://www.kaggle.com/mani787060

---

If you find this project useful, consider giving the repository a ⭐ on GitHub!
