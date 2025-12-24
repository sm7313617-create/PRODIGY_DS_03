# Bank Marketing - Decision Tree Classifier

## Project Overview

This project builds a decision tree classifier to predict whether a customer will subscribe to a term deposit based on the Bank Marketing dataset. The goal is to identify which customers are most likely to respond positively to a marketing campaign.

## Dataset

**Source:** Bank Marketing dataset (`bank-full.csv`)
- **Samples:** 45,211 customer records
- **Features:** 16 attributes (age, job, marital status, education, balance, duration, etc.)
- **Target:** `y` (Yes/No - whether customer subscribed to a term deposit)
- **Class Distribution:** 88.3% No, 11.7% Yes (imbalanced dataset)

## Approach

1. **Data Loading & Exploration** - Loaded and examined the dataset structure
2. **Feature Encoding** - Converted categorical variables to numerical using LabelEncoder
3. **Data Splitting** - Split data into 80% training and 20% testing sets with stratification
4. **Model Training** - Trained a Decision Tree classifier with regularization parameters
5. **Evaluation** - Evaluated using accuracy, confusion matrix, and classification metrics

## Model Used

**Decision Tree Classifier**
- Max Depth: 10
- Min Samples Split: 20
- Min Samples Leaf: 10
- Tree has 359 leaf nodes

## Evaluation Results

| Metric | Training | Testing |
|--------|----------|---------|
| Accuracy | 92.07% | 89.75% |
| Precision (Subscription) | - | 59% |
| Recall (Subscription) | - | 42% |
| Specificity | - | 96% |

**Key Finding:** Call duration is the strongest predictor (46% importance), followed by month and previous campaign outcome.

## Tools Used

- Python 3.12
- pandas - data manipulation
- scikit-learn - machine learning
- matplotlib & seaborn - visualization

## How to Run

1. Install dependencies:
   ```bash
   pip install pandas scikit-learn matplotlib seaborn
   ```

2. Open the notebook:
   ```bash
   jupyter notebook task3_decision_tree.ipynb
   ```

3. Run all cells to:
   - Load and explore the dataset
   - Encode categorical features
   - Train the decision tree
   - Generate evaluation metrics and visualizations

The results include a confusion matrix, feature importance chart, and accuracy comparison saved to `outputs/`.

## Author

Sayan Mondal