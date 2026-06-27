# SCT_ML_2
# 🛍️ Customer Segmentation using K-Means Clustering — SkillCraft Task 2

## 📌 Overview
This project applies **K-Means Clustering** to segment mall customers into distinct groups based on their **Annual Income** and **Spending Score**. The goal is to help a retail store better understand its customers and create targeted marketing strategies for each group.

---

## 📂 Dataset
- **Source:** [Kaggle — Mall Customer Segmentation Data](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
- **File:** `Mall_Customers.csv`
- **Size:** 200 customers × 5 columns
- **No missing values**

### Columns:
| Column | Description |
|--------|-------------|
| CustomerID | Unique ID for each customer |
| Gender | Male or Female |
| Age | Age of the customer |
| Annual Income (k$) | Annual income in thousands of dollars |
| Spending Score (1-100) | Score assigned by the mall based on spending behavior |

---

## 🛠️ Tools & Technologies
- **Language:** Python 3.11
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Environment:** Jupyter Notebook (VS Code)
- **Algorithm:** K-Means Clustering

---

## 🔄 Process

### Step 1 — Import Libraries
Loaded all required Python libraries for data analysis, visualization and machine learning.

### Step 2 — Load Dataset
Loaded `Mall_Customers.csv` into a Pandas dataframe and explored its structure.

### Step 3 — Exploratory Data Analysis (EDA)
- Checked for missing values (none found ✅)
- Plotted gender distribution using a pie chart
- Visualized distributions of Age, Annual Income, and Spending Score
- Plotted Annual Income vs Spending Score to spot natural groupings

### Step 4 — Feature Selection
Selected **Annual Income** and **Spending Score** as the two features for clustering since they best represent customer purchasing behavior.

### Step 5 — Elbow Method
Used the **Elbow Method** to find the optimal number of clusters by plotting inertia values for K = 1 to 10. The graph clearly showed an elbow at **K = 5**.

### Step 6 — Train K-Means Model
Trained the K-Means algorithm with **K = 5 clusters** and assigned cluster labels to each customer.

### Step 7 — Visualization
Created multiple charts to visualize the clusters:
- Colored scatter plot of all 5 clusters with centroids
- Labeled cluster chart with customer group names
- Bar chart of customer count per cluster
- Box plots of age distribution across clusters
- Gender breakdown per cluster

### Step 8 — Interpretation
Analyzed each cluster and derived business insights for targeted marketing.

---

## 📊 Results — The 5 Customer Segments

| Cluster | Customer Type | Avg Income | Avg Spending | Count | Business Strategy |
|---------|--------------|------------|--------------|-------|-------------------|
| 0 | Low Income, Low Spenders | Low | Low | ~40 | Discount offers & budget deals |
| 1 | High Income, High Spenders | High | High | ~35 | Premium products & loyalty rewards |
| 2 | Medium Income, Medium Spenders | Medium | Medium | ~50 | Moderate promotions |
| 3 | High Income, Low Spenders | High | Low | ~40 | Highlight value & quality |
| 4 | Low Income, High Spenders | Low | High | ~35 | Limited-time flash sales |

> 🏆 **Cluster 1 (High Income, High Spenders)** are the most valuable customers — they should receive premium treatment and exclusive offers.

---

## 📁 Files

| File | Description |
|------|-------------|
| `customer_segmentation.ipynb` | Complete Jupyter Notebook with all steps, code and charts |
| `Mall_Customers.csv` | Original dataset |
| `customer_segments.csv` | Output file with cluster labels added to each customer |

---

## 📈 Charts Generated

- 🥧 Gender distribution pie chart
- 📊 Distribution histograms (Age, Income, Spending Score)
- 🔵 Annual Income vs Spending Score scatter plot
- 📉 Elbow curve (K=1 to K=10)
- 🎨 K-Means cluster visualization with centroids
- 🏷️ Labeled cluster chart with group names
- 📊 Customer count per cluster bar chart
- 📦 Age distribution box plots per cluster
- 👥 Gender breakdown per cluster

---

## Author
Sk Arafath

---

⭐ If you found this helpful, feel free to star this repository!
