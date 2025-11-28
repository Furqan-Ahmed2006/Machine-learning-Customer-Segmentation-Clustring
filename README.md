# Machine-learning-Customer-Segmentation-Clustring
 Project Overview
This project implements customer segmentation for a mall using K-Means clustering algorithm. The goal is to group customers based on their annual income and spending behavior to identify distinct customer segments that can inform targeted marketing strategies.

 Business Problem
Malls and retail businesses need to understand their customer base to optimize marketing efforts, personalize customer experiences, and improve business strategies. This project addresses the need to segment customers into meaningful groups based on their financial behavior.

 Dataset
The dataset contains information about 200 mall customers with the following features:

CustomerID: Unique identifier for each customer

Gender: Customer's gender

Age: Customer's age

Annual Income (k$): Annual income in thousands of dollars

Spending Score (1-100): Score assigned by the mall based on customer behavior and spending nature

🛠️ Technologies Used
Python 3.14
Jupyter Notebook

Pandas - Data manipulation and analysis

Matplotlib - Data visualization

Seaborn - Statistical data visualization

Scikit-learn - Machine learning algorithms and preprocessing

 Methodology
1. Data Preprocessing
Loaded and explored the dataset

Checked for missing values and duplicates

Selected relevant features: Annual Income (k$) and Spending Score (1-100)

Standardized the features using StandardScaler

2. Determining Optimal Clusters
Applied the Elbow Method to find the optimal number of clusters

Plotted inertia values for k ranging from 1 to 10

Selected k=5 as the optimal number of clusters

3. Model Implementation
Implemented K-Means Clustering with 5 clusters

Trained the model on standardized data

Assigned cluster labels to each customer

4. Results Visualization
Created scatter plots to visualize the customer segments

Used different colors to distinguish between clusters

 Cluster Interpretation
The algorithm identified 5 distinct customer segments:

Cluster	Income Level	Spending Level	Description
0	Low	Low	Budget-conscious customers
1	High	High	Premium customers
2	High	Low	Conservative spenders
3	Low	High	Carefree spenders
4	Medium	Medium	Balanced customers


📊 Results
The clustering results provide valuable insights for business strategy:

Targeted Marketing: Different strategies for each customer segment

Resource Allocation: Focus resources on high-value customers

Personalized Offers: Customized promotions based on spending behavior

Customer Retention: Strategies to retain valuable customer segments

💡 Key Learnings
Practical implementation of unsupervised learning

Importance of feature scaling in K-Means clustering

Using the Elbow Method for optimal cluster selection

Business interpretation of machine learning results

Customer segmentation applications in retail marketing

ld customer segmentation problems

Thanks to the scikit-learn team for excellent documentation

Inspiration from various customer analytics case studies


