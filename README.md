# Exploratory Data Analysis (EDA) on Titanic Dataset

## Project Overview
This project explores the famous **Titanic dataset** to understand the factors that influenced passenger survival during the Titanic disaster.  
The goal of this EDA is to uncover insights using statistical analysis and visualizations.

---

## Dataset Description
The dataset contains information about **891 passengers**, including:

| Column | Description |
|--------|-------------|
| PassengerId | Unique ID |
| Survived | Survival (0 = No, 1 = Yes) |
| Pclass | Ticket class (1, 2, 3) |
| Name | Passenger name |
| Sex | Gender |
| Age | Age |
| SibSp | # of siblings / spouses aboard |
| Parch | # of parents / children aboard |
| Ticket | Ticket number |
| Fare | Ticket price |
| Cabin | Cabin number |
| Embarked | Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton) |

---

## Objectives of EDA
- Handle missing values  
- Understand distributions & relationships between features  
- Identify possible survival patterns  
- Extract insights that may help modelling later  

---

## Key Insights (Replace these with your findings if needed)
- Females had a significantly higher survival rate than males.
- Passengers in **1st class** survived more compared to 2nd and 3rd.
- Younger passengers (especially children) had a better chance of survival.
- Passengers who boarded from **Cherbourg (C)** had a higher survival proportion.
- Fare and survival show a positive correlation.

---

## Data Cleaning Steps
- Handled missing **Age** values using mean/median/interpolation.
- Filled missing **Embarked** values with the most frequent value (`S`).
- Converted categorical variables (`Sex`, `Embarked`, etc.) using `get_dummies`.
- Removed or ignored irrelevant columns like `PassengerId`, `Ticket`, and `Cabin` (optional).

---

## Visualizations Used
- Countplots for categorical variables (Sex, Pclass, Survived)
- Histograms / KDE plots for numerical columns (Age, Fare)
- Heatmap showing correlations
- Survival comparison plots (e.g., Pclass vs Survival, Sex vs Survival)

---

## Technologies Used
| Tool | Purpose |
|------|---------|
| Python | Programming |
| Pandas | Data analysis |
| NumPy | Numerical operations |
| Matplotlib & Seaborn | Visualizations |
| Jupyter Notebook | Interactive interface |

---