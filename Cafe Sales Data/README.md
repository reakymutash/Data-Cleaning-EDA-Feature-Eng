
# Cafe Sales Data: End-to-End Processing Workflow

## Project Overview

This repository contains a structured, three-phase data science workflow applied to a retail cafe dataset. The project demonstrates the ability to take raw, messy data ("Dirty Cafe Sales") and transform it into a mathematically sound, machine-learning-ready dataset through rigorous cleaning, exploratory data analysis (EDA), and feature engineering.

## Tech Stack & Tools

* **Environment:** Visual Studio Code (VS Code), Git / GitHub
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn

## Project Structure

The workflow is divided into three modular Jupyter Notebooks to maintain a clean and professional pipeline:

### 1. Data Cleaning (`Data Cleaning.ipynb`)

* **Data Type Coercion:** Converted misclassified string columns (Quantity, Price) into numerical formats.
* **Missing Value Imputation:** Utilized deterministic mathematical imputation (e.g., calculating missing `Total Spent` using `Quantity * Price Per Unit`).
* **Categorical Handling:** Applied mode imputation for standard items and safe placeholder strings for heavily missing location data.
* **Checkpointing:** Exported a pristine `cleaned_cafe_sales.csv` for downstream analysis.

### 2. Exploratory Data Analysis (`EDA.ipynb`)

* **Univariate Analysis:** Visualized the distribution of transactions, revealing a highly right-skewed spending pattern typical of retail environments.
* **Bivariate Analysis:** Deployed boxplots to identify spending outliers (e.g., anomalies in specific item categories).
* **Correlation Mapping:** Generated a Seaborn heatmap to prove mathematical independence between baseline numerical features and strong positive correlation with calculated totals.

### 3. Feature Engineering (`Feature_Engineering.ipynb`)

* **Datetime Extraction:** Deconstructed raw timestamps into actionable machine learning signals (`Month`, `Day_of_Week`).
* **Categorical Encoding:** Applied One-Hot Encoding (`pd.get_dummies`) to translate categorical text into binary features, avoiding the dummy variable trap.
* **Conditional Binning:** Utilized NumPy (`np.where`) to engineer a new target variable (`Customer_Tier`), classifying transactions into "High Value" and "Standard" categories for potential predictive modeling.

## Key Business Insights

* The cafe operates on a low-ticket, high-volume model (items and quantities rarely exceed 5 units per transaction).
* Spending behavior is independent of item price, indicating customers purchase quantities based on personal preference rather than price constraints.
* The dataset is now fully numerical and optimized for classification or regression algorithms without the immediate need for standard scaling, due to the naturally constrained numerical ranges.

## Author

**Reagan Mutara Irungu**
*BSc Information Technology Undergraduate | Data Science & Analytics*
