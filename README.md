# Customer Segmentation using K-Means and Gaussian Mixture Models (GMM)

## Overview

This project demonstrates the application of two popular clustering techniques: **K-Means Clustering** and **Gaussian Mixture Models (GMM)**. The objective is to group similar data points based on their characteristics and compare the clustering results produced by both algorithms.

The dataset contains information about individuals' **Height** and **Weight**, and clustering is performed to identify natural groupings within the data.

---

## Problem Statement

Given a dataset containing:

- Height
- Weight

The goal is to:

1. Identify hidden patterns in the data.
2. Group similar observations into clusters.
3. Compare the performance and results of:
   - K-Means Clustering
   - Gaussian Mixture Models (GMM)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Algorithms Implemented

### 1. K-Means Clustering

K-Means is an unsupervised machine learning algorithm that partitions data into a predefined number of clusters by minimizing the distance between data points and their cluster centroids.

**Steps:**
1. Select the number of clusters (K).
2. Initialize cluster centroids.
3. Assign data points to the nearest centroid.
4. Update centroids.
5. Repeat until convergence.

---

### 2. Gaussian Mixture Model (GMM)

Gaussian Mixture Models assume that the data is generated from a mixture of several Gaussian distributions. Unlike K-Means, GMM provides probabilistic cluster assignments and can model clusters with different shapes and sizes.

**Advantages of GMM:**
- Soft clustering (probability-based assignment)
- Handles overlapping clusters
- More flexible than K-Means

---

## Project Workflow

### Data Preparation

- Load the dataset using Pandas.
- Visualize Height vs Weight using scatter plots.

### K-Means Clustering

- Train a K-Means model with 4 clusters.
- Predict cluster labels.
- Visualize clustered data using different colors.

### Gaussian Mixture Model

- Train a GMM model with 4 components.
- Predict cluster labels.
- Visualize clustered data.
- Compare with K-Means results.

---

## Data Visualization

The project includes scatter plots to:

- Explore the original dataset
- Visualize K-Means clusters
- Visualize GMM clusters

Different colors represent different clusters identified by each algorithm.

---

## Learning Outcomes

Through this project, I learned:

- Fundamentals of Unsupervised Learning
- Cluster Analysis Techniques
- K-Means Clustering
- Gaussian Mixture Models (GMM)
- Data Visualization using Matplotlib
- Comparison of Hard and Soft Clustering Approaches
- Customer/Data Segmentation Concepts

---


## Results

The project generates:

- Cluster assignments using K-Means
- Cluster assignments using GMM
- Visual comparison of clustering results
- Insights into how different clustering techniques identify patterns within the data

---

## Future Enhancements

- Determine the optimal number of clusters using the Elbow Method
- Evaluate clusters using Silhouette Score
- Apply clustering on larger real-world datasets
- Compare additional clustering techniques such as:
  - Hierarchical Clustering
  - DBSCAN
  - Mean Shift


M.Sc. Big Data Analytics  
Aspiring Data Analyst and Machine Learning Professional
