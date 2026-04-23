# E-commerce-Business-Analysis-and-Sales-Prediction

## Overview
This project focuses on building a full data pipeline to analyze consumer behavior and optimize sales performance for a large-scale e-commerce platform. Utilizing a dataset of **1 million interaction records**, the project implements an end-to-end Data Engineering and Machine Learning workflow to derive actionable business insights.

## Project Architecture
1. **ETL & Data Engineering:**
   - Integrated and cleaned a high-dimensional dataset (22 columns, 1M rows).
   - Handled missing values, duplicates, and performed feature scaling.
   - Optimized data types for large-scale processing using Pandas.
2. **Exploratory Data Analysis (EDA):**
   - Analyzed Key Performance Indicators (KPIs) to identify dominant market shares (Samsung & Apple).
   - Investigated the **Conversion Funnel**, identifying a critical drop-off point between "View" and "Cart" stages.
3. **Machine Learning & Modeling:**
   - Built a predictive model to forecast purchasing intentions.
   - Addressed class imbalance issues using **SMOTE** (Synthetic Minority Over-sampling Technique).
   - Implemented a **Random Forest Classifier**, achieving high accuracy in predicting user conversion.
4. **Data Visualization:**
   - Developed an interactive dashboard to visualize sales trends, brand performance, and user engagement metrics.

## Technologies Used
- **Python:** Pandas, NumPy, Scikit-Learn (Random Forest, SMOTE).
- **Visualization:** Matplotlib, Seaborn, Power BI/Tableau (for the Dashboard).
- **Domain:** Data Engineering, Big Data Analytics, E-commerce Optimization.

## Key Insights
- Identified a significant conversion gap, providing a roadmap for UX/UI optimizations.
- Discovered that session duration is a leading indicator of purchase intent.
