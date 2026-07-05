# Titanic Dataset – Exploratory Data Analysis (Week 1)

A beginner-friendly exploratory data analysis (EDA) of the classic [Titanic dataset](https://www.kaggle.com/c/titanic/data), covering data loading, cleaning, and visualization using Python, pandas, and seaborn.

## 📌 Overview

This notebook walks through the first steps of a typical data science workflow:

1. Load the raw Titanic passenger data
2. Inspect it for missing values and duplicates
3. Clean the data (impute missing values, drop unusable columns)
4. Summarize key statistics
5. Visualize distributions and relationships

Each code cell is paired with a markdown explanation describing what it does and what the output revealed.

## 📁 Files

| File | Description |
|---|---|
| `aiml_week1_annotated.ipynb` | Main Jupyter notebook with code, markdown explanations, and observations |
| `Titanic-Dataset.csv` | Raw dataset (not included — see [Dataset](#-dataset) below) |

## 📊 Dataset

The notebook expects a `Titanic-Dataset.csv` file in the same directory. This is the standard Titanic dataset containing the following columns:

- `PassengerId`, `Survived`, `Pclass`, `Name`, `Sex`, `Age`, `SibSp`, `Parch`, `Ticket`, `Fare`, `Cabin`, `Embarked`

You can download it from [Kaggle's Titanic competition page](https://www.kaggle.com/c/titanic/data).

## 🧹 Data Cleaning Steps

- **Missing `Age`** → filled with the median age
- **Missing `Embarked`** → filled with the most frequent value (mode)
- **`Cabin`** → dropped entirely (77% of values were missing)
- **Duplicates** → checked, none found

## 🔍 Key Findings

- Dataset contains **891 passengers** across **11 usable columns** after cleaning
- Average passenger age: **~29.4 years** (range 0.42–80)
- Fare distribution is **heavily right-skewed** (median ~14.45, max ~512)
- Gender split: **577 male / 314 female**
- Overall survival rate: **~38%** (342 survived, 549 did not)
- **Third class** had by far the most passengers

## 🛠️ Requirements

```
python >= 3.8
pandas
numpy
matplotlib
seaborn
jupyter
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## ▶️ How to Run

1. Clone this repository
2. Place `Titanic-Dataset.csv` in the project root
3. Launch Jupyter and open the notebook:

```bash
jupyter notebook aiml_week1_annotated.ipynb
```

4. Run all cells from top to bottom

## 📈 Next Steps

Possible extensions to this analysis:
- Break down survival rate by `Sex` and `Pclass`
- Engineer new features (e.g. family size from `SibSp` + `Parch`)
- Build a predictive model (logistic regression, decision tree, etc.) for `Survived`

## 📄 License

This project is for educational purposes as part of an AI/ML course (Week 1 assignment).
