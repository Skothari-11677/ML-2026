# Machine Learning 2026

This repository contains the laboratory work for the Undergraduate Machine
Learning course (Semester V). The primary dataset is the Olist Brazilian
E-Commerce Public Dataset.

**Prepared by:** Suwaaq Kothari  
**LinkedIn:** https://www.linkedin.com/in/suwaaq-kothari-b0b76b32a

## Repository Structure

- `data/raw/` - Original Olist source files
- `data/processed/` - Analytical base tables and cleaned datasets
- `notebooks/` - Jupyter notebooks for each laboratory
- `src/` - Reusable Python source code
- `reports/` - Dataset summaries and generated reports
- `figures/` - Saved plots and visualizations
- `models/` - Trained model and pipeline artifacts
- `requirements.txt` - Python package dependencies

## Lab Index

| Lab | Topic | Notebook |
|---|---|---|
| 1 | Olist Dataset Introduction | `Lab01_Olist_Dataste_Introduction.ipynb` |
| 2 | Building an Analytical Base Table | `Lab02_Building_Analytical_Base_Table.ipynb` |
| 3 | Data Quality and Exploratory Data Analysis | `Lab03_Data_Quality_EDA_Preprocessing.ipynb` |
| 3.1 | Data as Tensors | `Lab03_1_Understanding_Data_as_Tensors.ipynb` |
| 4 | Scikit-Learn Preprocessing and Modeling Pipeline | `Lab04_Scikit_Learn_Preprocessing_and_Modeling _Pipeline.ipynb` |
| 5 | OLS and Gradient Descent | `Lab05_OLS_gradient_descent.ipynb` |
| 6 | Feature Engineering and Feature Selection | `Lab06_Feature_Engineering_and_Feature_Selection.ipynb` |
| 7 | Model Evaluation and Cross-Validation | `Lab07_Model_Evaluation_and_Cross_Validation.ipynb` |
| 8 | Hyperparameter Tuning and Model Selection | `Lab08_Hyperparameter_Tuning_and_Model_Selection_using_Cross-Validation.ipynb` |
| 9 | Customer Segmentation using K-Means | `Lab09_Customer_Segmentation_using_KMeans.ipynb` |

## Dataset Work

The raw dataset contains orders, customers, order items, payments, reviews,
sellers, products, geolocation data, and category translations. Laboratory
outputs include:

- `olist_orders_abt.csv` - Order-level analytical base table
- `olist_orders_abt_cleaned.csv` - Cleaned order-level analytical base table
- `lab01_dataset_summary.csv` - Summary of the raw dataset tables
- `lab01_data_dictionary.md` - Dataset data dictionary
- `lab02_abt_summary.csv` - Analytical base table column summary
- `late_delivery_pipeline.joblib` - Saved Lab 4 modeling pipeline

## Environment Setup

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
```

On Windows Command Prompt, activate the environment with:

```bat
.venv\Scripts\activate
```

Start Jupyter Lab from the repository root:

```bash
jupyter lab
```

## Running the Labs

Open the notebooks through JupyterLab and run the cells from top to bottom.
Run the notebooks from the repository root or ensure the working directory is
set so that paths beginning with `data/` resolve correctly.

## Current Lab 9 Status

Lab 9 explores unsupervised customer segmentation with RFM-style features and
K-Means. The order-level dataset should first be aggregated by
`customer_unique_id`. The notebook is designed to evaluate candidate cluster
counts using the elbow method and silhouette score, then profile and interpret
the final clusters.