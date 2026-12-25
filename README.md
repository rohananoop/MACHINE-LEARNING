# Machine Learning Lab Experiments

Basic machine learning experiments in Python, one Jupyter notebook per experiment. They cover regression, classification, regularisation, support vector machines, neural networks and model comparison.

## Contents

| File | Experiment |
|---|---|
| `exp01a_simple_linear_regression.ipynb` | Simple Linear Regression (California Housing, scikit-learn) |
| `exp01b_normal_equation.ipynb` | Linear Regression using the Normal Equation (Student Scores) |
| `exp01c_gradient_descent.ipynb` | Gradient Descent vs Normal Equation (California Housing) |
| `exp02a_polynomial_regression.ipynb` | Polynomial Regression: From Scratch and Built-in (Auto MPG) |
| `exp02b_linear_vs_polynomial.ipynb` | Linear vs Polynomial Regression, Degree 2 and 3 (Auto MPG) |
| `exp03_knn_fashion_mnist.ipynb` | K-Nearest Neighbours (Fashion-MNIST) |
| `exp04_ridge_lasso.ipynb` | Linear, Ridge and Lasso Regression with GridSearchCV (Diabetes) |
| `exp05_naive_bayes.ipynb` | Multinomial vs Bernoulli Naive Bayes (20 Newsgroups) |
| `exp06_decision_tree.ipynb` | ID3-style Decision Tree for Customer Segmentation (Online Retail) |
| `exp07_logistic_regression_scaling.ipynb` | Logistic Regression With and Without Feature Scaling (Pima Indians Diabetes) |
| `exp08_mle_vs_map.ipynb` | Logistic Regression: MLE vs MAP with L1 and L2 (Breast Cancer) |
| `exp09_linear_svm_iris.ipynb` | Linear SVM: Setosa vs Non-setosa (Iris) |
| `exp10_svm_kernel_comparison.ipynb` | SVM Kernel Comparison (Fashion-MNIST) |
| `exp11_mlp_wine_quality.ipynb` | Neural Network (MLP) for Wine Quality Classification |
| `exp12_mlp_activation_functions.ipynb` | Comparison of Activation Functions (MNIST) |
| `exp13_mlp_hyperparameter_tuning.ipynb` | MLP Hyperparameter Comparison (Fashion-MNIST) |
| `exp14_logistic_regression_vs_decision_tree.ipynb` | Logistic Regression vs Decision Tree (Adult Income) |

## Requirements

Python 3 with Jupyter:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn notebook
```

## How to run

```bash
git clone <your-repository-url>
cd <your-repository-folder>
jupyter notebook
```

Open any notebook and run it on its own.

## Datasets

Four data files are **not included** and must be placed in the same folder as the notebooks:

- `students_score.csv` (columns `Hours`, `Scores`), for the Normal Equation experiment
- `online_retail.csv` (columns include `CustomerID`, `InvoiceNo`, `InvoiceDate`, `Quantity`, `UnitPrice`), for the Decision Tree experiment
- `iris.data` (the UCI Iris file, no header row), for the Linear SVM experiment
- `WineQT.csv`, for the Wine Quality experiment

The other datasets come from scikit-learn, seaborn, OpenML or a public GitHub URL. Several are downloaded on first use, so an internet connection is needed.
