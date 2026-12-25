# Silhouette Score from Scratch

Validation for **unsupervised learning**: the **silhouette score** and **K-Means** are implemented manually in **NumPy**, and the score is used to choose the number of clusters without any true labels.

## Notebook

[`Silhouette_Score_From_Scratch.ipynb`](Silhouette_Score_From_Scratch.ipynb) is saved with all of its outputs, so the results show directly on GitHub.

## Formula

For every point `i`:

- `a(i)`: mean distance to the other points in its own cluster
- `b(i)`: mean distance to the points of the nearest other cluster
- `s(i) = (b(i) − a(i)) / max(a(i), b(i))`

| Value | Meaning |
|-------|---------|
| Close to 1 | The point fits its cluster well |
| Close to 0 | The point lies between two clusters |
| Negative | The point is probably in the wrong cluster |

The silhouette score is the mean of `s(i)` over all points.

## Pipeline

1. **Dataset**: 100 synthetic 2D points generated with NumPy around 4 centers (fixed seed). No internet connection is needed.
2. **Preprocessing**: `StandardScaler`.
3. **Clustering**: K-Means for k = 2 to 8, with 20 random starts for each k.
4. **Validation**: silhouette value of every point and the mean score for each k.
5. **Visualization**: score against k, the final clusters, and silhouette diagrams.
6. **Sanity check**: comparison with scikit-learn's `silhouette_score` and `silhouette_samples`.

## Results

| k | Inertia | Silhouette Score |
|---|---------|------------------|
| 2 | 106.9778 | 0.4751 |
| 3 | 49.1369 | 0.5890 |
| **4** | 13.3432 | **0.7246** |
| 5 | 11.8104 | 0.6358 |
| 6 | 10.4959 | 0.5297 |
| 7 | 9.2032 | 0.4468 |
| 8 | 8.3366 | 0.4332 |

The highest score is at **k = 4**, which is the number of groups used to generate the data. The values match scikit-learn for every point.

## Requirements

```
numpy
matplotlib
scikit-learn
```

## How to Run

Open the notebook in Kaggle, Colab or Jupyter and choose **Run All**.
