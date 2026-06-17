# Task 1: Iris Flower Classification

## 🎯 Objective
Classify iris flowers into 3 species (Setosa, Versicolor, Virginica) based on sepal and petal measurements.

## 📊 Dataset
- **150 samples**, 4 features, 3 classes
- **Features:** SepalLengthCm, SepalWidthCm, PetalLengthCm, PetalWidthCm
- **Target:** Species (Iris-setosa, Iris-versicolor, Iris-virginica)
- **Perfectly balanced** (50 samples per class)

## 🔬 Approach

| Step | Description |
|------|-------------|
| **Exploratory Data Analysis** | Pairplots, correlation heatmaps, box/violin plots by species |
| **Preprocessing** | Label encoding, train-test split (80/20), StandardScaler |
| **Models Tested** | Logistic Regression, KNN, Decision Tree, SVM, Random Forest |
| **Hyperparameter Tuning** | GridSearchCV for SVM (C, gamma, kernel) |

## 🏅 Best Model: SVM (RBF Kernel)
- **Test Accuracy:** 100%
- **Cross-Validation Accuracy:** 97.5%

## 💡 Key Findings
- **Petal measurements** are the most discriminative features
- **Setosa** is linearly separable from the other two species
- **Versicolor** and **Virginica** have some overlap in feature space
- Feature importance ranking: PetalLength > PetalWidth > SepalLength > SepalWidth

## 📁 Files
- `Iris.csv` - Dataset
- `iris_classification.ipynb` - Complete notebook with all code and visualizations

## ▶️ How to Run
```bash
jupyter notebook iris_classification.ipynb
```
