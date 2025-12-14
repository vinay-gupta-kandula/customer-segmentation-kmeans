# Customer Segmentation using K-Means Clustering

## Project Overview
This project implements customer segmentation using the K-Means clustering algorithm
to group mall customers into distinct segments based on their demographic information
and purchasing behavior. The analysis helps identify meaningful customer groups that
can be used for targeted marketing and personalized customer engagement strategies.

## Student Information
- **Name:** Kandula Vinay Gupta  
- **Roll Number:** 23P31A05G5  

## Objective
The objective of this project is to develop a customer segmentation model using
unsupervised machine learning techniques. The project focuses on data preprocessing,
exploratory data analysis, optimal cluster selection using the elbow method, cluster
interpretation, and visualization using Principal Component Analysis (PCA).

## Dataset
- **Name:** Mall Customer Segmentation Dataset  
- **Source:** Kaggle  
- **Features Used:** Age, Annual Income (k$), Spending Score (1-100)  

## Tools and Technologies
- Python **3.10**
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Methodology
1. Loaded and explored the dataset using Pandas and visualization libraries.
2. Performed exploratory data analysis to understand customer behavior patterns.
3. Selected relevant numerical features and applied feature scaling using StandardScaler.
4. Used the elbow method to determine the optimal number of clusters.
5. Trained the K-Means clustering model and assigned cluster labels.
6. Analyzed cluster characteristics and created customer segment profiles.
7. Applied PCA to visualize customer segments in a two-dimensional space.
8. Derived actionable business insights from the identified customer segments.

## Key Findings and Business Insights
- High-income, high-spending customers represent a premium segment suitable for
  exclusive offers and loyalty programs.
- High-income, low-spending customers can be targeted with personalized promotions
  to improve engagement.
- Price-sensitive customers may respond better to discount-based marketing strategies.
- Younger customers with higher spending behavior are ideal targets for digital and
  trend-focused campaigns.

## Challenges Faced and Solutions
- Initial issues were encountered while setting up the Python environment and Jupyter
  kernel in VS Code, which caused the notebook to hang during library imports.
- These issues were resolved by installing a stable Python version (Python 3.10) and
  correctly selecting the Python kernel in the Jupyter Notebook.
- Additional care was taken to ensure all required libraries were installed in the
  active environment, allowing the notebook to execute smoothly from start to finish.

## Conclusion
The project successfully demonstrates the application of K-Means clustering for
customer segmentation. The identified customer segments provide valuable insights
that can support data-driven marketing decisions and enhance customer experience.



## How to Run
1. Clone the repository.
2. Install dependencies using:
```
pip install -r requirements.txt
```
3. Open and run the Jupyter Notebook:
```
Customer_Segmentation_KMeans.ipynb
```




















