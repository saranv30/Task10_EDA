# Task 10: Python EDA - Summary + Outlier Detection

## Overview
This repository contains my work for the Data Analyst Internship Task 10. I performed EDA on the Students Performance dataset using Python in Google Colab.

### Dataset
- Name: StudentsPerformance.csv (from Kaggle: https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)
- Features: Gender, race/ethnicity, parental education, lunch, test preparation, math/reading/writing scores.
- Rows: 1000, Columns: 8.

### Files
- `task10_eda.ipynb`: Jupyter notebook with code, plots, and explanations.
- `cleaned_dataset.csv`: Dataset after outlier handling (e.g., removed outliers in scores).
- `eda_findings.txt`: Summary of missing values (none), outliers (e.g., 8 in math), correlations (e.g., reading-writing: 0.95).

### Key Insights
- No missing values.
- Scores are mostly normal-distributed with some left-skew (low outliers).
- Strong positive correlations between reading and writing scores.
- Outliers handled by removal to focus on typical performance.
- Interview Notes: EDA helps identify data issues early. IQR detects skewness. Correlation ≠ causation (e.g., high scores may correlate but not cause each other). Not all outliers removed if valid.

### Tools
- Google Colab, pandas, numpy, matplotlib, seaborn.
