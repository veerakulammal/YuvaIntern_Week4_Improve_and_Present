# YuvaIntern Week 4 – Improve and Present

## Project: Titanic Passenger Survival Prediction

### Objective
To improve a Logistic Regression model and evaluate its performance using the Titanic dataset.

### Dataset
- Dataset: Titanic (Seaborn)
- Total records: 891
- Target: Survived (0 = No, 1 = Yes)

### Features Used
- Passenger Class (pclass)
- Sex
- Age
- Siblings/Spouses (sibsp)
- Fare
- FamilySize (additional feature)

### Model Improvement Methods

**1. GridSearchCV**
- Tuned Logistic Regression hyperparameters.
- Used 5-fold cross-validation.

**2. FamilySize Feature**
- Created a new feature:
  `FamilySize = sibsp + parch + 1`

### Model Accuracy

| Model | Accuracy |
|---|---:|
| Baseline Logistic Regression | 81.01% |
| GridSearchCV Tuned Model | 81.01% |
| FamilySize Feature Model | 81.01% |

### Conclusion
Both improvement methods were tested. However, neither increased the test accuracy. The baseline Logistic Regression model was retained because all three models achieved the same accuracy.

### Tools Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

### Google Colab Notebook
[Open Week 4 Notebook](https://colab.research.google.com/drive/11-1dDFqWfFrWo3zSe4R7a6g6NYhSdkSN?usp=sharing)

### Author
Veerakulammal E.

