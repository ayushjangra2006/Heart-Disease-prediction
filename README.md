# Heart-disease-prediction-ml

Predicts whether a person has heart disease from 13 clinical features, using Logistic Regression. Built in Google Colab with Python, Pandas, NumPy and scikit-learn.

## What I did

- Loaded the dataset of 302 patient records with 13 features (age, sex, chest pain type, resting BP, cholesterol, max heart rate, etc.)
- Separated the features and the target (1 = heart disease, 0 = no heart disease)
- Split the data 80/20 with stratification to keep the class balance
- Trained a Logistic Regression model and checked accuracy on training and test data
- Built a prediction system that takes one patient's values and returns the diagnosis

## Results

|   Data   | Accuracy |
| Training |  ~85%    |
|   Test   |  ~82%    |

The small gap between training and test accuracy shows the model is not badly overfitting.


