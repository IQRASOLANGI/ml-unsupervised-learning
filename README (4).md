# 🤖 ML Fundamentals: Unsupervised Learning Projects

> Hands-on labs covering **Customer Segmentation** with K-Means clustering and **Dimensionality Reduction** with PCA — built for learners applying real-world machine learning techniques.

---

## 📁 Projects Overview

### 1. 🛒 Customer Segmentation Lab
**File:** `Lab_Customer_Segmentation_Project_Updated.ipynb`

An end-to-end unsupervised learning project that segments 200 mall customers into behavioral groups using **K-Means clustering** and **PCA visualization**.

**What you'll do:**
- Load and explore customer data (Age, Annual Income, Spending Score)
- Clean and preprocess data with `StandardScaler`
- Find the optimal number of clusters using the **Elbow Method** and **Silhouette Score**
- Apply **K-Means clustering** to identify distinct customer segments
- Visualize clusters in 2D using PCA
- Derive actionable **business recommendations** per segment

**Key Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

---

### 2. 📉 PCA Workshop — Simplify Datasets
**File:** `Workshop_PCA_Simplify_Datasets_Completed.ipynb`

A guided workshop using the classic **Iris dataset** to demonstrate how PCA reduces high-dimensional data to 2D while preserving most of the information.

**What you'll learn:**
- Why and when to use **Principal Component Analysis (PCA)**
- How to scale data correctly before applying PCA
- How to interpret **explained variance ratios**
- How to reduce 4 features to 2 and retain ~95% of the information
- How to visualize multi-class data clearly after dimensionality reduction

**Key Libraries:** `pandas`, `numpy`, `matplotlib`, `scikit-learn`

---

## 🚀 Getting Started

### Prerequisites
Make sure you have Python 3.8+ and the following packages installed:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Running the Notebooks

```bash
# Clone the repository
git clone https://github.com/your-username/ml-unsupervised-learning.git
cd ml-unsupervised-learning

# Launch Jupyter
jupyter notebook
```

Then open either notebook and run cells with **Shift + Enter**.

---

## 📂 Repository Structure

```
ml-unsupervised-learning/
│
├── Lab_Customer_Segmentation_Project_Updated.ipynb
├── Workshop_PCA_Simplify_Datasets_Completed.ipynb
└── README.md
```

---

## 🧠 Concepts Covered

| Concept | Project |
|---|---|
| K-Means Clustering | Customer Segmentation |
| Elbow Method | Customer Segmentation |
| Silhouette Score | Customer Segmentation |
| Principal Component Analysis | PCA Workshop |
| Feature Scaling (StandardScaler) | Both |
| Explained Variance | PCA Workshop |
| Data Visualization | Both |

---

## 🌍 Real-World Inspiration

These projects simulate workflows used by companies like **Amazon**, **Netflix**, **Spotify**, and banks to understand customer behavior and personalize experiences.

---

## 📄 License

This project is intended for educational purposes. Feel free to fork and adapt for your own learning.
