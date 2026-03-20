# Customer Segmentation Using RFM Analysis and K-Means Clustering

## About the Project
This project segments customers into groups based on their 
buying behavior using RFM Analysis and K-Means Clustering
on the UCI Online Retail Dataset.

## What is RFM?
- Recency   → How recently did the customer buy?
- Frequency → How many times did the customer buy?
- Monetary  → How much did the customer spend?

## Steps Done
1. Loaded the dataset
2. Cleaned bad rows (missing values, cancelled orders)
3. Built RFM table (one row per customer)
4. Scaled RFM using StandardScaler
5. Found best K using Elbow Method (K=3)
6. Applied K-Means Clustering
7. Analyzed and labeled each cluster

## Results
| Cluster | Segment | Recency | Frequency | Monetary |
|---------|---------|---------|-----------|----------|
| 0 | Regular Customers | 40 | 4.9 | 2011 |
| 1 | VIP Customers | 6 | 80.2 | 122888 |
| 2 | Lost Customers | 245 | 1.6 | 630 |

## Libraries Used
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Dataset
UCI Online Retail Dataset
