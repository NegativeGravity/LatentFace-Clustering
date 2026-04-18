# Unsupervised Learning on Olivetti Faces

## 📌 Overview
This repository explores advanced unsupervised learning techniques applied to the **Olivetti Faces dataset**. The project focuses on bridging the gap between high-dimensional image data and meaningful latent representations using dimensionality reduction and various clustering algorithms.

The goal is to automatically group facial images based on structural similarities without using any prior labels, evaluating the performance through both statistical metrics and visual inspection.

## ✨ Key Features
* **Dimensionality Reduction:** Implementation of **Principal Component Analysis (PCA)** to reduce noise and extract the most significant facial features (Eigenfaces).
* **Advanced Clustering:** Comparative analysis between:
    * **K-Means Clustering:** Centroid-based partitioning.
    * **Gaussian Mixture Models (GMM):** Probabilistic clustering using Expectation-Maximization.
* **Optimal K Selection:** Utilization of **Silhouette Analysis** and the **Elbow Method** to determine the natural number of clusters.
* **Performance Evaluation:** Quantitative assessment using **Adjusted Rand Index (ARI)** and Silhouette scores.
* **Visual Interpretation:** Custom plotting functions to visualize cluster centers and group-wise facial distributions.

## 🛠 Tech Stack
* **Language:** Python
* **Core Libraries:** `NumPy`, `Scikit-learn`
* **Visualization:** `Matplotlib`, `Seaborn`
* **Dataset:** `sklearn.datasets.fetch_olivetti_faces`

## 📊 Methodology
1.  **Preprocessing:** Normalizing pixel intensities using `MinMaxScaler`.
2.  **Feature Extraction:** Applying PCA to capture 95% of variance, significantly reducing the feature space while preserving essential facial structures.
3.  **Modeling:** * Executing K-Means for hard assignments.
    * Applying GMM for soft clustering to handle overlapping distributions.
4.  **Validation:** Measuring cluster cohesion and separation to ensure biological/structural relevance.

## 🚀 Installation & Usage
1. Clone the repository:
   ```bash
   git clone [https://github.com/NegativeGravity/FaceCluster-Insights.git](https://github.com/NegativeGravity/FaceCluster-Insights.git)
