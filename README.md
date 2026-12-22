# COMPAS Recidivism: Model Comparison + Racial Fairness Analysis on the dataset used for the COMPAS model

## THE QUESTION:
Do some ML models trained on the same data as COMPAS misclassify Black defendants by wrongly labelling them as high risk more often than white defendants among those who did not get rearrested in the next two years? The models see each person’s age, sex, prior and juvenile offense counts, and charge degree. Race is hidden from them, but other features may act as proxies for it.

feature_cols has no columns with any missing values

## Data

ProPublica's two-year recidivism dataset (compas-scores-two-years.csv, 7,214 defendants from Broward County, Florida). No rows had missing values in the selected columns, so none of them were dropped. The model predicts rearrest within two years [which is not the same as reoffending].

## WHAT THE NOTEBOOK DOES:
1. Loads the data and keeps the 7 input columns, the outocme, and the race
2. Turns the text columns into 0/1 columns
3. Splits the data into an 80/20 split and scales the data
4. Trains 6 models: SVM [Support Vector Machine], Random Forest, Neural Network, AdaBoost Classifier, Perceptron, Kernel Ridge Classifier
5. Compares their test accuracy against a no-one is arrested baseline
6. Shows which column was used the most by the Random Forest model
7. Comapres each model's errors and confusion matrices for Black and White defendants

## RESULTS:

# ACCURACY:
BASELINE [No one is arrested]: 54.3%
1. SVM: 67.2%

2. Random Forest: 69.6%

3. Neural Network: 69.1%

4. AdaBoost: 69.3%

5. Perceptron: 61.4%

6. Kernel Ridge: 69.0%

# FAIRNESS GAPS: 
-> FPR gap: among people who were not rearrested, how much more often Black defendants were wrongly labeled high risk
-> PPV gap: among people labeled high risk, how much more often Black defendants were actually rearrested

1. SVM

PPV gap = 6.9
FPR gap = 9.5

2. Random Forest

PPV gap = 7.0
FPR gap = 12.8

3. Neural Network

PPV gap = 9.5
FPR gap = 11.8

4. AdaBoost

PPV gap = 9.1
FPR gap = 11.3

5. Perceptron

PPV gap = 8.9
FPR gap = 6.1

6. Kernel Ridge (a regression model, so its outputs were converted to 0/1 with 0.5 as the cutoff)

PPV gap = 10.4
FPR gap = 10.8

## RESULTS: 
1. The top 4 models all have about a 69% accuracy, which is a modest improvement from the baseline accuracy of 54%
2. Every single model mislabeled Black defendants as high-risk more often than white defendants, with false positive rate gaps of about 6 - 13 even though race was not one of the inputs. This suggests that other inputs, such as prior arrest counts, act as proxies for race