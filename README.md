# Data-201---Project-3

Project Description

This project investigates whether demographic characteristics and pre-existing health conditions can help predict whether COVID-19 patients were discharged or deceased using the Stony Brook University COVID-19 Dataset. I compared logistic regression with a neural network to examine whether a more complex model improved prediction of patient outcomes among 1,384 patients.

The six predictors included age group, gender, hypertension, diabetes, chronic kidney disease, and COPD.

**Dataset choice:** National Cancer Institute, Cancer Imaging Archive, COVID-19 Pateints at Stony Brook University

https://www.cancerimagingarchive.net/collection/covid-19-ny-sbu/

Main Finding

Both models achieved approximately 89% test accuracy but struggled to correctly identify deceased patients. Although the final neural network achieved slightly higher deceased-class recall than logistic regression, the improvement was small. This highlights how class imbalance, missing information, and limited clinical predictors may affect predictive performance.


##### Final Results Table

| Model | Test Accuracy | Recall (Deceased) |
|---|---:|---:|
| Logistic Regression | 89.3% | 21.7% |
| Final Neural Network | 89.0% | 23.9% |

**Final Neural Network Settings:** 50 hidden neurons, ReLU activation, Adam optimizer, and a learning rate of 0.001.
