# Library-Usage-Pattern-Clustering-for-Resource-Planning
🔍 Project Overview

Public libraries generate massive amounts of circulation data, but this data is often underutilized for strategic decision-making.
This project applies unsupervised machine learning (clustering) to Seattle Public Library usage data to uncover hidden borrowing patterns and translate them into actionable resource planning insights.

The goal is not prediction, but understanding behavior:

How different types of materials are used

When patrons borrow resources

What kinds of usage clusters exist

How libraries can optimize collections, staffing, and operating hours

🎯 Objectives

Analyze real-world library checkout data

Perform extensive data cleaning and feature engineering

Apply clustering algorithms (K-Means)

Interpret clusters as human-understandable behavior groups

Provide resource planning recommendations

Evaluate clustering quality using standard metrics

🧠 Key Concepts Used

Unsupervised Learning

Exploratory Data Analysis (EDA)

Feature Engineering

One-Hot Encoding

Feature Scaling (Standardization)

K-Means Clustering

Cluster Profiling

Silhouette Score

Davies–Bouldin Index

📂 Dataset Description
Primary Dataset

Seattle Public Library – Checkouts by Title (2016)
Contains detailed information about each checkout event:

Item type (book, DVD, CD, etc.)

Collection category

Checkout date & time

Title, author, publication year

Format and location metadata

Supporting Dataset

Seattle Library Inventory / Metadata Dataset

Format groups (Print, Media, Equipment)

Subgroups (Book, Video Disc, Audio Disc)

⚠️ Due to hardware constraints, the dataset was randomly reduced to ~50,000 rows for efficient processing, while preserving usage patterns.

🧹 Data Cleaning & Preprocessing

Key steps:

Removed irrelevant identifiers (e.g., barcodes)

Handled missing values:

Author → "Unknown"

Subjects → "Not Provided"

Cleaned PublicationYear by removing brackets and text

Converted checkout datetime into:

Day

Month

Year

Hour

Ensured consistency across merged datasets

🛠 Feature Engineering

Created meaningful behavioral features:

ItemAge = Checkout Year − Publication Year

DayOfWeek (0 = Monday, 6 = Sunday)

TimeOfDay (Morning / Afternoon / Evening / Night)

Dropped long text fields for clustering (kept separately for future NLP work).

🔄 Encoding & Scaling

Applied One-Hot Encoding to categorical features

Converted boolean dummy variables to 0/1

Applied StandardScaler to numeric features

This ensures:

All features contribute equally

Distance-based clustering works correctly

🧹 Dimensionality Reduction using PCA

Due to the high dimensionality introduced by one-hot encoding of categorical variables (132 features),
Principal Component Analysis (PCA) was applied to reduce dimensionality while preserving 95% of the variance.

PCA helped in:
- Reducing noise and redundancy
- Improving K-Means clustering performance
- Enabling 2D and 3D visualization of clusters
- Enhancing interpretability of behavioral patterns

The reduced feature space was then used for final clustering and evaluation.

🤖 Clustering Method
Algorithm Used

K-Means Clustering

Number of Clusters

Determined using Elbow Method

Final choice: 4 clusters

Why K-Means?

Efficient on medium-sized datasets

Easy to interpret cluster centroids

Suitable for numeric, scaled features

📊 Exploratory Data Analysis (EDA)

Performed analysis and visualization on:

Item type distribution

Collection popularity

Monthly checkout trends

Hour-wise borrowing behavior

These insights guided feature selection and cluster interpretation.

🧩 Cluster Profiling (Core Contribution)

Each cluster represents a distinct library usage behavior group:

🔹 Cluster 0 – Legacy Print Readers

Oldest materials (high ItemAge)

Mostly print items

Afternoon usage

Juvenile picture books dominant

🔹 Cluster 1 – Active Adult Borrowers

High checkout activity

Afternoon & evening usage

Strong fiction preference

Modern print materials

🔹 Cluster 2 – Family & Children Users

Juvenile materials dominant

Afternoon-heavy usage

Print-focused

Stable, predictable behavior

🔹 Cluster 3 – Media-Only Users

100% media (DVDs, CDs)

Modern content

Afternoon & evening usage

Strong digital/AV preference

📈 Evaluation Metrics
Metric	Value	Interpretation
Silhouette Score	0.13	Acceptable for real-world behavioral data
Davies–Bouldin Index	2.05	Moderate cluster separation

Note: Library usage data is naturally overlapping; perfect separation is unrealistic. These scores are expected and acceptable.

🏛 Resource Planning Insights (Project Novelty)
📌 Collection Planning

Increase DVD/media inventory for Cluster 3

Maintain strong juvenile print collections for Clusters 0 & 2

📌 Staffing Strategy

Increase staffing during afternoons & evenings

Optimize weekend staffing based on cluster demand

📌 Infrastructure Decisions

Invest more in media sections and playback infrastructure

Balance physical vs digital resource allocation

📌 Policy-Level Insights

Data-driven budgeting

Evidence-based acquisition strategies


🚀 Future Work

Apply DBSCAN / Hierarchical Clustering

Add NLP-based clustering on Titles & Subjects

Compare multiple cities (Seattle vs San Francisco)

Build an interactive dashboard

Automate resource planning recommendations


🧑‍💻 Tech Stack

Python

Pandas

NumPy

Matplotlib

Scikit-learn

Jupyter Notebook

📌 Conclusion

This project demonstrates how unsupervised learning can transform raw library data into meaningful operational insights.
Instead of just counting checkouts, we understand behavior, making the system smarter, more efficient, and user-centric.
