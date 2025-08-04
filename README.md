
# README.md

## Dataset Overview
The **Breast Cancer dataset** contains various patient attributes such as `Age`, `Race`, `Marital Status`, tumor characteristics (`T Stage`, `N Stage`, `Tumor Size`), and patient outcomes like `Status` (Alive or Dead). This dataset is used to predict patient survival based on different features and identify meaningful patterns using machine learning models.

## Modeling Process
### Classification Models:
We applied two classification algorithms: **Decision Tree** and **k-Nearest Neighbors (k-NN)** to predict patient survival. The **Decision Tree** model is a powerful, interpretable model that splits the data into distinct groups based on feature values. The **k-NN** algorithm is a non-parametric method that classifies data based on proximity to neighboring data points. 

### Hyperparameter Tuning:
For the k-NN model, we used **GridSearchCV** for hyperparameter tuning, optimizing the `n_neighbors` and `weights` parameters. The best parameters found were `n_neighbors = 9` and `weights = 'distance'`.

### Clustering:
We implemented **K-Means clustering** to group patients into clusters based on numeric features, such as `Age`, `Tumor Size`, and `Survival Months`. The K-Means algorithm provided insights into grouping patients with similar tumor characteristics.

### Association Rule Mining:
Using the **Apriori** algorithm, we identified frequent itemsets in categorical variables such as `Marital Status`, `Race`, and `T Stage`. The top association rules highlighted relationships between these features and could potentially reveal patterns in patient survival.

## Evaluation Results
### Decision Tree Performance:
- **Accuracy**: 85.60%
- **F1 Score**: 0.55

The Decision Tree model performed reasonably well, but the F1 score suggests room for improvement, especially in handling class imbalances.

### k-NN Performance:
- **Accuracy**: 87.25%
- **F1 Score**: 0.40

After hyperparameter tuning, the k-NN model's performance improved, achieving a **tuned Accuracy** of 88.66% and a slightly better **F1 score** of 0.44.

### Association Rule Mining:
Key rules included:
1. A strong association between `Marital Status` and `Race` with high confidence and support, suggesting potential correlations in the dataset.
2. Other rules highlighted relationships between `T Stage` and `Race`, which could be insightful for clinicians when considering tumor stage and patient demographics.

## Insights and Challenges
The models performed well in classifying patient survival but faced challenges related to **imbalanced classes**, which may have impacted F1 scores. Data preprocessing, such as better handling of categorical variables and feature scaling, helped address some of these issues.

The **association rules** provided interesting patterns, but domain knowledge is necessary to interpret the relationships meaningfully.

## Conclusion
This analysis provides insights into how various features impact patient survival and reveals useful patterns in the dataset. Further model tuning and more sophisticated methods (like ensemble models) could further improve predictions and insights.
