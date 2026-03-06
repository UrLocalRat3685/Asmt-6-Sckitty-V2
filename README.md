# Asmt-6-Sckitty-V2

The purpose of this project was to explore machine learning classification using Python and the Scikit-Learn library! I used the built-in breast cancer dataset from Scikit-Learn to train and evaluate multiple classification models with the goal of comparing the performance of different models in mind. This was to determine which one predicts whether a tumor is malignant or benign the best!

## Dataset

FOr this project, I used the built-in **Breast Cancer dataset** provided by Scikit-Learn!

The dataset contains medical predictor variables related to breast cancer tumors, along with a target variable that indicates whether the tumor is malignant or benign*

The dataset includes variables such as:

- Mean radius
- Mean texture
- Mean perimeter
- Mean area
- Mean smoothness
- Several other tumor measurement features

These were used to help predict whether a tumor is malignant or benign :)

## Models Implemented

I used three different **classification models** to train & test!:

- Logistic Regression
- Random Forest Classifier
- K-Nearest Neighbors (KNN) Classifier

Each model was trained using the training portion of the dataset and then evaluated using unseen test data

## Implementing!

The dataset was loaded using:

```python
datasets.load_breast_cancer()
```

and then split into training and testing sets using:

```python
train_test_split()
```

Each model was trained using the `.fit()` method and then the predictions were generated using `.predict()`

A little breakdown of the process would go like this:

1. We load the dataset  
2. Then we split it into training and testing data  
3. Train the classification models  
4. Generate our predictions  
5. Evaluate model performance using metrics and done!

Which then leads us too...

## Model Performance

After evaluating the models, it was clear that **Random Forest Classifier** took the win here!

It achieved the highest overall accuracy and F1 score compared to the other models tested. This also showed that it was not only able to capture the relationship between the dataset features, but also classify tumors as malignant or benign more effectively than the other models!!

Logistic Regression performed well too, but it had slightly lower performance metrics, and K-Nearest Neighbors showed the weakest overall performance for this dataset :(

## Methods and Attributes Used

Here's also a list of the main Scikit-Learn methods I used in this project!!

- `load_breast_cancer()` – loads the dataset  
- `train_test_split()` – splits the dataset into training and testing sets  
- `fit()` – trains the model  
- `predict()` – generates predictions  
- evaluation metric functions from `sklearn.metrics`

These methods let the machine learning models to be trained and evaluated a little better!(I was actually shown this back in a class I had in High-School. Cool to finally use it!!)

## Limitations

There are unfortunately several limitations to this analysis :(

- The models were trained using default hyperparameters, so they weren't tuned perfectly
- Model performance could technically vary depending on the training/testing split
- Some of the lower-performing classification models may perform better with additional feature engineering or preprocessing

Future improvements could include hyperparameter tuning, cross-validation, and testing additional classification algorithms!

## Conclusion

This project shows just how machine learning classification models can be applied to real-world medical datasets. By comparing the different classification approaches and evaluation metrics, its possible to identify which model performs best for each specific prediction task. In this case, the Random Forest Classifier was the winner of the night, and produced the most accurate results for classifying breast cancer tumors!! 

V2 because I think I messed up my other read-me really bad and I'd rather just make a new one lol
