**Bulbar Dysfunction and Dietary Composition in ALS**

Analysis code for my research paper using the ALS COSMOS cohort.

**Questions:** Does diet composition shift as bulbar (swallowing) function declines, and does a softer diet predict faster functional decline?

**Methods**
- Data cleaning and grouping of 295 patients by ALSFRS-R bulbar subscale (Normal, Mild, Severe)
- 36 dietary outcomes modeled with OLS regressions (categorical and trend), adjusted for age, sex, and calories, with Benjamini-Hochberg FDR correction
- Pre-specified Bulbar Dietary Signature Score (BDSS) tested as a predictor of 3-month ALSFRS-R decline (nested OLS models)
- Exploratory LASSO regression with 10-fold cross-validation and stability selection (1,000 half-samples)

**Tools:** Python (pandas, NumPy, statsmodels, SciPy, scikit-learn, matplotlib), Deepnote

**Data:** ALS COSMOS data are not included; they are available only under a data use agreement.
