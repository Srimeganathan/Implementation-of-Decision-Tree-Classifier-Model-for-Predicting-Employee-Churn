# Implementation-of-Decision-Tree-Classifier-Model-for-Predicting-Employee-Churn

## AIM:
To write a program to implement the Decision Tree Classifier Model for Predicting Employee Churn.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm

1. .Load employee data and split it into training and testing sets.

2.Train a Decision Tree classifier using entropy as the split criterion.

3.Evaluate the model using accuracy, confusion matrix, and classification report.

4.Use the trained model to predict whether a new employee will stay or leave. 


## Program:
```
/*
Program to implement the Decision Tree Classifier Model for Predicting Employee Churn.
Developed by: Srimeganathan S
RegisterNumber:  212224230273
*/

import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import accuracy_score, classification_report, confusion_matrix
from sklearn.tree import plot_tree
import matplotlib.pyplot as plt

df = pd.read_csv("/content/Employee.csv")
df.head()
df.info()
…    filled=True
)
plt.show()

```

## Output:
<img width="721" height="620" alt="Screenshot 2026-12-02 133608" src="https://github.com/user-attachments/assets/3381e356-af7d-4a38-8d5a-0ea721638cbb" />
<img width="752" height="382" alt="Screenshot 2026-12-02 133642" src="https://github.com/user-attachments/assets/6d6f805a-9854-4359-8778-df9eb38c4081" />


## Result:
Thus the program to implement the  Decision Tree Classifier Model for Predicting Employee Churn is written and verified using python programming.
