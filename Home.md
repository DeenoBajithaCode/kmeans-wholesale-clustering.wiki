# 📘 Understanding K-Means Clustering

**K-Means** is a widely-used unsupervised machine learning algorithm for **partitioning data** into distinct groups (clusters) based on feature similarity.

It is simple, scalable, and effective for numerical data where you want to group similar observations together.

---

## 🔢 How the Algorithm Works

1. **Choose the number of clusters (K)**
2. **Initialize K centroids** randomly (or using smarter methods like `k-means++`)
3. **Assign each data point** to the nearest centroid using **Euclidean distance**
4. **Recalculate centroids** as the mean of all assigned points
5. **Repeat** steps 3–4 until centroids do not change (convergence)

---

## 📐 Distance Metric

K-Means uses **Euclidean distance** to assign points to their nearest centroid.

Because distance is sensitive to scale, it is crucial to **normalize or standardize features** before applying K-Means—especially when features vary in magnitude.

> Use `sklearn.preprocessing.StandardScaler` to standardize features.

---

## ⚖️ Choosing the Right K: Elbow Method

To determine the best number of clusters `K`, you can use the **Elbow Method**:

- Plot `K` vs. **inertia** (within-cluster sum of squares)
- Look for a point where the **decrease in inertia slows down sharply**
- This "elbow point" is typically the optimal K

You can also automate this with tools like **Yellowbrick’s `KElbowVisualizer`**.

---

## 🧪 Practical Tips for Better Clustering

- ✅ Scale your features before clustering
- ✅ Prefer `init='k-means++'` to avoid poor initialization
- ✅ Try dimensionality reduction (e.g., PCA or t-SNE) for visualizing clusters
- ✅ Don’t expect perfectly separated clusters—it works best when clusters are spherical and similar in size

---

## 🛠️ Libraries Involved

- `scikit-learn`: For KMeans and preprocessing
- `ydata-profiling`: For quick EDA
- `matplotlib`: To visualize the elbow curve
- `yellowbrick`: To automate K selection

---

## 📚 Further Reading

- 📘 [Scikit-learn – KMeans](https://scikit-learn.org/stable/modules/clustering.html#k-means)
- 📊 [UCI Wholesale Customers Dataset](https://archive.ics.uci.edu/ml/datasets/wholesale+customers)
- 🔍 [Wikipedia – K-Means Clustering](https://en.wikipedia.org/wiki/K-means_clustering)

---