# Customer Segmentation System

A Machine Learning-based Customer Segmentation System that uses the K-Means clustering algorithm to classify customers into distinct groups based on purchasing behavior and spending patterns.

---

## Project Overview

This project analyzes customer data such as Annual Income and Spending Score to identify meaningful customer segments. The segmentation helps businesses understand customer behavior and improve targeted marketing strategies.

The project includes:
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature scaling
- K-Means clustering
- Elbow Method for optimal cluster selection
- Data visualization using Matplotlib and Seaborn

  ## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- MySQL

---

## Features

- Cleaned and processed customer data
- Performed exploratory data analysis
- Applied feature scaling using StandardScaler
- Used the Elbow Method to determine optimal clusters
- Implemented K-Means clustering algorithm
- Visualized customer groups using scatter plots
- Generated insights for targeted marketing strategies

  ## Dataset

The project uses the **Mall Customers Dataset** containing:

| Column Name | Description |
|-------------|-------------|
| CustomerID | Unique customer ID |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income of customer |
| Spending Score (1-100) | Spending score assigned by mall |

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/customer-segmentation-system.git
cd customer-segmentation-system
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Requirements

Create a `requirements.txt` file with the following dependencies:

```txt
pandas
numpy
matplotlib
seaborn
scikit-learn
mysql-connector-python
jupyter
```

---

## Running the Project

Run the following command:

```bash
python main.py
```

---

## K-Means Clustering Process

1. Load customer dataset
2. Perform data preprocessing
3. Select important features
4. Scale data using StandardScaler
5. Use Elbow Method to determine optimal clusters
6. Train K-Means clustering model
7. Visualize segmented customer groups

---

## Output

The system segments customers into 5 distinct groups based on:
- Annual Income
- Spending Score

Generated visualizations:
- Elbow Method Graph
- Customer Cluster Plot

---

## Sample Visualization

### Elbow Method
Determines the optimal number of clusters for K-Means clustering.

### Customer Segmentation
Displays clustered customer groups based on spending behavior.

---

## Future Improvements

- Deploy as a web application using Flask or Streamlit
- Add real-time customer prediction
- Integrate advanced clustering algorithms
- Build interactive dashboards

---


