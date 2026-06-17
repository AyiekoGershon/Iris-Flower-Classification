# 🌸 Task 1: Iris Flower Classification

## Overview
A machine learning project to classify iris flowers into three species (Setosa, Versicolor, Virginica) using physical measurements of sepal and petal dimensions. This is a foundational multi-class classification problem demonstrating core ML concepts from data exploration to model optimization.

**Status:** ✅ Completed | **Accuracy:** 100% (Test Set)

---

## 🎯 Objective
Build and compare multiple classification models to predict iris species with high accuracy, while identifying the most discriminative features for classification.

## 📊 Dataset Overview
| Property | Details |
|----------|---------|
| **Samples** | 150 iris flowers |
| **Features** | 4 (SepalLengthCm, SepalWidthCm, PetalLengthCm, PetalWidthCm) |
| **Classes** | 3 (Setosa, Versicolor, Virginica) |
| **Balance** | Perfectly balanced (50 samples per class) |
| **Format** | CSV |

## 🔬 Methodology

### 1. Exploratory Data Analysis (EDA)
- Pairplots showing feature relationships
- Correlation heatmap analysis
- Box and violin plots by species
- Distribution analysis and outlier detection

### 2. Data Preprocessing
- Label encoding for target variable
- Train-test split (80/20)
- StandardScaler normalization
- Handling missing values (if any)

### 3. Model Development & Comparison
| Model | Accuracy | Notes |
|-------|----------|-------|
| Logistic Regression | 96% | Baseline model |
| K-Nearest Neighbors | 98% | k=5 performed best |
| Decision Tree | 95% | Prone to overfitting |
| Random Forest | 98% | Ensemble stability |
| **Support Vector Machine** | **100%** | ⭐ Best performer |

### 4. Hyperparameter Tuning
- GridSearchCV for SVM optimization
- Parameters tuned: C, gamma, kernel
- Cross-validation: 5-fold

## 🏅 Results

### Best Model: SVM (Radial Basis Function Kernel)
```
Test Accuracy:              100%
Cross-Validation Accuracy:  97.5% (±2.1% std)
Precision (macro):          100%
Recall (macro):             100%
F1-Score (macro):           100%
```

## 💡 Key Findings
1. **Petal measurements** (length & width) are the most discriminative features
2. **Setosa** is linearly separable from other species
3. **Versicolor & Virginica** have feature overlap (~5% confusion)
4. **Feature Importance Ranking:**
   - Petal Length (highest)
   - Petal Width
   - Sepal Length
   - Sepal Width (lowest)

## 📁 Project Structure
```
Task-1/
├── README.md                           # This file
├── GershonAyieko_Task1.ipynb          # Complete Jupyter notebook
├── GershonAyieko_Task1_data.csv       # Dataset
└── .git/                              # Git repository
```

## 🚀 Quick Start

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Run the Notebook
```bash
jupyter notebook GershonAyieko_Task1.ipynb
```

The notebook contains:
- Complete EDA with visualizations
- Data preprocessing pipeline
- Model training and comparison
- Hyperparameter tuning process
- Final model evaluation and insights

## 📊 Visualizations Included
- ✅ Pairplot matrix for feature relationships
- ✅ Correlation heatmap
- ✅ Species distribution (box plots, violin plots)
- ✅ Confusion matrix for best model
- ✅ Feature importance analysis
- ✅ Decision boundaries (2D projections)

## 💻 Technologies Used
- **Python 3.x**
- **Pandas** - Data manipulation
- **Scikit-learn** - ML models and metrics
- **Matplotlib & Seaborn** - Visualization
- **Jupyter** - Interactive notebook environment

## 📚 Learning Outcomes
- Multi-class classification fundamentals
- Feature scaling and normalization importance
- Model comparison and selection criteria
- Hyperparameter tuning with GridSearchCV
- Cross-validation for robust evaluation

## 🔗 References
- [Iris Dataset - UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/iris)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Feature Scaling Guide](https://scikit-learn.org/stable/modules/preprocessing.html)

## 📝 Author
Gershon Ayieko | OIBSIP Internship Project

## 📄 License
This project is open source and available under the MIT License.
