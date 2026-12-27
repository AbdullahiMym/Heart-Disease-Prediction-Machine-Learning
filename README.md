# Heart Disease Prediction Using Machine Learning

This project predicts whether a patient has heart disease from 13 clinical features, such as age and cholesterol.

## Dataset
1,025 records with 13 features and 1 target column:
- 526 with target `1` (heart disease)
- 499 with target `0` (no heart disease)

## Method
1. Loaded and explored the data with pandas
2. Separated the features from the `target` column
3. Split the data into 80% training (820) and 20% testing (205), stratified by class
4. Trained a Logistic Regression model
5. Evaluated it with accuracy, precision, recall and F1-score

## Results
| Metric | Training | Test |
|---|---|---|
| Accuracy | 0.85 | 0.80 |
| Precision | 0.83 | 0.77 |
| Recall | 0.90 | 0.89 |
| F1-score | 0.86 | 0.82 |

On the test set, the model correctly identified 93 of 105 patients with heart disease, with 28 false alarms.

## Tools
Python, pandas, NumPy, Matplotlib, scikit-learn, Jupyter Notebook

## How to Run
1. Install the libraries: `pip install pandas numpy matplotlib scikit-learn jupyter`
2. Download the dataset: (https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset?select=heart.csv)
3. Open the notebook, set the data file path and run all cells

## Limitations
- This dataset has not yet been checked for duplicate rows, which could make the test scores too high.
- This is a learning project and should not be used for medical diagnosis.