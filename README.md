# Academic-Performance-Classification-Sales-Clustering
End-to-end data science project (FIT1043) covering data wrangling, exploratory data analysis, supervised classification (MLP) for student academic performance prediction, and unsupervised K-Means clustering on sales data using Python and Scikit-learn.

## Project Overview

### Part A: Supervised Learning — Student Academic Performance Prediction
* **Data Wrangling & Consistency Auditing:** Handled missing values and anomalies, and resolved inconsistencies between `GPA` and `GradeClass` by leveraging the strong negative correlation between `Absences` and academic performance.
* **EDA & Feature Engineering:** Analyzed feature distributions and correlations (e.g., `Absences`, `StudyTimeWeekly`, `ParentalSupport`), performed feature scaling, and split the dataset (75/25 train-test split).
* **Modeling & Evaluation:** Trained and evaluated classification models (including Multi-Layer Perceptron) using confusion matrices and error analysis (examining feature overlaps in `B` vs. `C` misclassifications), generating final predictions for Kaggle submission.

### Part B: Unsupervised Learning — Sales Data Clustering
* **Exact Data Imputation:** Reconstructed missing numerical fields without information loss by leveraging exact mathematical relationships (e.g., `Sales = Product Price × Quantity`) and validating edge cases.
* **K-Means Clustering:** Applied K-Means clustering across multiple values of $k$ to segment sales records and visualized cluster structures.

## Tech Stack
* **Language:** Python 3
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-learn
* **Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

## Dataset
* Dataset is above.
