# Supervised Learning Assignment

Five scikit-learn datasets and five algorithms. Each dataset is tested with two algorithms, and each algorithm is used twice.

| # | Dataset | Algorithm 1 | Algorithm 2 |
|---|---|---|---|
| 01 | Breast Cancer (`load_breast_cancer`) | Logistic Regression | Gaussian Naive Bayes |
| 02 | Wine (`load_wine`) | K-Nearest Neighbors | Random Forest |
| 03 | Digits (`load_digits`) | Logistic Regression | K-Nearest Neighbors |
| 04 | Forest Cover Type (`fetch_covtype`) | Random Forest | Gradient Boosting |
| 05 | KDD Cup 99 network intrusion (`fetch_kddcup99`) | Gaussian Naive Bayes | Gradient Boosting |

Each model is evaluated with a classification report and a confusion matrix on a held-out 20% test set.

## Setup

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Datasets 04 and 05 are downloaded the first time they run (about 13 MB together).
