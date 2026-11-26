# 🏥 Healthcare Data Analysis Using Python and Power BI

*A data analytics project exploring patient demographics, medical conditions, hospital operations, and healthcare financial performance.*

## 📖 Table of Contents

- [Project Overview](#-project-overview)
- [Data Source](#-data-source)
- [Tools & Technologies](#-tools--technologies)
- [Data Cleaning & Preparation](#-data-cleaning--preparation)
- [Exploratory Data Analysis (EDA)](#-exploratory-data-analysis-eda)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Key Insights](#-key-insights)
- [Recommendations](#-recommendations)
- [How to Use](#-how-to-use)

## 📊 Project Overview

The Healthcare Data Analysis project focuses on analysing healthcare data to understand patient demographics, medical conditions, hospital performance, admission patterns, and billing information.

The project uses **Python** for data cleaning, preprocessing, exploratory data analysis, and visualisation. **Power BI** is used to develop an interactive dashboard that presents key performance indicators and meaningful insights.

### Project Objectives

- Analyse patient distribution based on age group and gender.
- Identify common medical conditions.
- Examine hospital admission patterns and length of stay.
- Compare hospital-wise revenue and patient volume.
- Analyse billing performance across insurance providers.
- Understand quarterly revenue trends.
- Provide data-driven recommendations for healthcare management.

## 🗂️ Data Source

- **Source:** GitHub
- **Dataset:** Healthcare Dataset (CSV format)
- **Repository:** [Healthcare Data Analysis Dataset](https://github.com/singaranis/Healthcare-DataAnalysis)
- **Dataset Link:** [Download CSV](https://raw.githubusercontent.com/singaranis/Healthcare-DataAnalysis/refs/heads/main/healthcare_dataset.csv)
- **Domain:** Healthcare Analytics

The dataset contains approximately 55K records and includes patient demographics, medical conditions, hospital details, admission and discharge dates, insurance providers, medications, test results, and billing information.

### Key Features

- Patient Information: Name, Age, Gender, Blood Type
- Medical Information: Medical Condition, Medication, Test Results
- Hospital Information: Hospital, Doctor, Room Number
- Admission Information: Admission Type, Date of Admission, Discharge Date
- Financial Information: Billing Amount, Insurance Provider, Billing Status

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose                           |
| ----------------- | --------------------------------- |
| Python            | Data analysis and preprocessing   |
| Google Colab      | Python coding environment         |
| Pandas            | Data manipulation and cleaning    |
| Matplotlib        | Data visualisation                |
| Seaborn           | Statistical visualisation         |
| Power BI          | Interactive dashboard development |
| DAX               | Calculated measures and KPIs      |
| GitHub            | Dataset and project repository    |

## 🧹 Data Cleaning & Preparation

Data preprocessing was performed using Python and Pandas in Google Colab.

### Tasks Performed

1. Loaded the healthcare CSV dataset using Pandas.
2. Inspected dataset dimensions, column names, and data types.
3. Checked for missing values and duplicate records.
4. Reviewed numerical columns and potential outliers.
5. Converted admission and discharge columns into date formats.
6. Created a new feature called `Length_Of_Stay`.
7. Extracted admission year, month, day, quarter, and weekday.
8. Created `Age_Group` to categorise patients by age.
9. Created `Billing_Category` to group billing amounts.
10. Prepared and exported the cleaned dataset for Power BI analysis.

## 🔍 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed using Pandas, Matplotlib, and Seaborn.

### 1. Univariate Analysis

Analysed individual variables to understand their distributions.

- Patient distribution by gender.
- Patient distribution by age group.
- Distribution of medical conditions.
- Distribution of billing amounts.
- Distribution of length of hospital stay.

### 2. Bivariate Analysis

Explored relationships between two variables.

- Age group and patient distribution.
- Medical condition and patient count.
- Admission type and average length of stay.
- Billing amount and medical condition.
- Hospital revenue comparisons.

### 3. Multivariate Analysis

Explored relationships among multiple variables.

- Patient and billing patterns across different categories.
- Correlation analysis among numerical variables.
- Pairplot for numerical feature relationships.
- Comparative analysis of healthcare metrics using advanced visualisations.

### Sample Visualizations

The project includes:

- Count Plot
- Histogram
- Box Plot
- Bar Plot
- Scatter Plot
- Correlation Heatmap
- Pairplot

## 📈 Power BI Dashboard

An interactive Power BI report was developed with three dashboard pages.

### Page 1 – Healthcare Overview

**Key Performance Indicators:**

- Total Patients
- Total Revenue
- Average Billing
- Average Stay

**Visualizations:**

- Gender Distribution – Donut Chart
- Patient Distribution by Age Group – Bar Chart
- Patient Count by Medical Condition – Bar Chart
- Average Length of Stay by Admission Type – Bar Chart

**Slicers:** Gender, Admission Type, Medical Condition.

### Page 2 – Hospital & Operations Analysis

**Visualizations:**

- Hospital-wise Revenue and Patient Volume – Line and Clustered Column Chart
- Revenue Analysis – Decomposition Tree

The Decomposition Tree explores revenue by medical condition, admission type, insurance provider, hospital, and billing category.

### Page 3 – Financial Analysis

**Visualizations:**

- Revenue by Insurance Provider and Billing Category – Treemap
- Billing Status Analysis – Bar Chart
- Revenue by Medical Condition – Bar Chart
- Quarterly Revenue Trend – Line Chart

**Slicer:** Insurance Provider.

## 💡 Key Insights

1. **Patient Distribution:** Male and female patient records have an almost equal distribution.
2. **Average Billing:** The overall dashboard displays an average billing amount of approximately 26K.
3. **Length of Stay:** The average patient stay is approximately 15.43 days.
4. **Admission Analysis:** Elective admissions show a slightly higher average length of stay than Emergency and Urgent admissions in the dashboard.
5. **Revenue Trend:** Quarterly revenue increases from Q1 to Q3, followed by a slight decline in Q4.
6. **Hospital Performance:** The hospital-wise comparison helps evaluate revenue and patient volume across hospitals.
7. **Financial Analysis:** Insurance providers, billing categories, and medical conditions can be explored to understand revenue distribution.

*Note: Dashboard values are subject to the applied filters. The age-group comparison, for example, should be interpreted with its selected Medical Condition filter in mind.*

## 🚀 Recommendations

Based on the analysis, the following recommendations can support healthcare management:

- **Resource Planning:** Use patient admission trends to plan hospital beds, staff, and other resources.
- **Operational Efficiency:** Monitor length of stay to identify opportunities to improve patient flow.
- **Financial Monitoring:** Regularly evaluate revenue across hospitals and medical conditions.
- **Billing Management:** Review billing records classified for further verification.
- **Insurance Analysis:** Compare billing performance across insurance providers.
- **Future Forecasting:** Use historical admission and revenue data to develop predictive models for future planning.

## ⚙️ How to Use

Follow these steps to explore the project.

### 1. Clone the Repository

```bash
git clone https://github.com/singaranis/Healthcare-DataAnalysis.git
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### 3. Open Google Colab

- Open [Google Colab](https://colab.research.google.com/).
- Upload or open the project notebook.
- Import the required Python libraries.
- Load the healthcare CSV dataset.
- Run the preprocessing and EDA sections step by step.

### 4. Open the Power BI Report

- Open the `.pbix` report using Power BI Desktop.
- If required, update the data source to the cleaned CSV file.
- Refresh the dataset.
- Explore the three dashboard pages using the available slicers and visualisations.

---

## 👩‍💻 Author

**Healthcare Data Analysis Project**

*Skills Demonstrated:* Python | Pandas | Matplotlib | Seaborn | Exploratory Data Analysis | Power BI | DAX | Data Visualization

