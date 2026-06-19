# CodeAlpha Data Science Internship — Task 1: Iris Flower Classification

## 📌 Objective
Build a machine learning model that classifies Iris flowers (*Setosa*, *Versicolor*, *Virginica*) based on their sepal and petal measurements, and evaluate its accuracy on unseen test data.

## 📂 Dataset
`Iris.csv` — 150 samples, 4 numeric features (sepal length/width, petal length/width in cm) and a species label.

## 🛠 Tools & Libraries
- Python, Pandas, NumPy
- Matplotlib, Seaborn (visualization)
- Scikit-learn (model building & evaluation)

## 🔍 Approach
1. **Exploratory Data Analysis** — pairplots, correlation heatmap, and boxplots to understand feature distributions per species.
2. **Model Building** — trained and compared 5 classifiers: Logistic Regression, K-Nearest Neighbors, Decision Tree, SVM, and Random Forest.
3. **Evaluation** — accuracy score, 5-fold cross-validation, confusion matrix, and classification report on the held-out test set.
4. **Feature Importance** — identified which measurements matter most for classification.

## 📊 Key Results
- All models achieved **93–100% test accuracy** on this well-structured dataset.
- **Petal length and petal width** are the most discriminative features.
- *Setosa* is classified perfectly by every model; the rare misclassifications occur between *Versicolor* and *Virginica*, whose feature ranges overlap slightly.

## ▶️ How to Run
1. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`
2. Keep `Iris.csv` in the same folder as the notebook.
3. Open `Task1_Iris_Classification.ipynb` in Jupyter / VS Code / Google Colab and run all cells.

## 📁 Repo Contents
- `Task1_Iris_Classification.ipynb` — full analysis & model code with outputs
- `Iris.csv` — dataset
- `README.md` — this file

---
*Submitted as part of the CodeAlpha Data Science Internship.*
