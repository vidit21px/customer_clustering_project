# 🛒 SmartCart Customer Clustering Project

This project performs **customer segmentation using Machine Learning clustering techniques** to identify different customer groups based on purchasing behavior and spending patterns.

The project applies **data preprocessing, feature scaling, dimensionality reduction (PCA), and clustering algorithms** to analyze customer data and generate meaningful business insights.

---

## 📌 Project Overview

Customer segmentation helps businesses:

- Understand customer behavior
- Identify high-value customers
- Improve marketing strategies
- Personalize recommendations
- Increase customer retention

In this project, customer data is analyzed and grouped into clusters using **unsupervised machine learning** techniques.

---

## 🚀 Features

✅ Data preprocessing and cleaning  
✅ Feature encoding and scaling  
✅ Exploratory Data Analysis (EDA) & visualization  
✅ Dimensionality reduction using **PCA**  
✅ **KMeans Clustering**  
✅ **Agglomerative Clustering**  
✅ Elbow Method for optimal cluster selection  
✅ Silhouette Score evaluation  
✅ 2D and 3D cluster visualization  
✅ Customer cluster analysis and insights

---

## 🛠️ Technologies Used

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Scikit-learn**
- **Kneed**
- **Jupyter Notebook**

---

## 📂 Dataset

The project uses:

`smartcart_customers.csv`

The dataset contains customer-related information such as:

- Income
- Spending behavior
- Purchase frequency
- Catalog purchases
- Customer demographics

---

## ⚙️ Workflow

### 1. Data Preprocessing
- Handle missing values
- Encode categorical features
- Feature transformation

### 2. Feature Scaling
Standardization is applied using:

```python
StandardScaler()
```

### 3. Dimensionality Reduction
PCA is used to reduce dimensions for better visualization and clustering performance.

- 2D PCA Projection
- 3D PCA Projection

### 4. Finding Optimal Clusters
The following methods are used:

- **Elbow Method**
- **Silhouette Score**

### 5. Clustering Algorithms
Two clustering techniques are implemented:

#### KMeans Clustering
```python
KMeans()
```

#### Agglomerative Clustering
```python
AgglomerativeClustering()
```

### 6. Visualization
Clusters are visualized using:

- Scatter plots
- PCA visualizations
- 3D cluster projections

---

## 📊 Results

The customers are segmented into **4 clusters** based on purchasing and spending behavior.

These clusters can help businesses:

- Identify premium customers
- Target low-engagement customers
- Improve marketing campaigns
- Increase sales through personalization

---

## 📷 Sample Outputs

- PCA 2D Visualization
- PCA 3D Projection
- Cluster Distribution
- Spending vs Income Analysis

---

## ▶️ How to Run

### Clone Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kneed
```

### Run Notebook

Open Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```bash
Untitled14.ipynb
```

---

## 📁 Project Structure

```bash
├── smartcart_customers.csv
├── Untitled14.ipynb
├── README.md
```

---

## 👨‍💻 Author

**Vidit Agrawal**

Machine Learning & Data Science Enthusiast

---

## ⭐ Future Improvements

- Deploy as a web application
- Add interactive dashboard
- Compare more clustering models
- Automate customer insights generation