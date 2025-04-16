
---

### 📘 **`Understanding K-Means Clustering`**

```markdown
# Understanding K-Means Clustering

K-Means is a popular unsupervised machine learning algorithm used for partitioning data into K distinct, non-overlapping groups based on feature similarity.

---

## 🔢 Algorithm Steps

1. **Choose the number of clusters (K)**
2. **Randomly initialize K centroids**
3. **Assign each data point to the closest centroid**
4. **Recalculate centroids as the mean of assigned points**
5. **Repeat steps 3–4 until convergence (centroids don’t change)**

---

## 📐 Distance Metric

K-Means uses **Euclidean distance** to assign points to the nearest centroid. Scaling is necessary to prevent dominance by higher-magnitude features.

---

## ⚖️ Choosing K: Elbow Method

The Elbow Method plots the number of clusters (`K`) vs. total within-cluster sum of squares (inertia). The “elbow point” indicates the best `K`—where the improvement begins to diminish.

---

## 🧪 Practical Tips

- Normalize features using `StandardScaler`
- Use `init="k-means++"` for better centroid initialization
- Visualize clusters with PCA or t-SNE for interpretation
- Use libraries like Yellowbrick for quick evaluation and visualization

---

## 📚 Reference Links

- [Scikit-learn Clustering Docs](https://scikit-learn.org/stable/modules/clustering.html#k-means)
- [UCI Wholesale Customers Dataset](https://archive.ics.uci.edu/ml/datasets/wholesale+customers)

