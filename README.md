# Chronic Kidney Disease Prediction

A machine learning project that explores how clinical and laboratory measurements can be used to classify records as chronic kidney disease (CKD) or not CKD. The notebook compares preprocessing strategies, individual classifiers and ensemble methods using a held-out test set and cross-validation.


## Project overview

- **Task** — Binary classification of CKD versus Not CKD.
- **Dataset** — 400 records, 24 predictors and one target column (`class`).
- **Final model** — Random Forest, selected after hyperparameter tuning.
## Repository structure

```text
Kidney-Disease-Analysis/
├── Documentation/
│   ├── Chronic_Kidney_Report.pdf       # Project report
│   └── CKD_Prediction_Detailed.pptx     # Presentation slides
├── .gitignore
├── Data_mining_project.ipynb            # Analysis, preprocessing and evaluation
├── kidney_disease.csv                  # Input dataset
└── README.md                           # Project guide
```

Running the notebook also saves `ckd_model.joblib`, `kidney_disease_clean.csv`, `model_comparison.csv` and `preprocessing_comparison.csv` in the working directory.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/radwasabry2006/Kidney-Disease-ML-Project.git
cd Kidney-Disease-ML-Project
```

### 2. Create a virtual environment

On Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies and open the notebook

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scipy scikit-learn joblib
jupyter notebook Data_mining_project.ipynb
```

Keep `kidney_disease.csv` in the same directory as the notebook. In Jupyter, select **Run All** to reproduce the analysis. The model comparison and grid search may take a few minutes. Package versions can affect results.

## Streamlit web application

Explore the dataset, clean and preprocess it, train classifiers, compare results and make predictions in [Data Science Studio](https://github.com/radwasabry2006/Data-Science-Studio).

The Studio is a separate, dataset-independent application. It trains a model from the uploaded data using the settings you select. Its results may differ from the saved notebook results.

### Run on Windows PowerShell

From a directory where you want to clone the Studio:

~~~powershell
git clone https://github.com/radwasabry2006/Data-Science-Studio.git
cd Data-Science-Studio\ds_studio
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py
~~~

Open the local URL printed in the terminal. Keep the terminal running while using the app.

### Explore the CKD project

1. Upload this repository's kidney_disease.csv in the Studio.
2. Use Data Cleaning and Data Preprocessing to review the data and configure transformations.
3. In Machine Learning, select class as the target, choose classification and select Random Forest.
4. Train the model, review the results and use the Predict tab to try new inputs.
## Project documentation

- [Project report](Documentation/Chronic_Kidney_Report.pdf)
- [Presentation slides](Documentation/CKD_Prediction_Detailed.pptx)

## Methodology

1. **Inspect the data** — Review types, class balance, missing values, distributions and correlations.
2. **Clean and encode** — Strip whitespace, convert numeric fields, map binary categories to 0/1, check duplicates and screen for outliers with the IQR rule. The notebook retains outliers.
3. **Split the data** — Use a stratified 80/20 train/test split with a random seed of 42.
4. **Compare preprocessing** — Test mean, median and KNN imputation with no scaling, StandardScaler or MinMaxScaler. Mean imputation and standard scaling achieved the highest average cross-validation F1 across the tested combinations.
5. **Select features** — Compare 5, 10, 15 and all features with SelectKBest and ANOVA F scores. The notebook selected 10 features.
6. **Train and evaluate** — Compare Logistic Regression, Decision Tree, KNN, SVM and Random Forest, along with Bagging, AdaBoost and Gradient Boosting. Evaluate accuracy, precision, recall, F1, ROC-AUC and confusion matrices.
7. **Tune and interpret** — Use five-fold cross-validation and GridSearchCV for Random Forest and Gradient Boosting. Examine permutation feature importance on the test set.

## Results

The following values are from the saved notebook outputs for the baseline comparison. CV F1 is the mean across five training folds. Test metrics use the same 80-record holdout.

| Model | CV F1 | Test accuracy | Test F1 |
|---|---:|---:|---:|
| Random Forest | 0.9951 | 100.00% | 1.0000 |
| SVM | 0.9949 | 100.00% | 1.0000 |
| Bagging | 0.9926 | 98.75% | 0.9899 |
| Gradient Boosting | 0.9902 | 100.00% | 1.0000 |
| AdaBoost | 0.9897 | 96.25% | 0.9691 |
| Logistic Regression | 0.9897 | 98.75% | 0.9899 |
| Decision Tree | 0.9878 | 98.75% | 0.9899 |
| KNN | 0.9872 | 100.00% | 1.0000 |

After tuning, Random Forest and Gradient Boosting both reached a reported CV F1 of 0.9951. The notebook selected Random Forest on the tie. The selected forest used 100 trees, no maximum depth limit and a minimum leaf size of 1.

On the held-out set, the selected model classified all 80 records correctly. Accuracy, precision, recall, F1 and ROC-AUC were all 1.00. Specific gravity had the largest reported permutation importance.

## Limitations

The dataset is small, and a perfect score on one split does not establish clinical performance. Preprocessing choices and model settings were selected using cross-validation on the training data. Independent validation on a larger, representative dataset is needed. This project is an educational research prototype and should not be used for clinical diagnosis.

## Dataset and attribution

The data is based on the [UCI Chronic Kidney Disease dataset](https://doi.org/10.24432/C5G020).

Rubini, L., Soundarapandian, P., & Eswaran, P. (2015). *Chronic Kidney Disease* [Dataset]. UCI Machine Learning Repository. The dataset is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

