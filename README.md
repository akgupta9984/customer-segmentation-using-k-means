# Customer Segmentation Using K-Means Clustering

This project demonstrates customer segmentation using the K-Means clustering algorithm. The goal is to group customers based on their characteristics such as age, annual income, and spending score to identify distinct customer segments for targeted marketing strategies.

---

## Project Overview

The project uses a dataset containing customer information and performs the following steps:

1. **Data Loading**  
   The dataset is loaded from a CSV file located in the `data/` directory.  
   File used: `data/customer.csv`

2. **Exploratory Data Analysis (EDA)**  
   Visualizes relationships between key features (`Age`, `Annual Income (k$)`, and `Spending Score (1-100)`) using pair plots to understand the data distribution and potential clusters.

3. **Data Preprocessing**  
   Standardizes the features using `StandardScaler` to normalize the data, which is important for distance-based algorithms like K-Means.

4. **Choosing the Optimal Number of Clusters (K)**  
   Uses the Elbow Method by plotting the Within-Cluster Sum of Squares (WCSS) for different values of K (1 to 10). The elbow point in the plot helps determine the optimal number of clusters.

5. **Applying K-Means Clustering**  
   Runs the K-Means algorithm with the chosen number of clusters (default is 5) to segment the customers.

6. **Assigning Cluster Labels**  
   Adds the cluster labels to the original dataset for further analysis.

7. **Visualizing Clusters**  
   Creates a scatter plot of `Annual Income (k$)` vs `Spending Score (1-100)` colored by cluster to visualize the customer segments.

---

## Requirements

- Python 3.6 or higher
- pandas
- matplotlib
- seaborn
- scikit-learn

You can install the required packages using:

```bash
pip install pandas matplotlib seaborn scikit-learn
```

---

## How to Run

1. Ensure the dataset `customer.csv` is located in the `data/` directory.
2. Run the segmentation script:

```bash
python segmentation.py
```

3. The script will display:
   - The first few rows and summary statistics of the dataset.
   - Pair plots for exploratory data analysis.
   - The Elbow Method plot to help choose the number of clusters.
   - A scatter plot showing the customer segments.

---

## Dataset Description

The dataset contains the following columns:

- `CustomerID`: Unique identifier for each customer.
- `Gender`: Gender of the customer.
- `Age`: Age of the customer.
- `Annual Income (k$)`: Annual income of the customer in thousand dollars.
- `Spending Score (1-100)`: Score assigned by the mall based on customer behavior and spending nature.

---

## Notes

- The optimal number of clusters (`optimal_k`) is currently set to 5 based on the Elbow Method plot. You can adjust this value in the script if needed.
- The clustering is performed on standardized features to ensure equal weighting.
- Visualization helps in understanding the distinct customer groups for targeted marketing.

---

## Author

Ayush

---

## License

This project is licensed under the MIT License.
