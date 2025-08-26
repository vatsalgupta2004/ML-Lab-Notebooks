📘 Machine Learning Lab Notebooks

This repository contains a collection of Jupyter Notebooks and datasets designed for practicing and exploring machine learning concepts.
It includes lab exercises, experiments, and comparative studies of algorithms using popular datasets such as Iris and Advertising.

The notebooks gradually cover ML fundamentals, data preprocessing, visualization, model building, and evaluation.

ML-Lab-Notebooks/
│── data/
│   ├── advertising.csv       # Advertising dataset for regression analysis
│   ├── Iris.csv              # Classic Iris flower dataset for classification
│   ├── dataset1.csv          # Additional dataset
│
│── notebooks/
│   ├── All_classifiers.ipynb # Comparison of multiple ML classifiers
│   ├── Lab1.ipynb            # Introductory lab notebook
│   ├── Lab2.ipynb
│   ├── Lab3.ipynb
│   ├── Lab4.ipynb
│   ├── Lab5.ipynb
│   ├── Lab6.ipynb
│
│── requirements.txt          # Python dependencies
│── README.md                 # Project documentation
│── .gitignore                # Ignored files/folders

🧑‍💻 Notebooks Overview
🔹 Lab Series

Lab1.ipynb – Lab6.ipynb

Step-by-step lab exercises covering:

Introduction to Python for ML
Data cleaning and preprocessing
Exploratory Data Analysis (EDA)
Regression models
Classification models
Model evaluation techniques

🔹 Experiments

All_classifiers.ipynb
A notebook comparing different classification algorithms such as:

Logistic Regression
Decision Trees
Random Forest
Support Vector Machines (SVM)
k-Nearest Neighbors (k-NN)
Naive Bayes

📊 Datasets

advertising.csv – Data on TV, radio, and newspaper advertising budgets vs. sales (used for regression tasks).

Iris.csv – Famous Iris flower dataset (used for classification).
dataset1.csv – An additional dataset for practice.
All datasets are placed under the /data directory.

⚙️ Installation & Setup

Clone the repository:

git clone https://github.com/<your-username>/ML-Lab-Notebooks.git
cd ML-Lab-Notebooks


Install dependencies:
pip install -r requirements.txt

▶️ Usage

Launch Jupyter Notebook or Lab:
jupyter notebook

or

jupyter lab

Open the desired notebook from the notebooks/ folder.
Run the cells step by step to explore the workflow.

📦 Requirements

The project requires Python 3.8+ with the following packages:

numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter

Install using:
pip install -r requirements.txt

📑 Learning Objectives

By working through these notebooks, you will learn:

Data preprocessing techniques (handling missing values, encoding, scaling)
Exploratory Data Analysis (EDA) using Matplotlib and Seaborn
Building and training Regression models
Applying Classification algorithms
Evaluating models using metrics (Accuracy, Precision, Recall, F1-score, R², etc.)
Comparing multiple algorithms to choose the best one

🚀 Future Scope

Add more advanced models (XGBoost, LightGBM, Neural Networks).
Extend notebooks with unsupervised learning (Clustering, PCA).
Add interactive visualizations with Plotly.
Expand datasets for real-world use cases.

