# Customer Churn Analysis and Data-Driven Retention Strategy for Company A

**GCI 2026 Final Assignment**

## Overview

Customer churn is a major challenge for businesses, particularly in the telecommunications industry. Understanding why customers leave and identifying customers who are likely to discontinue a service can help companies improve customer retention.

This project focuses on analysing customer churn data for Company A using data analysis and machine learning techniques. The objective is to identify patterns associated with customer churn, predict potential customer churn, and develop data-driven recommendations to support customer retention strategies.

The project uses exploratory data analysis (EDA), data preprocessing, machine learning models, and customer risk segmentation to generate meaningful business insights.

## Objectives

- Analyse customer data to understand customer behaviour and churn patterns.
- Perform exploratory data analysis to identify important trends and relationships.
- Clean and preprocess the dataset for machine learning.
- Build and evaluate machine learning models for churn prediction.
- Identify customers with different levels of churn risk.
- Provide data-driven recommendations to improve customer retention.

## Dataset

The project uses a telecommunications customer dataset containing **100,000 records**.

The dataset files are:

- `Client.csv`
- `Record.csv`

These files are stored in the `data/` directory.

The data was used for exploratory analysis, preprocessing, model development, and customer churn prediction.

## Technologies and Tools

The following technologies and libraries were used:

- **Python** - Main programming language.
- **Jupyter Notebook** - Data analysis and model development environment.
- **Pandas** - Data manipulation and analysis.
- **NumPy** - Numerical operations.
- **Matplotlib** - Data visualization.
- **Seaborn** - Statistical data visualization.
- **Scikit-learn** - Data preprocessing, model development, and evaluation.
- **XGBoost** - Gradient boosting model for churn prediction.

## Project Workflow

The project follows these major steps:

### 1. Data Collection and Understanding

The customer dataset was loaded and examined to understand its structure, features, and data distribution.

### 2. Data Cleaning and Preprocessing

The dataset was prepared for analysis and machine learning. This included handling data quality issues and transforming the data into a suitable format for model training.

### 3. Exploratory Data Analysis (EDA)

Exploratory data analysis was performed to understand customer characteristics and identify patterns related to churn.

Visualizations were used to explore the dataset and communicate important findings.

### 4. Feature Preparation

Relevant features were prepared and encoded for machine learning. The processed dataset contained **210 encoded features**.

### 5. Model Development

Three machine learning approaches were evaluated:

- Dummy Classifier
- Logistic Regression
- XGBoost Classifier

### 6. Model Evaluation

The models were evaluated using classification performance metrics, including:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

### 7. Customer Risk Segmentation

The selected model was used to classify customers into different churn-risk categories:

- High Risk
- Medium Risk
- Low Risk

### 8. Business Recommendations

The analysis was translated into recommendations for customer retention and targeted intervention.

## Model Performance

Among the evaluated models, **XGBoost** was selected as the best-performing model based on the project evaluation.

Its reported performance was:

| Evaluation Metric |  Score |
| ----------------- | -----: |
| Accuracy          | 63.45% |
| Precision         | 62.55% |
| Recall            | 65.45% |
| F1-score          | 63.96% |
| ROC-AUC           | 0.6883 |

The results indicate that the model can identify potential churn customers, although its predictive performance leaves room for improvement.

## Customer Risk Segmentation

The selected model was used to divide the test dataset into three customer risk groups.

The test dataset contained **20,000 customers**.

| Risk Category |  Customers | Percentage |
| ------------- | ---------: | ---------: |
| High Risk     |      1,538 |      7.69% |
| Medium Risk   |     13,336 |     66.68% |
| Low Risk      |      5,126 |     25.63% |
| **Total**     | **20,000** |   **100%** |

### Interpretation

- **High Risk:** Customers who should receive priority attention through targeted retention activities.
- **Medium Risk:** Customers who may benefit from engagement, monitoring, and personalized offers.
- **Low Risk:** Customers who can be retained through regular customer support and service-quality improvements.

This segmentation can help Company A prioritize its retention efforts.

## Business Impact and Recommendations

The analysis provides a data-driven approach to customer retention.

Recommended actions include:

1. **Targeted Retention Campaigns:** Prioritize high-risk customers with personalized retention offers.
2. **Customer Engagement:** Maintain regular communication with medium-risk customers.
3. **Service Quality Improvement:** Monitor customer feedback and address recurring service issues.
4. **Customer Experience:** Improve customer support and service satisfaction.
5. **Continuous Monitoring:** Regularly update churn predictions to identify changes in customer behaviour.

These are proposed business strategies. Their actual financial impact would need to be measured through implementation and further evaluation.

## Limitations

- The model's predictive performance is moderate and can be improved.
- The available dataset may not capture every factor influencing customer churn.
- Customer behaviour can change over time, which may affect prediction accuracy.
- Model predictions are not guaranteed outcomes.
- The business recommendations have not been validated through a live retention campaign.

## Future Improvements

Possible improvements include:

- Collecting additional customer behaviour and service-related data.
- Improving feature selection and feature engineering.
- Performing hyperparameter tuning.
- Evaluating additional machine learning algorithms.
- Addressing class imbalance where necessary.
- Using cross-validation for more reliable model evaluation.
- Monitoring model performance over time.
- Developing a customer churn prediction dashboard for practical business use.

## Learning Outcomes

Through this project, I gained practical experience in:

- Working with real-world structured datasets.
- Data cleaning and preprocessing.
- Exploratory data analysis.
- Data visualization.
- Feature encoding and preparation.
- Machine learning model development.
- Model evaluation using classification metrics.
- Customer risk segmentation.
- Translating analytical results into business recommendations.

## Repository Structure

```text
GCI26-Final-Assignment-/
│
├── Report/
│   └── Customer Churn Analysis — Company A.pdf
│
├── notebook/
│   └── notebook.ipynb
│
├── presentation/
│   └── presentation.pptx
│
├── Outputs/
│   └── charts.pdf
│
├── data/
│   ├── Client.csv
│   └── Record.csv
│
├── requirements.txt
├── .gitattributes
├── .gitignore
└── LICENSE
```

## How to Run the Project

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd GCI26-Final-Assignment-
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the Notebook

Open `notebook/notebook.ipynb` and run the cells sequentially.

Make sure the dataset files are available in the `data/` directory and that the notebook's file paths point to the correct locations.

## Author

**Din Islam Sheikh**

## Acknowledgements

I would like to acknowledge the GCI 2026 learning programme for providing the opportunity to work on this project and gain practical experience in data science and data analytics.

This project represents my learning and application of data analysis, visualization, and machine learning techniques to a real-world business problem.

---

**Project:** Customer Churn Analysis and Data-Driven Retention Strategy for Company A
**Programme:** GCI 2026
**Project Type:** Data Science and Data Analytics
