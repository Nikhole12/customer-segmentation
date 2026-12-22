# Customer Segmentation Using RFM Analysis

## Project Overview
This project applies Recency, Frequency and Monetary (RFM) analysis to customer transaction data from the Superstore dataset. Multiple clustering algorithms are evaluated to identify customer groups with different purchasing behaviours and levels of value.

## Objectives
- Summarize customer purchasing behaviour using RFM metrics.
- Prepare and scale RFM features for clustering.
- Compare K-Means, Agglomerative Clustering, DBSCAN and Gaussian Mixture Models.
- Select a useful segmentation solution and profile the resulting customer groups.
- Translate customer profiles into potential business actions.

## Dataset
The notebook works with 9,994 transaction rows, 5,009 unique orders and 793 unique customers. The raw dataset is not included in this repository. Obtain the Superstore dataset from its original source and place the file in a local `data/` directory.

## Methodology
1. Load the transaction data and standardize key column names.
2. Check missing values, data types and non-positive sales or quantities.
3. Aggregate transactions by customer.
4. Calculate Recency using a reference date one day after the latest transaction, Frequency using distinct order counts, and Monetary using total sales.
5. Apply `log1p` transformation and standardize the three RFM variables.
6. Evaluate K-Means using the Elbow Method and Silhouette Score.
7. Compare Agglomerative Clustering, DBSCAN and Gaussian Mixture Models using suitable internal metrics.
8. Profile the selected three-cluster K-Means solution using customer counts, average RFM values and revenue contribution.

## Final K-Means Segments

| Segment | Customers | Customer share | Revenue share |
|---|---:|---:|---:|
| High-Value Loyal Customers | 290 | 36.57% | 46.11% |
| Low-Value Inactive Customers | 191 | 24.09% | 6.39% |
| High-Value At-Risk Customers | 312 | 39.34% | 47.50% |

The two high-value segments account for 75.91% of customers and 93.61% of revenue. The at-risk group has relatively high average recency while maintaining high average frequency and monetary value, making it a potential reactivation priority.

## Model Comparison
- K-Means: three clusters selected for business interpretability, although the two-cluster solution had a higher silhouette score.
- Agglomerative Clustering: two clusters selected based on the silhouette score and Davies-Bouldin Index.
- DBSCAN: the tested `eps=1.00` configuration produced two clusters and 1.261% noise, but the resulting cluster distribution was highly imbalanced.
- Gaussian Mixture Model: two components selected based on the lowest BIC among the tested component counts.

The metrics are model-specific and should not be treated as a single directly comparable score across all algorithms.

## Business Recommendations
- Retain and reward high-value loyal customers through relevant loyalty benefits and personalized offers.
- Prioritize high-value at-risk customers for targeted win-back campaigns and monitor whether their purchase activity improves.
- Use lower-cost engagement and product discovery campaigns for low-value inactive customers rather than applying expensive retention incentives indiscriminately.

## Repository Structure
```text
Customer-Segmentation/
├── data/                 # Local raw data; excluded from Git
├── notebooks/            # Add the original .ipynb notebook here
├── results/              # Exported model comparison and segment profiles
├── report/               # Project report
├── visualizations/       # Selected figures from the analysis
├── .gitignore
└── README.md
```

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn and scikit-learn.

## Limitations
- K-Means with two clusters achieved a higher silhouette score than the selected three-cluster solution. Three clusters were retained because they provided more actionable business differentiation.
- Clustering is exploratory and does not prove that customers will respond to a particular marketing action.
- Segment labels are interpretations of observed RFM profiles, not pre-existing customer categories.
- Raw data are not included; users must obtain them from the original dataset provider.
