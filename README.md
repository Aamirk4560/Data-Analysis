# 🛍️ Customer Segmentation with K-Means: Marketing Campaign Analysis

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Clustering-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

An end-to-end analysis that turns raw marketing campaign data into **customer segments** a marketing team can act on. The notebook covers data cleaning, feature engineering, outlier handling, EDA, dimensionality reduction with **PCA**, and **K-Means clustering**. It then profiles each segment by income and spending.

📄 **Read the results without running anything:** [`Data Preprocessing and K-Mean Clustering.pdf`](Data%20Preprocessing%20and%20K-Mean%20Clustering.pdf)

---

## 💼 Business Question

> *Which groups of customers behave alike, and how should marketing target each group?*

Segmenting customers by demographics and purchasing behavior helps a business personalise campaigns, focus spend on high-value customers, and design offers for price-sensitive groups.

---

## 📂 Dataset

A customer marketing dataset (tab-separated, `marketing_campaign.csv`) with demographic, purchasing and campaign-response attributes:

| Group | Columns |
|---|---|
| Demographics | `Year_Birth`, `Education`, `Marital_Status`, `Income`, `Kidhome`, `Teenhome` |
| Customer history | `Dt_Customer` (join date), `Recency` (days since last purchase), `Complain` |
| Spending | `MntWines`, `MntFruits`, `MntMeatProducts`, `MntFishProducts`, `MntSweetProducts`, `MntGoldProds` |
| Purchase channels | Web, catalog, store and deal purchases |
| Campaign response | `AcceptedCmp1`–`AcceptedCmp5`, `Response` |

> The notebook reads the file from a local path. Download the dataset, place it next to the notebook, and update the `read_csv` path.

---

## 🔬 Workflow

```
Raw data ─► Cleaning ─► Feature engineering ─► Outlier removal ─► EDA
         ─► Encoding + StandardScaler ─► PCA (4 components)
         ─► Elbow method ─► K-Means (k = 5) ─► Segment profiling
```

1. **Data cleaning:** handle missing `Income` values, fix data types, and parse customer join dates.
2. **Feature engineering:** create `Age`, relationship status (living alone vs. with a partner), number of children, **total purchases** and **total spend**.
3. **Outlier handling:** remove unrealistic ages and extreme incomes.
4. **EDA:** distributions, correlation heatmap, and spending vs. income visualisations.
5. **Preprocessing:** label-encode categorical variables and standardise numeric features.
6. **Dimensionality reduction:** PCA down to 4 components.
7. **Clustering:** choose *k* with the **elbow method** (Yellowbrick `KElbowVisualizer`), then fit **K-Means with 5 clusters**.
8. **Segment profiling:** compare income, spending and purchase behaviour across clusters to describe each customer group.

---

## 📊 What the Analysis Delivers

* **Five customer segments**, each with a distinct income and spending profile.
* A view of which segments are **high-income, high-spend** customers worth retaining, and which are **price-sensitive** and respond to deals.
* Visual profiles a marketing team can use to tailor campaigns.

---

## 🚀 How to Run

```bash
git clone https://github.com/Aamirk4560/Data-Analysis.git
cd Data-Analysis
pip install -r requirements.txt
jupyter notebook "Data Preprocessing and K-Mean Clustering.ipynb"
```

---

## 🛠️ Tech Stack

Python · Pandas · NumPy · Matplotlib · Seaborn · scikit-learn (StandardScaler, PCA, K-Means) · Yellowbrick · Jupyter

---

## 🔭 Possible Extensions

* Validate the number of clusters with **silhouette** and Davies-Bouldin scores.
* Compare with hierarchical clustering and Gaussian Mixture Models.
* Build a Power BI dashboard of segment KPIs for marketing stakeholders.

---

## 👨‍💻 Author

**Aamir Ali**, Data Analyst & Data Engineer · MS Data Science (NED University)
[GitHub](https://github.com/Aamirk4560) · [LinkedIn](https://www.linkedin.com/in/aamir-ali-4275a21a3/)
