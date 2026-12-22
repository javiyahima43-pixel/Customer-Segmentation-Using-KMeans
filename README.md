# Credit Card Customer Segmentation Using K-Means

## 📌 Project Overview

This project focuses on segmenting credit card customers using Machine Learning techniques.

The objective is to group customers based on their credit limits, number of credit cards, and banking interaction behavior. These customer segments help financial institutions understand customer preferences and develop personalized marketing strategies.

## 📂 Dataset

- **Dataset Name:** Credit Card Customer Data
- **File Name:** `Credit Card Customer Data.csv`
- **Total Records:** 660
- **Total Columns:** 7

## 🛠️ Technologies & Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 📊 Project Workflow

1. Importing Required Libraries
2. Loading the Customer Dataset
3. Data Exploration and Understanding
4. Selecting Relevant Clustering Features
5. Data Scaling using StandardScaler
6. Finding Optimal Clusters using the Elbow Method
7. Applying K-Means Clustering
8. Visualizing Customer Segments using PCA
9. Analyzing Cluster Characteristics
10. Developing Personalized Marketing Strategies

## 🤖 Machine Learning Algorithm

### K-Means Clustering

K-Means is an unsupervised Machine Learning algorithm used to divide customers into different groups based on similarities in their behavior and financial characteristics.

### Selected Features

The following five features are used for customer segmentation:

- `Avg_Credit_Limit`
- `Total_Credit_Cards`
- `Total_visits_bank`
- `Total_visits_online`
- `Total_calls_made`

## 📈 Customer Segmentation Results

The project uses K-Means clustering with four customer segments.

| Cluster | Customer Segment |
|---|---|
| Cluster 0 | Moderate-Spend Multichannel Users |
| Cluster 1 | Ultra-High-Value Digital Adopters |
| Cluster 2 | Low-Value Support-Heavy Customers |
| Cluster 3 | Traditional Branch Loyalists |

## 🎯 Personalization Strategies

- **Cluster 0:** Premium Credit Cards and Lifestyle Benefits.
- **Cluster 1:** Personal Loans, Debt Consolidation and Premium Digital Products.
- **Cluster 2:** Re-engagement Campaigns and Small Credit Offers.
- **Cluster 3:** Cashback and Reward Credit Cards with Branch Support.

## 📉 Visualization Techniques

- Elbow Method for identifying the optimal number of clusters.
- PCA (Principal Component Analysis) for reducing dimensions.
- Scatter Plot for visualizing customer segments.
- Cluster Profiling using average feature values.

## 📁 Project Structure

```text
Customer-Segmentation-Using-KMeans/
│
├── Lab_2_2_Customer_Segmentation_Model.ipynb
├── Credit Card Customer Data.csv
└── README.md
```

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Keep the CSV dataset in the same project folder.

4. Update the dataset path:

   ```python
   df_seg = pd.read_csv('Credit Card Customer Data.csv')
   ```

5. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open the notebook and run all cells.

## 🎯 Project Objective

To understand customer behavior through Machine Learning-based segmentation and help financial institutions improve customer relationship management, product recommendations, and personalized marketing strategies.

## 👩‍💻 Author

**Hima Javiya**
