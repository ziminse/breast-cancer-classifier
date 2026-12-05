# breast-cancer-classifier
Logistic Regression classifier that predicts whether a breast tumor is malignant or benign from cell-nucleus measurements. Learning project.


A supervised machine learning project that predicts whether a breast tumor is malignant or benign, using measurements of cell nuclei  (downloaded from Kaggle).

IMPORTANT: This is a learning project. It is not a medical tool and must not be used for diagnosis or any clinical decision.


ABOUT THE PROJECT

I built this to practice the full machine learning workflow: exploring data, preventing data leakage, validating a model properly, and explaining what it learned. I used Logistic Regression because it is simple, fast, and its coefficients can be interpreted.


DATASET

Source:  Data Set on Kaggle (https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data)



METHOD

1. Dropped the id column and an empty extra column.
2. Encoded the target: malignant as 1 and benign as 0.
3. Checked feature correlations with a heatmap. Size features (radius, perimeter, area) were almost duplicates, so I removed 10 highly correlated features and kept 20.
4. Split the data 80 percent train and 20 percent test, stratified so both sets keep the same class ratio.
5. Built a scikit-learn Pipeline (StandardScaler, then Logistic Regression) so scaling is learned only from training data and never leaks from held-out data.
6. Ran 5-fold stratified cross-validation on the training set.
7. Evaluated once on the held-out test set.


RESULTS

Recall is the metric I focused on, because missing a real cancer is worse than a false alarm.

5-fold cross-validation (mean plus or minus standard deviation):
Accuracy: 0.967 plus or minus 0.010
Precision: 0.970 plus or minus 0.001
Recall: 0.941 plus or minus 0.026
F1: 0.955 plus or minus 0.014

Cross-validation scores for each fold:
Accuracy: 0.956, 0.978, 0.967, 0.956, 0.978
Precision: 0.969, 0.971, 0.970, 0.969, 0.971
Recall: 0.912, 0.971, 0.941, 0.912, 0.971
F1: 0.939, 0.971, 0.955, 0.939, 0.971


Test set confusion matrix: 72 benign patients correctly cleared, 39 cancers caught, 3 cancers missed, 0 false alarms.

The test recall of 0.93 falls inside the cross-validation range, so the model behaves consistently on unseen patients. The test precision of 1.00 is higher than the cross-validated 0.97 because this small test set happened to contain no false alarms, so the cross-validated value is the safer estimate.

Exploratory note: lowering the decision threshold from 0.5 to 0.30 on the test set caught 41 of 42 cancers, at the cost of 2 false alarms. I chose that value after seeing test results, so treat it as illustrative and not as a validated result.


CHARTS

The reports folder contains four charts: class balance, correlation heatmap, confusion matrix, and logistic regression coefficients.


KEY INSIGHTS

1. Size features are almost duplicates of each other (correlation between 0.94 and 1.0). When I removed the duplicates, their weight moved onto the remaining size feature (radius_worst), so coefficients should be read for groups of features and not one at a time.
2. The largest positive coefficients belong to features describing cell size, edge irregularity (concavity and concave points) and texture, which fits the idea that malignant nuclei are larger and more irregular.
3. Some shape features have negative coefficients. Because shape features are still correlated with each other, these are likely correction terms, and I do not read them as protective factors.


LIMITATIONS

1. Small dataset (569 patients) from a single source, with no external validation.
2. The test set has only 42 malignant cases, so one patient changes recall by about 2.4 points.
3. The features are measurements from an already collected biopsy sample. The model does not read scans or images.
4. Not validated clinically and not for real world use.




TOOLS

Python, pandas, scikit-learn, matplotlib, seaborn
