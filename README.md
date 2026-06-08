# 🚢 Titanic - Exploratory Data Analysis (EDA)

Exploratory Data Analysis on the Titanic dataset to uncover key factors that influenced passenger survival.

---

## 📌 Objective

To analyze the Titanic dataset and understand how features like gender, passenger class, age, fare, and family size affected the chances of survival.

---

## 📂 Dataset

- **Source**: [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic/data)
- **File used**: `train.csv` (891 rows, 12 columns)

---

## 🔍 Topics Covered

- **Missing Value Handling**
  - Dropped `Cabin` column (>77% missing)
  - Filled `Age` with median
  - Filled `Embarked` with mode

- **Outlier Treatment**
  - Detected outliers in `Fare` using boxplot
  - Capped outliers using IQR method

- **Univariate Analysis**
  - Distribution of Age, Fare, Survived, Sex, Pclass

- **Bivariate Analysis**
  - Survival rate by Gender, Pclass, Age, Fare

- **Feature Engineering**
  - `FamilySize` = SibSp + Parch + 1
  - `Title` extracted from passenger names
  - `IsAlone` flag for solo travelers

- **Correlation Heatmap**
  - Identified Fare and Pclass as strong predictors of survival

---

## 📊 Key Findings

- Female passengers had a ~74% survival rate vs ~19% for males
- First-class passengers survived at a much higher rate than 2nd and 3rd class
- Passengers with small families (size 2–4) had better survival chances
- Higher fare strongly correlated with higher survival

---

## 🛠️ Libraries Used

| Library | Purpose |
|--------|---------|
| pandas | Data manipulation |
| numpy | Numerical operations |
| matplotlib | Plotting |
| seaborn | Statistical visualizations |

---

## 🚀 How to Run

1. Clone this repository
2. Make sure `train.csv` is in the same folder as the notebook
3. Open `Titanic_EDA.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab
4. Run all cells

---

## 👤 Author

**Surya**  
B.E. Student | Data Science & Machine Learning Enthusiast
