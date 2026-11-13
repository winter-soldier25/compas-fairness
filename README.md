# COMPAS Recidivism: Model Comparison + Racial Fairness Analysis on the dataset used for the COMPAS model

## THE QUESTION:
Do some ML models trained on the same data as COMPAS misclassify Black defendants by wrongly labelling them as high risk more often than white defendants among those who did not get rearrested in the next two years? The models see each person’s age, sex, prior and juvenile offense counts, and charge degree. Race is hidden from them, but other features may act as proxies for it.