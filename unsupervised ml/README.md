# Unsupervised Learning Assignment

Five scikit-learn datasets and five algorithms. Each dataset is clustered with two algorithms, and each algorithm is used twice.

The model does not see the class labels. Its prediction is the cluster assigned to each sample. Labels are used afterwards to score that partition (adjusted Rand index, normalised mutual information, and accuracy after matching clusters to classes).

| # | Dataset | Algorithm 1 | Algorithm 2 |
|---|---|---|---|
| 01 | Iris (`load_iris`) | K-Means | DBSCAN |
| 02 | Wine (`load_wine`) | Gaussian mixture | Spectral clustering |
| 03 | Breast Cancer (`load_breast_cancer`) | K-Means | Spectral clustering |
| 04 | Digits (`load_digits`) | Gaussian mixture | Agglomerative clustering |
| 05 | Two moons (`make_moons`) | DBSCAN | Agglomerative clustering |

Datasets 01–04 are measured datasets shipped with scikit-learn. Dataset 05 is generated with `make_moons`, because the two groups are crescents and that shape is what the comparison is about.

## Setup

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```
