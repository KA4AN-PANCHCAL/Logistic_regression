# Logistic_regression


# Bank Marketing Campaign Prediction - Logistic Regression

A machine learning project that predicts whether a client will subscribe to a term deposit based on direct marketing campaign data from a Portuguese banking institution.

## Project Overview

This project implements a **Logistic Regression** model to classify customer responses to bank marketing campaigns. The model analyzes customer demographics, contact information, and economic indicators to predict subscription likelihood.

## Dataset

- **Source**: Portuguese Banking Institution Marketing Campaigns
- **Records**: 41,188 customer interactions
- **Features**: 21 fields including demographic, economic, and campaign-related variables
- **Target Variable**: Binary classification (subscribe: yes/no)

### Features Include:
- **Demographic**: Age, job, marital status, education
- **Financial**: Default status, housing loan, personal loan
- **Campaign**: Contact type, month, day of week, duration, number of contacts
- **Economic Indicators**: Employment variation rate, consumer price index, consumer confidence index, Euribor 3-month rate
- **Previous Campaign**: Days since last contact, number of previous contacts, outcome of previous campaign

## Technologies Used

- **Python 3.14**
- **Libraries**:
  - `pandas` - Data manipulation and analysis
  - `numpy` - Numerical computations
  - `scikit-learn` - Machine learning algorithms and model evaluation
  - `matplotlib` - Data visualization
  - `seaborn` - Statistical data visualization

## Project Structure

```
├── Logistic_Regression_in_Python_-_Step_by_Step.ipynb
└── README.md
```

## Installation

1. Clone this repository
2. Install required dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

## Usage

Open and run the Jupyter notebook:

```bash
jupyter notebook Logistic_Regression_in_Python_-_Step_by_Step.ipynb
```

## Methodology

The project follows a systematic machine learning workflow:

1. **Data Loading & Exploration**
   - Import and examine the dataset
   - Check data dimensions and feature types

2. **Exploratory Data Analysis (EDA)**
   - Visualize feature distributions
   - Analyze relationships between features and target variable
   - Identify patterns in customer responses

3. **Data Preprocessing**
   - Handle categorical variables
   - Feature encoding
   - Train-test split

4. **Model Training**
   - Implement Logistic Regression classifier
   - Train model on training data

5. **Model Evaluation**
   - Confusion Matrix
   - Classification metrics (Accuracy, Precision, Recall, F1-Score)
   - ROC-AUC Curve analysis
   - Cross-validation (K-Fold)

## Model Performance

The model is evaluated using multiple metrics:
- **Confusion Matrix**: Visual representation of prediction accuracy
- **Classification Report**: Precision, recall, and F1-score for each class
- **ROC Curve**: Trade-off between true positive rate and false positive rate
- **Cross-Validation**: K-Fold validation for robust performance estimation

## Key Insights

The logistic regression model helps identify:
- Which customer segments are more likely to subscribe
- Important features influencing subscription decisions
- Optimal decision thresholds for classification

## Future Improvements

- Feature engineering for better predictive power
- Hyperparameter tuning
- Comparison with other classification algorithms (Random Forest, XGBoost, etc.)
- Handle class imbalance if present
- Feature selection techniques

## Contributing

Feel free to fork this project and submit pull requests for any improvements.

## License

This project is open source and available for educational purposes.

## Contact

For questions or feedback about this project, please open an issue in the repository.

---

**Note**: This project is designed for learning purposes and demonstrates the complete workflow of building a binary classification model using Logistic Regression.
