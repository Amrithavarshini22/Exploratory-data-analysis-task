Task 5: Exploratory Data Analysis (EDA) - Titanic Dataset

Data Analyst Internship (Elevate Labs)

Objective

Extract insights from the Titanic passenger dataset using visual and statistical exploration, and find patterns, trends and anomalies.

Dataset

Titanic training set: 891 passengers, 12 columns. Target variable: Survived. Source: https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Statsmodels (VIF), Jupyter Notebook

What I Did
Inspected the data with .info(), .describe() and .value_counts()
Handled missing values (Age filled by class and sex median, Embarked by mode, Cabin converted to HasCabin and Deck)
Created new features: FamilySize, IsAlone, Title, AgeGroup
Univariate analysis: histograms and countplots
Outliers and skewness: boxplots, IQR rule, log transform of Fare
Bivariate analysis: survival rate by sex, class, port, family size and age
Multivariate analysis: sex x class survival heatmap
Correlation heatmap, sns.pairplot() and VIF check for multicollinearity
Key Findings
About 38% of passengers survived.
Sex was the strongest factor: about 74% of women survived vs about 19% of men.
Survival fell with class: about 63% (1st), 47% (2nd), 24% (3rd).
Women in 1st and 2nd class survived at over 90%; 3rd class men had the lowest survival.
Small families (2-4 members) did better than solo travellers or large families.
Fare is heavily right-skewed; a log transform reduces the skew.
No serious multicollinearity among the numeric features (VIF < 5).
