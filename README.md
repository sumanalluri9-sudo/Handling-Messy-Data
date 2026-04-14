# Customer Data Preprocessing

## Overview
This project demonstrates how to clean and preprocess a raw customer dataset before training a machine learning model.

The dataset contains:
- Missing values
- Duplicate records
- Categorical text columns
- Numerical columns with different scales

This script performs data cleaning, categorical encoding, and feature scaling.

---

## Dataset
The synthetic dataset includes the following columns:

- `customer_id` : Unique customer identifier
- `age` : Customer age
- `city` : City of residence
- `gender` : Customer gender
- `annual_income` : Customer annual income

---

## Tasks Performed

### Task 1 — Clean the Data
The following cleaning steps are applied:
- Missing values in `age` are filled using the **median**
- Missing values in `city` are filled using the **mode**
- Duplicate rows are removed

### Task 2 — Encode Categorical Columns
The categorical columns are encoded as follows:
- `city` is transformed using **One-Hot Encoding**
- `gender` is transformed using **Label Encoding**

### Task 3 — Scale Numerical Features
The numerical columns `age` and `annual_income` are scaled using:
- **Min-Max Scaling**
- **Standardisation**

---

## Libraries Used
Make sure the following Python libraries are installed:

```bash
pip install pandas numpy scikit-learn
