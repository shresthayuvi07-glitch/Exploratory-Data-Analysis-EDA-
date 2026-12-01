Exploratory Data Analysis (EDA) on Titanic Dataset
Project Overview
This project performs Exploratory Data Analysis (EDA) on the Titanic
passenger dataset using Python. The purpose is to understand the
dataset, assess data quality, explore individual variables and
relationships between variables, identify important patterns, and
document decisions to consider during the later data-preprocessing
stage.

The notebook focuses on discovering and interpreting patterns rather
than modifying the dataset. Unusual values are investigated and are not
automatically removed simply because they appear extreme.
Dataset Overview
The dataset contains:
- 1,309 rows (passenger records)
- 12 columns (variables)
- One row represents one Titanic passenger
- Target variable: Survived
Main Variables
  Column          Description
  PassengerId   Passenger identifier
Survived      Survival outcome: 0 = No, 1 = Yes
Pclass        Passenger class: 1, 2, or 3
Name          Passenger name
Sex           Passenger sex
Age           Passenger age
SibSp         Number of siblings or spouses aboard
Parch         Number of parents or children aboard
Ticket        Ticket number
Fare          Passenger fare
Cabin         Cabin number
Embarked      Port of embarkation
EDA Workflow
The notebook follows this workflow:
1. Load the dataset
2. Understand the dataset structure and variables
3. Check data quality
4. Perform univariate analysis
5. Perform bivariate analysis
6. Perform multivariate analysis
7. Analyze the target variable
8. Explore patterns, subgroups, and possible anomalies
9. Identify preprocessing and feature-related decisions
10. Summarize the EDA findings
Tools and Libraries
- Python --- programming language
- Pandas --- data loading, inspection, filtering, and analysis
- Matplotlib --- data visualization
- Google Colab --- notebook environment
Key Findings
1. Dataset and Data Quality
- The dataset contains 1,309 passenger records and 12 columns.
- No completely duplicated rows were found.
- Missing values are concentrated in four columns:
  Column         Missing Values   Missing Percentage
  Cabin                 1,014                77.5%
Age                     263                20.1%
Embarked                  2                 0.2%
Fare                      1                 0.1%
- No negative ages were found.
- Pclass contains only the expected values {1, 2, 3}.
- Survived contains only the expected values {0, 1}.
2. Univariate Analysis
- Average passenger age is approximately 29.88 years, and the
  median is 28 years.
- Average fare is approximately 33.30, while the median fare is
  approximately 14.45.
- Fare is strongly right-skewed, with skewness of approximately
  4.37.
- Higher fares are flagged as possible outliers, but they are not
  automatically treated as errors.
- The dataset contains 843 male and 466 female passengers.
- Third class is the largest passenger group, with 709 passengers.
- Southampton (S) is the most common embarkation point.
3. Bivariate Analysis
The analysis identifies differences in fare and survival across
passenger groups.

Average fare by passenger class:

  Passenger Class     Average Fare
  1st Class                  87.51
2nd Class                  21.18
3rd Class                  13.30

Survival rate by sex:

  Sex        Survival Rate
  Female             82.6%
Male               12.9%

Survival rate by passenger class:

  Passenger Class     Survival Rate
  1st Class                   57.6%
2nd Class                   42.2%
3rd Class                   26.9%
4. Multivariate Analysis
Combining passenger class, sex, and survival reveals further
differences:

  Passenger Group      Survival Rate
  1st-class female             97.9%
2nd-class female             94.3%
3rd-class female             66.7%

Male survival rates are much lower within every passenger class.
5. Target Variable Analysis
The target variable Survived has the following distribution:

  Survival Outcome          Percentage
  Did not survive (0)          62.3%
Survived (1)                 37.7%

The target distribution is somewhat imbalanced. This should be
considered when selecting evaluation metrics during a later
machine-learning stage.
Preprocessing Decisions Identified
The EDA suggests that the following issues should be considered in the
next stage:
- Decide how to handle missing values in Age.
- Carefully evaluate the Cabin column because approximately 77.5% of
  its values are missing.
- Handle the small number of missing values in Embarked and Fare.
- Encode categorical variables such as Sex and `Embarked when
  required by the selected model.
- Evaluate whether identifier and text columns such as PassengerId,
  Name, Ticket, and Cabin should be removed, transformed, or
  used for feature engineering.
- Consider an appropriate treatment for the strongly right-skewed
  Fare variable.
- Preserve genuine extreme values unless there is a justified reason
  to modify them.
Important: These are recommendations for the preprocessing stage.
The EDA notebook identifies and documents the issues; it does not
perform the cleaning or preprocessing.
Overall Conclusion
The analysis indicates that Sex and Passenger Class are strongly
associated with survival, while Fare also differs considerably across
passenger classes. The survival rate is substantially higher among
female passengers and passengers in higher classes.

The dataset has no completely duplicated rows and no invalid values in
the checks performed. However, missing data---particularly in Cabin
and Age---requires attention before machine-learning model training.
How to Run the Notebook
1. Download or clone this repository.
2. Open Exploratory_Data__Analysis_Notebook.ipynb in Google Colab or
   Jupyter Notebook.
3. Make the Titanic dataset CSV file available in your environment.
4. Update the CSV file path in the data-loading cell to match your file
   location.
5. Run the notebook cells in order.
Example:
import pandas as pd

df = pd.read_csv("/path/to/titanic_dataset.csv")
The notebook currently uses a CSV file path that may need to be adjusted
to your own Google Colab or local environment.
Next Stage
The next stage after this EDA project is:

Data Cleaning & Preprocessing → Feature Engineering / Feature
Selection → Train-Test Split → Model Training → Model Evaluation
Project Status
Completed: Exploratory Data Analysis (EDA)
