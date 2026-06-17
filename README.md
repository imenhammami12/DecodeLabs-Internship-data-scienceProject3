# 🧠 Data Science Project 3 — Customer Segmentation
### DecodeLabs Industrial Training Kit | Batch 2026

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Scikit-Learn](https://img.shields.io/badge/ScikitLearn-1.0-orange)
![KMeans](https://img.shields.io/badge/KMeans-Clustering-purple)
![PCA](https://img.shields.io/badge/PCA-Dimensionality%20Reduction-teal)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Project Overview
This project is part of the **DecodeLabs Data Science Internship 2026**.  
The goal is to build a **Customer Segmentation Pipeline** using Unsupervised Learning  
to group 1,189 customers into meaningful behavioral personas — with zero labels.

> 💡 A number means nothing. A persona drives decisions.  
> Raw clusters become actionable marketing strategies.

---

## 🎯 Objectives
- Engineer 10 behavioral features from order-level data
- Normalize with **StandardScaler** (critical for distance-based algorithms)
- Compress 10 dimensions → 8 Principal Components with **PCA** (97% variance retained)
- Mathematically prove optimal K using **Elbow Method + Silhouette Score**
- Apply **K-Means Clustering** (K=3, proven optimal by both methods)
- Translate raw clusters into **actionable business personas**

---

## 🛠️ Tech Stack
| Tool | Purpose |
|------|---------|
| Python 3.10 | Core language |
| Pandas / NumPy | Data manipulation & feature engineering |
| Scikit-Learn | StandardScaler, PCA, KMeans, Silhouette |
| Matplotlib / Seaborn | Visualizations (2D, 3D, heatmaps) |
| Jupyter Notebook | Development environment |

---

## 🗺️ Pipeline Architecture (IPO Model)
Raw Data → Feature Engineering → StandardScaler (SCALE)

↓

PCA — 10D → 8D (COMPRESS)

↓

Elbow + Silhouette → Prove K=3 (PROVE)

↓

K-Means Clustering (CLUSTER)

↓

Business Personas (TRANSLATE)

### ✅ Key Rules Followed
- **StandardScaler BEFORE PCA** — K-Means is distance-based, scale is critical
- **95% variance rule** — keep components until Σ(EVR) ≥ 0.95
- **Two-gatekeeper K selection** — Elbow Method AND Silhouette Score must agree
- **TRANSLATE step mandatory** — clusters must become business personas

---

## 📁 Project Structure
Project3_CustomerSegmentation/

├── data/

│   └── raw/                        # Original dataset

├── notebooks/

│   └── project3_segmentation.ipynb # Main notebook

├── outputs/

│   ├── customer_segments.csv       # All customers with cluster + persona

│   └── cluster_profiles.csv        # Feature means per cluster

├── screenshots/                    # All visualizations

└── README.md

---

## 📊 Results

### Step 3 — PCA
| | Value |
|--|--|
| Original Features | 10 |
| Principal Components kept | 8 |
| Variance Retained | **97.01%** |

### Step 4 — Optimal K
| K | Silhouette Score |
|---|-----------------|
| 2 | 0.2043 |
| **3** | **0.2141 ✅ Best** |
| 4 | 0.1483 |
| 5 | 0.1677 |

> Both Elbow Method and Silhouette Score agree: **K = 3**

### Step 5 — Clusters
| Cluster | Customers | % of Total |
|---------|-----------|------------|
| Cluster 0 | 703 | 59.1% |
| Cluster 1 | 475 | 39.9% |
| Cluster 2 | 11 | 0.9% |

---

## 🎭 Business Personas

### 💰 Cluster 0 — The Budget-Conscious Single Buyers (59.1%)
- **Avg Spend:** \$541 | **Orders:** 1 | **Return Rate:** 43.1%
- One-time, cautious buyers. High coupon usage (73.5%).
- **Action:** First-purchase incentives, trust-building content, clear return policies.

### ⭐ Cluster 1 — The High-Value Big-Basket Shoppers (39.9%)
- **Avg Spend:** \$1,820 | **Avg Items:** 4.2 | **Return Rate:** 39.6%
- Decisive, high-spend buyers with large carts. Your top revenue drivers.
- **Action:** VIP loyalty perks, exclusive early access, premium bundle deals.

### 🏆 Cluster 2 — The Loyal Repeat Customers (0.9%)
- **Orders:** 2 avg | **Return Rate:** 27.3% (lowest of all segments)
- Small but precious — most trustworthy and loyal customers.
- **Action:** Referral program, VIP retention strategy, study their behavior to replicate.

---

## 📸 Screenshots

### Feature Distributions
![Features](screenshots/01_feature_distributions.png)

### StandardScaler Effect
![Scaling](screenshots/02_scaling_effect.png)

### PCA Explained Variance
![PCA](screenshots/03_pca_variance.png)

### PCA 2D Projection
![PCA 2D](screenshots/03_pca_2d_projection.png)

### Optimal K — Elbow + Silhouette
![Optimal K](screenshots/04_optimal_k.png)

### K-Means 2D Clustering
![KMeans 2D](screenshots/05_kmeans_2d.png)

### K-Means 3D Clustering
![KMeans 3D](screenshots/05_kmeans_3d.png)

### Business Persona Profiles
![Personas](screenshots/06_persona_profiles.png)

### Final Segmentation Map
![Map](screenshots/06_final_persona_map.png)

---

## ✅ Key Learnings
- Why StandardScaler is non-negotiable before distance-based algorithms
- How PCA compresses dimensions while retaining behavioral signal
- Why one K-selection method is never enough — always use two gatekeepers
- How K-Means converges mathematically (WCSS minimization)
- Why the TRANSLATE step is the most business-critical step in the pipeline

---

## 👩‍💻 Author
**Imen Hammami**  
Data Science Intern @ DecodeLabs 2026  
🔗 [Portfolio](https://imenhammami.netlify.app/)  
🔗 [LinkedIn](https://www.linkedin.com/in/hammamiimen)  

