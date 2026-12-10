# Unsupervised Learning

Five scikit-learn datasets and five algorithms. Each dataset is clustered with two algorithms, and each algorithm is used twice.

Each notebook follows the clustering sample: scale the measurements, fit the model, plot the true groups beside the clusters, print a classification report, relabel the clusters so the ids line up with the classes, then print the report again and the confusion matrix.

| # | Dataset | Algorithm 1 | Algorithm 2 |
|---|---|---|---|
| 01 | Iris (`load_iris`) | K-Means | DBSCAN |
| 02 | Wine (`load_wine`) | Gaussian mixture | Spectral clustering |
| 03 | Breast Cancer (`load_breast_cancer`) | K-Means | Spectral clustering |
| 04 | Digits (`load_digits`) | Gaussian mixture | Agglomerative clustering |
| 05 | Two moons (`make_moons`) | DBSCAN | Agglomerative clustering |

## Setup

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```
