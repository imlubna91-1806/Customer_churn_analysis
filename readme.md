


 ````markdown
# Customer Churn Analysis

## Project Overview
This project analyzes customer churn using the `churn-bigml-80.csv` dataset. The goal is to understand which customer attributes influence churn and to build predictive models that classify whether a customer is likely to churn.

## Repository Structure
- `scripts/01_data_analysis.ipynb` - Jupyter notebook with data loading, exploratory data analysis, preprocessing, model training, evaluation, and model saving.
- `churn-bigml-80.csv` - dataset used for analysis.
- `readme.md` - project documentation.
- `rf_model.pkl` - saved Random Forest model (optional after training).

## Dataset Summary
- Target variable: `Churn`
- Key features:
  - `International plan`
  - `Voice mail plan`
  - `Customer service calls`
  - `total day minutes`
  - `total eve minutes`
  - `total night minutes`
  - `total intl minutes`
  - `total day charge`
  - `total eve charge`
  - `total night charge`
  - `total intl charge`

## Analysis Steps
1. Import libraries and load data.
2. Inspect dataset shape, data types, missing values, and duplicates.
3. Explore target distribution and feature behavior.
4. Perform univariate and bivariate analysis:
   - Count plots for categorical variables
   - Histograms and boxplots for numeric variables
   - Correlation matrix for numeric features
5. Preprocess data:
   - Convert target labels to numeric
   - Split data into train and test sets with stratification
   - Apply scaling to numeric features
   - Apply one-hot encoding to categorical features
6. Train models:
   - Logistic Regression
   - Random Forest Classifier
7. Evaluate models using:
   - Accuracy
   - Classification report
   - Confusion matrix
   - ROC AUC (for logistic regression)

## Key Findings
- Churn distribution is imbalanced, so stratified splitting is used.
- Customers with an international plan and higher counts of customer service calls are more likely to churn.
- Random Forest generally performs better than Logistic Regression on this dataset.
- Model evaluation should include precision, recall, and F1-score in addition to accuracy.

## Installation
1. Create and activate a Python virtual environment:
   - PowerShell:
     ```powershell
     python -m venv .venv
     .venv\Scripts\Activate.ps1
     ```
   - Command Prompt:
     ```cmd
     python -m venv .venv
     .venv\Scripts\activate
     ```
2. Install required packages:
   ```powershell
   pip install pandas numpy matplotlib seaborn scikit-learn joblib
   ```

## How to Run
1. Open `scripts/01_data_analysis.ipynb` in Jupyter Notebook or VS Code.
2. Run all notebook cells in order.
3. The notebook will load the dataset, perform EDA, train models, evaluate them, and save the best model.

## Model Saving
The notebook saves the best model using `joblib`:
```python
joblib.dump(rf_model, 'rf_model.pkl')
```

## Recommended Improvements
- Add cross-validation and hyperparameter tuning.
- Investigate class imbalance with sampling techniques.
- Use feature importance or SHAP values for interpretability.
- Add a second notebook or script for model deployment and inference.

## Notes
- Ensure `churn-bigml-80.csv` is available in the project root or update the notebook file path.
- Keep the notebook organized with clear section headings and comments.

```

filepath: c:\Users\Amjad-PC\Desktop\Customer_churn-anslysis\readme.md# Customer Churn Analysis

## Project Overview
This project analyzes customer churn using the `churn-bigml-80.csv` dataset. The goal is to understand which customer attributes influence churn and to build predictive models that classify whether a customer is likely to churn.

## Repository Structure
- `scripts/01_data_analysis.ipynb` - Jupyter notebook with data loading, exploratory data analysis, preprocessing, model training, evaluation, and model saving.
- `churn-bigml-80.csv` - dataset used for analysis.
- `readme.md` - project documentation.
- `rf_model.pkl` - saved Random Forest model (optional after training).

## Dataset Summary
- Target variable: `Churn`
- Key features:
  - `International plan`
  - `Voice mail plan`
  - `Customer service calls`
  - `total day minutes`
  - `total eve minutes`
  - `total night minutes`
  - `total intl minutes`
  - `total day charge`
  - `total eve charge`
  - `total night charge`
  - `total intl charge`

## Analysis Steps
1. Import libraries and load data.
2. Inspect dataset shape, data types, missing values, and duplicates.
3. Explore target distribution and feature behavior.
4. Perform univariate and bivariate analysis:
   - Count plots for categorical variables
   - Histograms and boxplots for numeric variables
   - Correlation matrix for numeric features
5. Preprocess data:
   - Convert target labels to numeric
   - Split data into train and test sets with stratification
   - Apply scaling to numeric features
   - Apply one-hot encoding to categorical features
6. Train models:
   - Logistic Regression
   - Random Forest Classifier
7. Evaluate models using:
   - Accuracy
   - Classification report
   - Confusion matrix
   - ROC AUC (for logistic regression)

## Key Findings
- Churn distribution is imbalanced, so stratified splitting is used.
- Customers with an international plan and higher counts of customer service calls are more likely to churn.
- Random Forest generally performs better than Logistic Regression on this dataset.
- Model evaluation should include precision, recall, and F1-score in addition to accuracy.

## Installation
1. Create and activate a Python virtual environment:
   - PowerShell:
     ```powershell
     python -m venv .venv
     .venv\Scripts\Activate.ps1
     ```
   - Command Prompt:
     ```cmd
     python -m venv .venv
     .venv\Scripts\activate
     ```
2. Install required packages:
   ```powershell
   pip install pandas numpy matplotlib seaborn scikit-learn joblib
   ```

## How to Run
1. Open `scripts/01_data_analysis.ipynb` in Jupyter Notebook or VS Code.
2. Run all notebook cells in order.
3. The notebook will load the dataset, perform EDA, train models, evaluate them, and save the best model.

## Model Saving
The notebook saves the best model using `joblib`:
```python
joblib.dump(rf_model, 'rf_model.pkl')
```

## Recommended Improvements
- Add cross-validation and hyperparameter tuning.
- Investigate class imbalance with sampling techniques.
- Use feature importance or SHAP values for interpr

etability.
- Add a second notebook or script for model deployment and inference.

## Notes
- Ensure `churn-bigml-80.csv` is available in the project root or update the notebook file path.
- Keep the notebook organized with clear section headings and comments.

```

filepath: c:\Users\Amjad-PC\Desktop\Customer_churn-anslysis\readme.md