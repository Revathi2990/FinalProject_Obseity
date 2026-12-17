# FinalProject_Obseity
# Obesity Data Analysis

## Project Overview

The **Obesity Data Analysis** project explores a dataset of individuals to understand patterns associated with obesity levels and lifestyle choices. Using Python for data cleaning, exploratory data analysis (EDA), and visualization, the project examines factors such as age, gender, height, weight, eating habits, water consumption, physical activity, and technology usage. A Power BI dashboard is used to present the findings in an accessible visual format.

## Objectives

- Identify meaningful patterns, trends, and insights in the obesity dataset.
- Clean and preprocess the data by checking missing values, removing duplicate records, and preparing columns for analysis.
- Explore factors associated with obesity levels, including eating habits and physical activity.
- Create visualizations to examine individual variables and relationships between variables.
- Present findings and recommendations that support health awareness and informed decision-making.

## Domain

**Healthcare – Health and Lifestyle Analysis**

## Dataset

- **Dataset name:** `ObesityDataSet_raw_and_data_sinthetic`
- **Records:** 2,111
- **Features:** 17
- **Target/category field:** `NObeyesdad` (obesity level)
- **Dataset source:** [CSV dataset on GitHub](https://raw.githubusercontent.com/Revathi2990/Main-project/refs/heads/main/ObesityDataSet_raw_and_data_sinthetic.csv)

### Main Features

| Feature | Description |
|---|---|
| `Gender` | Gender of the individual |
| `Age` | Age of the individual |
| `Height` | Height in metres |
| `Weight` | Weight in kilograms |
| `family_history_with_overweight` | Whether there is a family history of overweight |
| `FAVC` | Frequent consumption of high-calorie food |
| `FCVC` | Frequency of vegetable consumption |
| `NCP` | Number of main meals |
| `CAEC` | Consumption of food between meals |
| `SMOKE` | Whether the individual smokes |
| `CH2O` | Daily water consumption |
| `SCC` | Whether the individual monitors calorie consumption |
| `FAF` | Frequency of physical activity |
| `TUE` | Time spent using technological devices |
| `CALC` | Alcohol consumption frequency |
| `MTRANS` | Main mode of transportation |
| `NObeyesdad` | Obesity-level classification |

## Tools and Technologies

- **Python**
- **Pandas** – data loading, inspection, and preprocessing
- **Matplotlib** – plotting and charts
- **Seaborn** – statistical data visualizations
- **Google Colab / Jupyter Notebook** – notebook environment
- **Power BI** – dashboard presentation

## Project Workflow

### Stage 1 – Problem Definition and Dataset Selection

- Define the project objective and expected outcome.
- Load the CSV dataset into a Pandas DataFrame.
- Inspect the dataset using methods such as `head()`, `tail()`, `info()`, `describe()`, `shape`, `dtypes`, `nunique()`, and null/duplicate checks.

### Stage 2 – Data Cleaning and Pre-processing

- Create a working copy of the original DataFrame.
- Remove extra spaces from column names.
- Check and remove duplicate records.
- Rename selected columns to more descriptive names.
- Inspect numeric columns for potential outliers using the IQR method.
- Examine skewness in numeric variables.
- Convert categorical columns to the `category` data type.
- Create derived features such as BMI and age groups.

### Stage 3 – Exploratory Data Analysis and Visualizations

The notebook explores the data using:

- **Univariate analysis:** obesity-category countplot, age histogram, and weight boxplot.
- **Bivariate analysis:** weight-versus-height scatterplot and numerical correlation heatmap.
- **Multivariate analysis:** pairplot to examine relationships among age, height, weight, and obesity categories.
- **Category comparison:** obesity-category proportions and summary statistics.

Interpretations are included alongside the visualizations to explain the patterns observed.

### Stage 4 – Documentation, Insights, and Presentation

- Export the cleaned dataset as `obesity.csv` for dashboard development.
- Use the cleaned data in Power BI to create a dashboard.
- Summarize the main findings and communicate them through visualizations and a written conclusion.

## Key Observations

The notebook's analysis highlights the following patterns:

- The dataset contains seven obesity-level categories, with category frequencies that are relatively balanced.
- Obesity Type I is the largest category in the notebook's reported distribution; Insufficient Weight is the smallest.
- The age distribution is concentrated among younger individuals, with a right-skewed pattern.
- Weight and height can be examined together, and the notebook's pairplot compares age, height, and weight across obesity categories.
- Eating habits, vegetable consumption, and physical activity provide additional lifestyle variables for exploring differences across obesity categories.

These are descriptive observations from this dataset. They do not establish that any single lifestyle factor causes an individual's obesity level.

## How to Run the Project

1. Download or clone this repository.
2. Open `Obseity_FINAL_PROJECT_TEMPLATE.ipynb` in Google Colab or Jupyter Notebook.
3. Ensure the required Python libraries are available:
   ```bash
   pip install pandas matplotlib seaborn
   ```
4. Run the notebook cells in order. The notebook reads the dataset from the GitHub CSV URL listed above.
5. Run the export cell to create `obesity.csv`.
6. Import the cleaned CSV into Power BI to build or refresh the dashboard.

> **Note:** The notebook includes Google Colab-specific file upload and download/display cells. Those cells may need adjustment if you run the notebook in a local Jupyter environment.

## Repository Contents

| File | Description |
|---|---|	
| `Obseity_FINAL_PROJECT_TEMPLATE.ipynb` | Python notebook containing data loading, preprocessing, EDA, and visualizations |
| `obesity.csv` | Cleaned dataset exported by the notebook (generated when the export cell is run) |
| `PowerBI_Dashboard.pdf` | Dashboard PDF referenced by the notebook (add this file to the repository if you want the embedded dashboard link to work) |
| `README.md` | Project overview and instructions |

## Future Enhancements

- Explore machine-learning models for obesity-level classification, with appropriate validation.
- Add more advanced visualizations and interactive dashboard features.
- Integrate updated or additional datasets to study patterns over time.
- Extend the analysis with further statistical testing and model evaluation.

## Conclusion

This project demonstrates how Python-based data cleaning, exploratory analysis, and visualization can turn a raw obesity dataset into understandable information. The analysis examines demographic and lifestyle variables in relation to obesity-level categories, while the Power BI dashboard provides a visual summary of the findings. The results can support health awareness and further investigation, while recognizing that observational patterns alone do not prove causation.

---

**Project:** Obesity Data Analysis  
**Notebook:** `Obseity_FINAL_PROJECT_TEMPLATE.ipynb`

