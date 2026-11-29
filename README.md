<div align="center">

# 🎬 Netflix-Style Intelligence: Unsupervised Catalogue Clustering

**Segmenting Netflix Movies & TV Shows from Numerical Metadata Using K-Means & Ward Hierarchical Clustering**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/technicalsantooutlook-ai/netflix-style-intelligence-group-movies-unsupervised-learning/blob/main/tv_groups_project_completed.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-K--Means%20%26%20Ward-F7931E?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Prep-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Project-Completed-2EA44F)

</div>

---

## 📌 Overview

Streaming catalogues contain thousands of titles that require structured, data-driven grouping for home-screen curation without relying on manual tagging or predefined genre labels. Built as part of **Construct Day**, this repository applies an end-to-end **unsupervised machine learning pipeline** to a public snapshot of the Netflix catalogue (`7,787` titles) to uncover natural segments across movies and TV shows.

### Core Objectives
* **Feature Engineering & Scaling:** Transform raw catalogue fields into clean numerical representations and eliminate scale bias using `StandardScaler`.
* **Centroid-Based Clustering (K-Means):** Evaluate inertia across $k = 1 \dots 8$ via the Elbow Method and profile $K = 5$ distinct TV show segments.
* **Hierarchical Validation (Ward Linkage):** Build a 40-show dendrogram (`linkage="ward"`) and run full-catalogue `AgglomerativeClustering` to cross-check cluster stability.
* **Feature Sensitivity & Editorial Limits:** Measure how adding production country counts (`n_countries`) reshapes group boundaries and define what catalogue metadata can—and cannot—tell a content team.

---

## 📂 Repository Structure

```text
netflix-style-intelligence-group-movies-unsupervised-learning/
├── tv_groups_project_completed.ipynb   # Main project: 5-segment clustering & analysis of 2,408 TV shows
├── movie_groups_student.ipynb          # Workshop walkthrough: clustering 5,000+ Netflix movies
├── netflix_titles.csv                  # Public Netflix catalogue dataset (7,787 titles)
├── .gitignore                          # Excludes virtual environments, checkpoints & temp files
└── README.md                           # Project documentation & verified results
```

---

## ⚙️ Methodology & Workflow

1. **Data Cleaning & Feature Engineering (`2,410` TV Shows → `2,408` Kept)**
   * Extracted numeric season counts (`seasons`, median `1.0`, max `16.0`).
   * Mapped age ratings onto an ordinal scale (`maturity`: `0` Kids → `1` Parental Guidance → `2` Teens → `3` Adults) and dropped `2` unrated shows.
   * Engineered `n_genres` (comma-separated tag count) and `n_countries` (comma-separated production country count, defaulting missing values to `1`).
   * Kept genre **tags** strictly hidden during clustering, using `"Kids' TV"` only afterward to validate group labels.
2. **Standardization (`StandardScaler`)**
   * Unscaled K-Means was dominated by `release_year` (`1965–2018`), producing skewed sizes `[1785, 518, 95, 10]`. Scaling every feature to mean `0` and standard deviation `1` gave all five features equal distance weight.
3. **Model Selection & Ensemble Cross-Check (`K = 5`, `random_state = 42`, `n_init = 10`)**
   * Selected $K = 5$ based on smooth elbow decay (`12,040` at $k=1$ down to `5,586` at $k=5$) paired with a domain sense check.
   * Cross-tabulated K-Means assignments against Ward Hierarchical Clustering (`last_join_height = 9.38` on the 40-show sample) to separate solid clusters from fuzzy boundaries.

---

## 📊 Key Results: TV Show Segments (`K = 5`)

| Group | Segment Name | Shows | Avg Seasons | Avg Year | Avg Maturity | Avg Genres | Avg Countries | `"Kids' TV"` Share |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | **Recent Multi-Genre Teen & Adult Series** | `1,060` | 1.3 | 2016.9 | 2.4 | 3.0 | 1.1 | 1.3% |
| **1** | **Recent Single-Country Adult/Niche Shows** | `603` | 1.5 | 2016.8 | 2.6 | 1.7 | 1.0 | 0.0% |
| **2** | **Kids & Family Short-Run Series** | `530` | 1.7 | 2016.0 | 0.3 | 1.6 | 1.1 | 66.4% |
| **3** | **Long-Running Established Series** | `149` | 6.5 | 2010.1 | 2.0 | 2.2 | 1.1 | 8.7% |
| **4** | **International Co-Productions** | `66` | 2.0 | 2013.9 | 1.2 | 2.0 | 3.5 | 51.5% |

### Highlights & Validation Insights
* **High Method Consensus:** Both K-Means and Ward clustering strongly agree on **Group 4 (International Co-Productions)** (`65 / 66` match) and **Group 0** (`1,042 / 1,060` match).
* **Fuzzy Boundaries:** **Group 2 (Kids & Family)** shows moderate overlap across methods (`414` in Ward Group 2, with `57` crossing into Ward Group 1 and `46` into Ward Group 0).
* **Impact of `n_countries`:** Removing `n_countries` shifts K-Means group sizes from `[1060, 603, 530, 149, 66]` to `[1080, 602, 536, 133, 57]`, proving that country count is the primary signal isolating international co-productions.
* **Editorial Takeaway:** Ideal for seeding initial browse rows (e.g., *Binge-Worthy Multi-Season Series* from Group 3), but cannot measure viewer engagement or watch time since the dataset reflects catalogue availability only.

---

## 🚀 Quick Start

### Run in Google Colab (Recommended)
Click the **Open in Colab** badge at the top of this page, upload `netflix_titles.csv` to the session storage panel, and select **Runtime → Run all**.

### Run Locally
```bash
git clone [https://github.com/technicalsantooutlook-ai/netflix-style-intelligence-group-movies-unsupervised-learning.git](https://github.com/technicalsantooutlook-ai/netflix-style-intelligence-group-movies-unsupervised-learning.git)
cd netflix-style-intelligence-group-movies-unsupervised-learning
pip install numpy pandas matplotlib scikit-learn scipy jupyter
jupyter notebook tv_groups_project_completed.ipynb
```

---

<div align="center">

Built by **Santosh Yadav** · Unsupervised Machine Learning Project

</div>