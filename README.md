# MSCS 634 – Project Deliverable 1
## Data Collection, Cleaning, and Exploration

---

## Dataset Summary

**Name:** Pima Indians Diabetes Database  
**Source:** UCI Machine Learning Repository / Kaggle  
**Records:** 768  
**Attributes:** 9 (8 features + 1 binary target)  

| Feature | Description |
|---|---|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration (2-hr oral glucose test) |
| BloodPressure | Diastolic blood pressure (mm Hg) |
| SkinThickness | Triceps skin fold thickness (mm) |
| Insulin | 2-hr serum insulin (µU/mL) |
| BMI | Body mass index (kg/m²) |
| DiabetesPedigreeFunction | Genetic diabetes likelihood score |
| Age | Age in years |
| Outcome | 1 = Diabetic, 0 = Not diabetic (target) |

**Justification:** The dataset satisfies all project requirements (9 attributes, 768 records). It is a well-studied healthcare dataset enabling meaningful insights across preprocessing, regression, classification, clustering, and association rule mining in subsequent deliverables.

---

## Key Insights from EDA

1. **Glucose is the strongest predictor** of diabetes (r = 0.49 with Outcome), confirmed by both the correlation matrix and boxplots.
2. **Class imbalance:** ~65% non-diabetic, ~35% diabetic — future models must address this with class weighting or resampling.
3. **Missing data** was encoded as 0 in physiologically impossible columns (Glucose, BloodPressure, SkinThickness, Insulin, BMI). A total of 652 such zeros were replaced with column medians.
4. **Insulin** had the highest missing rate (374 zeros, ~49%), making it a noisy feature that will benefit most from imputation.
5. **Age and Pregnancies** are right-skewed — log transformations were applied as engineered features in Deliverable 2.
6. The pairplot shows **clear visual separation** between diabetic and non-diabetic patients along the Glucose and BMI axes.

---

## Data Cleaning Steps

| Step | Method | Rationale |
|---|---|---|
| Missing value identification | Replace 0s in 5 clinical columns with NaN | 0 is physiologically impossible for Glucose, BP, SkinThickness, Insulin, BMI |
| Imputation | Median imputation per column | Robust to outliers; preserves distribution shape |
| Duplicate removal | `drop_duplicates()` | No duplicates found in this dataset |
| Outlier handling | IQR-based Winsorizing (clip to 1.5×IQR) | Reduces distortion in distance-based algorithms without removing records |

**Final cleaned dataset shape:** 768 rows × 9 columns, 0 missing values.

---

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Zeros masking missing values | Used domain knowledge (clinical thresholds) to identify and replace |
| High missing rate in Insulin (~49%) | Median imputation chosen over removal to preserve dataset size |
| Outliers in Insulin and Pregnancies | Winsorizing (capping) applied instead of deletion to retain all 768 records |
| Class imbalance | Documented for Deliverable 3; will use `class_weight='balanced'` in classifiers |

---

## Files

- `Deliverable1_Data_Cleaning_EDA.ipynb` — Full notebook with code, outputs, and visualizations
- `diabetes.csv` — Original raw dataset
- `diabetes_cleaned.csv` — Cleaned dataset used in Deliverable 2+
- `fig1_distributions.png` — Feature distribution histograms
- `fig2_boxplots.png` — Boxplots by Outcome
- `fig3_correlation.png` — Correlation heatmap
- `fig4_pairplot.png` — Pairplot of key features
