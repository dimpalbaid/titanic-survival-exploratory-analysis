Titanic Data Analysis & Imputation Project - 

This notebook performs Exploratory Data Analysis (EDA) and data cleaning/imputation on the classic Titanic Dataset to uncover insights into passenger survival and prepare the dataset for predictive modeling.

📋 Table of Contents - 

Objective
Dataset Overview
Key Insights & Exploratory Data Analysis
Imputation Strategies
Final Cleaned Dataset

🎯 Objective - 
The goal of this project is to explore the demographics and travel details of the passengers on the Titanic, analyze how these factors correlate with survival rates, handle missing values effectively, and prepare a finalized dataset for machine learning models.

📊 Dataset Overview - 
Total Observations: 891 rows
Features: 12 original features (PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked).
Missing Values Identified:
Age: 177 missing values (handled via random sample imputation).
Cabin: 687 missing values (highly missing; dropped in the finalized DataFrame).
Embarked: 2 missing values.

📈 Key Insights & Exploratory Data Analysis - 
1. Age vs Survival
Younger passengers (particularly children) and young adults had different survival rates compared to older individuals.
Passengers within the age bracket of 18-25 experienced a notably lower rate of survival.
2. Socio-Economic Class (Pclass)
Passengers traveling in First Class (Pclass 1) were given significant preference during rescue operations, yielding the highest survival rate.
Third Class (Pclass 3) passengers had the lowest survival numbers and rate, representing the largest share of casualties.
3. Gender (Sex)
The number of surviving female passengers is almost double that of their male counterparts. Specifically, ~26.2% of the overall passengers who survived were female, compared to only ~12.2% who were male, demonstrating a clear 'women and children first' pattern.
4. Fare Distribution
Highly Right-Skewed: The vast majority of passengers paid cheap, economy-class ticket fares concentrated below 50.
Presence of Outliers: A few luxury first-class passengers paid extremely high premium fares extending past 200, with a maximum outlier exceeding 500.


🛠️ Imputation Strategies - 
Age Imputation via Random Sampling: To fill the 177 missing values in Age without distorting the natural variance of the population, we implemented a custom random sample imputation function.

Comparing the Kernel Density Estimate (KDE) plots between the original Age (Standard Deviation: ~14.53) and the imputed Age_random (Standard Deviation: ~14.56) demonstrates that this method successfully preserved the distribution curve shape perfectly.
Fare Imputation:

Any missing fare values were filled with the median fare of 14.45 to ensure stability against skewed outliers.


🧹 Final Cleaned Dataset - 
The final processed dataset is stored under the variable final_df.

Unnecessary columns with excessive missing data or those that were raw (such as Age, Cabin, and Age_null) have been dropped.
Key features kept for downstream tasks: PassengerId, Survived, Pclass, Name, Sex, SibSp, Parch, Ticket, Fare, Embarked, and Age_random.
