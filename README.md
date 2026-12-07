# Beauty & Wellness Customer Insights | Data Science Project

## Project Overview

This project focuses on analyzing customer satisfaction patterns in the skincare industry using product information and customer reviews.

The objective is to identify patterns associated with customer product recommendations and investigate whether selected product and reviewer attributes can help predict recommendation outcomes using machine learning.

The project follows a six-week Data Science internship workflow, covering business problem definition, data sourcing, data preprocessing, exploratory data analysis, feature engineering, predictive modeling, and model evaluation.

## Business Problem

Skincare businesses receive large volumes of customer feedback across different products and brands. Analyzing this feedback systematically can help identify customer satisfaction patterns, product-related concerns, and differences in recommendation behavior.

This project investigates the factors associated with customer recommendations and explores a classification approach using available product and reviewer information.

## Dataset

**Source:** [Sephora Products and Skincare Reviews – Kaggle](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews)

The supplied dataset contains:

- 8,494 product records
- 1,094,411 customer review records
- Product information, including brand, category, price, and ingredients
- Review information, including ratings, recommendation indicators, review text, and reviewer attributes

The dataset is associated with Sephora and should not be considered representative of all skincare consumers or markets.

Raw dataset files are not included in this repository. Refer to `data/README.md` for source and setup information.

## Project Objectives

- Understand customer satisfaction patterns in the skincare industry.
- Examine product and reviewer attributes associated with recommendations.
- Perform data cleaning and preprocessing.
- Conduct exploratory data analysis and feature engineering.
- Develop and compare classification models.
- Evaluate model performance using appropriate metrics.
- Translate analytical findings into business recommendations.

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Jupyter Notebook
- Git and GitHub

## Weekly Progress

| Week | Focus Area | Status |
|---|---|---|
| Week 1 | Data Science Orientation & Problem Definition | Completed |
| Week 2 | Data Identification, Sourcing & Initial Analysis Planning | Upcoming |
| Week 3 | Data Cleaning & Preprocessing | Upcoming |
| Week 4 | Exploratory Data Analysis & Feature Engineering | Upcoming |
| Week 5 | Predictive Modeling & Algorithm Selection | Upcoming |
| Week 6 | Model Evaluation & Business Impact Communication | Upcoming |

## Repository Structure

- `reports/` – Weekly internship reports
- `data/` – Dataset documentation and source information
- `notebooks/` – Python analysis notebooks
- `src/` – Reusable Python scripts
- `visuals/` – Data visualizations and model evaluation outputs

## Current Progress

Week 1 established the business problem, project objectives, research questions, initial hypotheses, and proposed analytical approach.

The supplied product and review files were inspected to verify dataset structure, record counts, product-to-review matching, and the availability of the recommendation target.

## Important Considerations

- The recommendation target contains missing values.
- The target classes are imbalanced.
- Product ratings will be excluded from the initial predictive feature set because of their strong relationship with the recommendation outcome.
- Model performance will be compared against a baseline.
- Findings will be interpreted as associations rather than causal relationships.

## Project Outcome

The expected outcome is a structured data science project demonstrating the use of Python-based data analysis, statistical exploration, feature engineering, predictive modeling, and business-oriented interpretation.

---

**Project Category:** Data Science | Customer Analytics | Machine Learning  
**Industry:** Beauty & Wellness | Skincare
