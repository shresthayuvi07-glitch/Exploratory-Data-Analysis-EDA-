## Exploratory Data Analysis (EDA) on Titanic Dataset

📌 Project Overview
This project performs Exploratory Data Analysis (EDA) on the Titanic dataset using Python. The main objective is to understand the dataset, examine data quality, explore relationships between variables, identify patterns, and document important findings before moving to the data preprocessing and machine learning stages.

The analysis focuses on understanding the data rather than modifying or cleaning it.
---

📊 **Dataset Overview**
The dataset contains:
- Rows: 1,309 passenger records
- Columns: 12 variables
- Target Variable: Survived
- Each row represents: One Titanic passenger.
Dataset Features
Column	Description
PassengerId	Unique passenger identifier
Survived	Survival status (0 = No, 1 = Yes)
Pclass	Passenger class (1, 2, 3)
Name	Passenger name
Sex	Passenger sex
Age	Passenger age
SibSp	Number of siblings or spouses aboard
Parch	Number of parents or children aboard
Ticket	Ticket number
Fare	Passenger ticket fare
Cabin	Cabin number
Embarked	Port of embarkation
---

🔍 **EDA Workflow**
The notebook follows a structured 10-step Exploratory Data Analysis workflow:
1. Load the Data
2. Understand the Dataset
3. Check Data Quality
4. Univariate Analysis
5. Bivariate Analysis
6. Multivariate Analysis
7. Target Analysis
8. Patterns and Anomalies
9. Preprocessing / Feature Decisions
10. Summarize EDA Findings
---

🛠️ **Tools and Technologies**
- Python – Programming language
- Pandas – Data manipulation and analysis
- Matplotlib – Data visualization
- Google Colab – Development environment
---

📈 **Key Findings**

**1. Dataset and Data Quality**
- The dataset contains 1,309 rows and 12 columns.
- No completely duplicated rows were found.
- Missing values are concentrated in four columns:
Column	Missing Values	Missing Percentage
Cabin	1,014	77.5%
Age	263	20.1%
Embarked	2	0.2%
Fare	1	0.1%
- No negative Age or Fare values were found.
- No invalid passenger-class values were identified.
- No invalid survival values were identified.

**2. Univariate Analysis**
- Average passenger age: approximately 29.88 years.
- Median passenger age: 28 years.
- Average fare: approximately 33.30.
- Median fare: approximately 14.45.
- Fare is strongly right-skewed, with skewness of approximately 4.37.
- Male passengers: 843.
- Female passengers: 466.
- Third-class passengers represent the largest passenger group, with 709 records.

**3. Bivariate Analysis**
Average Fare by Passenger Class
Passenger Class	Average Fare
1st Class	87.51
2nd Class	21.18
3rd Class	13.30
Survival Rate by Sex
Sex	Survival Rate
Female	82.6%
Male	12.9%
Survival Rate by Passenger Class
Passenger Class	Survival Rate
1st Class	57.6%
2nd Class	42.2%
3rd Class	26.9%

**4. Multivariate Analysis**
Combining passenger class, sex, and survival reveals additional patterns.
Passenger Group	Survival Rate
1st-Class Female	97.9%
2nd-Class Female	94.3%
3rd-Class Female	66.7%
Male passengers had considerably lower survival rates across all three passenger classes.

**5. Target Variable Analysis**
The target variable Survived has the following distribution:
Survival Outcome	Percentage
Did Not Survive (0)	62.3%
Survived (1)	37.7%
The target variable is somewhat imbalanced, which should be considered during future machine learning model evaluation.
---

💡 **Important Insights**
- Sex is strongly associated with passenger survival.
- Passenger class is an important factor associated with survival.
- First-class passengers paid considerably higher fares than second- and third-class passengers.
- Female passengers had significantly higher survival rates than male passengers.
- Fare contains extreme values, but these should not automatically be considered incorrect.
- Missing values in Cabin and Age require particular attention during preprocessing.
- Multivariate analysis provides a clearer understanding of survival patterns.
---

🧹 **Preprocessing Decisions**
Based on the EDA findings, the following decisions should be considered in the next stage:
Column	Recommendation
PassengerId	Evaluate removal as an identifier
Age	Handle missing values
Fare	Handle one missing value and investigate skewness
Cabin	Evaluate missing-data handling strategies
Embarked	Handle two missing values
Sex	Apply categorical encoding
Name	Evaluate removal or feature engineering
Ticket	Evaluate removal or feature engineering
Pclass	Retain as an important feature
SibSp and Parch	Evaluate their individual or combined usefulness

**Important:**

No data cleaning or preprocessing is performed in this notebook. These are recommendations for the next stage.
---

📝 **Overall Conclusion**
The Exploratory Data Analysis reveals that Sex and Passenger Class are strongly associated with survival outcomes in the Titanic dataset. Fare also shows considerable differences across passenger classes.

The dataset contains no completely duplicated rows or invalid values in the checks performed. However, missing values, particularly in Cabin and Age, require careful consideration before proceeding to machine learning.
---

**This analysis provides a foundation for the next stage of the project: Data Cleaning and Preprocessing.**
---

▶️ **How to Run the Notebook**
1. Clone or download this repository.
2. Open Exploratory_Data__Analysis_Notebook.ipynb using Google Colab or Jupyter Notebook.
3. Upload the Titanic dataset CSV file.
4. Update the dataset file path in the loading cell if necessary.
5. Run the notebook cells sequentially.
---

🚀 **Next Stage**
Data Cleaning & Preprocessing → Feature Engineering / Feature Selection → Train-Test Split → Model Training → Model Evaluation
