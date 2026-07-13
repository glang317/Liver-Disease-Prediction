# Liver-Disease-Prediction
Application of machine learning algorithms to predict fatty liver disease.

Predicting metabolic dysfunction-associated steatotic (fatty) liver disease.
Predicting liver steatosis based on CAP (Controlled Attenuation Parameter) Scores using routine clinical and 
metabolic panel datasets aggregated from NHANES. NHANES: National Health and Nutrition Examination Survey (CDC).

Machine Learning: Performed regression and classification analysis using scikit-learn ml with Python. 
                  The Objective of the project is to exercise machine learning algorithms on a real-world dataset. 
                  ------ DO NOT USE FOR MEDICAL DIAGNOSIS ------
                  
Content: File Description liverpred.py 14 predictors, including body composition (BMI), lipid panel, and blood pressure. 
         Data file data.csv is a merged dataset obtained from public data (NHANES).
         
Usage: The code loads the dataset, compares regression and classification models via cross-validation, 
      tunes the best model, and prints the performance metrics.
Methodology: 
A. Problem Framing: The target is a continuous variable with a range between 100 and 400 decibels/m. 
                    In this context, a linear regression model is appropriate. The target variable is then divided 
                    into groups of less than 238 db/m (0) and 238 db/m or greater (1). 
                    The zero (0) indicates a disease-free liver, and (1) indicates at least 11% fatty liver. 
B. Model comparison: Linear Regression and Random Forest Classifier. 
C. Tuning: Best performance using random search methods. 
D. Evaluation: R-squared, MAE for linear regression. Accuracy, precision, and recall for the classification model.
