# Credit-card-fraud-detection
## INTRODUCTION

Financial institutions and lending businesses process large volumes of transactions and customer payment information every day. Identifying suspicious financial activity and understanding customer repayment behaviour are important for managing financial risk, preventing losses, and supporting informed lending decisions. Traditional approaches often depend on predefined rules and manual investigation. However, as transaction volumes and customer financial activities increase, machine learning provides an opportunity to identify complex patterns in historical financial data and support more efficient risk assessment.

This project explores two related but distinct financial risk problems: **fraudulent transaction detection** and **customer repayment-risk prediction**. The first focuses on identifying transactions that may be fraudulent by learning patterns that distinguish legitimate activity from suspicious transactions. The second examines historical customer financial and payment behaviour to predict potential repayment difficulties and missed payments.

The project applies data preprocessing, exploratory analysis, feature preparation, and supervised machine learning techniques to investigate these problems. Different algorithms are explored and evaluated to understand their suitability for financial classification tasks. Particular attention is given to class imbalance in fraud detection, where fraudulent transactions represent only a small proportion of the overall dataset.

The overall objective is to demonstrate how machine learning can be applied to financial data to identify potentially fraudulent transactions and assess repayment behaviour. The project also highlights the importance of model evaluation and interpreting predictions as indicators that can support further investigation rather than definitive financial decisions.

## DATA OVERVIEW

The project involves historical financial transaction information and customer repayment-related attributes. The available project documentation describes financial information including credit and debit transactions, repayment amounts, account balances, banking-related attributes, and payment history.

### Fraud Detection Dataset

The fraud detection workflow uses a transaction dataset containing **555,719 records**, including **2,145 identified fraudulent transactions**. The dataset is highly imbalanced because legitimate transactions substantially outnumber fraudulent transactions.

This imbalance presents a challenge for machine learning models. A classifier could achieve apparently high accuracy by predicting most transactions as legitimate while failing to identify fraudulent cases. Therefore, model evaluation needs to consider metrics beyond overall accuracy, particularly precision, recall, F1-score, and ROC-AUC.

The fraud detection task is formulated as a binary classification problem, where transactions are categorized as fraudulent or legitimate.

### Customer Repayment Dataset

The repayment-risk workflow uses historical customer financial and behavioural information. The documented attributes include:

- Credit and debit transaction information
- Repayment amounts
- Customer account balances
- Banking-related attributes
- Historical payment information
- Missed and late payment behaviour

The purpose of this workflow is to investigate relationships between historical financial behaviour and future repayment outcomes. It is treated as a separate predictive classification problem from transaction fraud detection.

## DATA PREPARATION AND PREPROCESSING

Data preparation is an important stage in both workflows because financial datasets may contain missing values, inconsistent representations, different feature scales, and imbalanced target classes.

The preprocessing process involves preparing financial information for machine learning, examining relevant variables, and organizing the data into suitable input features and prediction targets.

### Fraud Detection Data Preparation

The fraud detection workflow begins with preparing the transaction records for classification. The target variable distinguishes fraudulent transactions from legitimate transactions.

Data preprocessing and feature preparation are performed before model training. Since the dataset contains a relatively small number of fraudulent cases compared with legitimate transactions, class imbalance is treated as an important modelling consideration.

Two techniques are particularly relevant to this workflow:

**Synthetic Minority Over-sampling Technique (SMOTE)**

SMOTE is used to address class imbalance by generating synthetic examples of the minority class. Instead of simply duplicating existing fraudulent records, it creates new synthetic observations based on relationships between minority-class examples.

This helps the classification model learn patterns associated with fraudulent transactions while reducing the dominance of the majority class during training.

**Principal Component Analysis (PCA)**

PCA is applied as a dimensionality-reduction technique. It transforms the original feature space into a smaller set of principal components that capture variation in the data.

The purpose is to represent the information in a reduced-dimensional form while supporting model development and analysis.

### Repayment Data Preparation

The repayment prediction workflow focuses on preparing customer financial and behavioural information for classification. Historical repayment information and account-related attributes are considered to investigate patterns associated with potential repayment difficulties.

The prepared data is used to train and compare different classification algorithms. The objective is to assess how effectively the models distinguish between repayment outcomes based on the available historical information.

## MODEL APPROACH

The project follows two separate modelling approaches. Logistic Regression is used in the documented fraud-classification workflow, while Decision Tree, Random Forest, and XGBoost are explored for customer repayment-risk prediction.

### APPROACH 1 – FRAUD DETECTION USING LOGISTIC REGRESSION

Fraud detection is formulated as a binary classification problem. The objective is to estimate whether a financial transaction belongs to the fraudulent or legitimate class.

**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm commonly used for binary classification. It estimates the probability that an observation belongs to a particular class by applying the logistic function to a weighted combination of input features.

In this project, Logistic Regression is used to classify financial transactions based on prepared transaction-related information. The model provides a baseline classification approach for examining fraudulent activity.

The fraud detection workflow incorporates SMOTE to address class imbalance and PCA for dimensionality reduction before evaluating the classification model.

**Model Evaluation**

The performance of the fraud detection model is evaluated using classification metrics, including:

- **Accuracy:** Measures the proportion of correctly classified transactions.
- **Precision:** Measures how many transactions identified as fraudulent are actually fraudulent.
- **Recall:** Measures how many of the actual fraudulent transactions are successfully identified.
- **F1-score:** Provides a balance between precision and recall.
- **ROC-AUC:** Measures the model's ability to distinguish between fraudulent and legitimate transactions across classification thresholds.

The evaluated Logistic Regression workflow achieved an ROC-AUC score of approximately **0.887**. This result indicates that the model demonstrated useful discrimination between the two transaction classes.

However, ROC-AUC alone does not determine whether the model is suitable for operational fraud detection. Precision and recall are also important because false alerts can create unnecessary investigations, while missed fraudulent transactions can result in financial losses.

### APPROACH 2 – CUSTOMER REPAYMENT-RISK PREDICTION

The second workflow focuses on predicting potential repayment difficulties using historical customer financial and payment information.

Unlike transaction fraud detection, this task examines customer repayment behaviour rather than determining whether an individual transaction is fraudulent.

Three machine learning algorithms are explored to compare their approaches to classification.

**Decision Tree**

A Decision Tree is a supervised learning algorithm that makes predictions by splitting observations according to selected feature values. It creates a tree-like structure consisting of decision rules and terminal prediction nodes.

For repayment-risk prediction, the algorithm can identify combinations of financial and payment-related characteristics associated with different repayment outcomes.

One advantage of Decision Trees is their interpretability. The resulting decision rules can help explain how different attributes contribute to a classification.

**Random Forest**

Random Forest is an ensemble learning algorithm that combines predictions from multiple decision trees. Each tree is trained using a different sample of the training data and a subset of available features.

By combining multiple trees, Random Forest can capture more complex relationships and reduce the instability associated with relying on a single decision tree.

In this project, Random Forest is explored as an alternative for analysing customer repayment behaviour and predicting potential repayment risk.

**XGBoost**

XGBoost is a gradient-boosting algorithm that builds an ensemble of decision trees sequentially. Each new tree is trained to improve the errors made by the existing ensemble.

It is widely used for structured-data classification because it can capture nonlinear relationships and interactions between input features.

XGBoost is explored alongside Decision Tree and Random Forest to compare different modelling strategies for customer repayment-risk prediction.

**Model Comparison**

The repayment-risk workflow compares the three algorithms:

1. Decision Tree
2. Random Forest
3. XGBoost

The comparison is intended to examine differences in classification performance and identify which algorithm is more effective for the available repayment-related data.

The documented project work confirms that these three algorithms were compared. Exact numerical performance metrics for the repayment models are not included in the available project documentation and are therefore not reported here.

## RESULTS AND FINDINGS

The project demonstrates two applications of machine learning in financial risk analytics.

### Fraud Detection Findings

The fraud detection dataset contained 555,719 transaction records, including 2,145 identified fraudulent transactions.

The Logistic Regression workflow, incorporating SMOTE and PCA, achieved an ROC-AUC of approximately **0.887**.

This demonstrates the potential of combining class-imbalance handling and dimensionality reduction with supervised classification for identifying suspicious financial transactions.

The result also highlights why fraud detection requires careful evaluation. Since fraudulent transactions represent a small proportion of the dataset, overall accuracy alone may not provide a reliable indication of model performance.

### Repayment Prediction Findings

The repayment-risk workflow explored Decision Tree, Random Forest, and XGBoost using historical customer financial and payment information.

The purpose of comparing these algorithms was to investigate their ability to identify potential repayment difficulties and missed payments.

The three approaches provide different modelling perspectives: interpretable decision rules, ensemble-based classification, and gradient boosting. Their comparative performance should be assessed using the same evaluation dataset and classification metrics.

## CONCLUSION

This project investigates the application of machine learning to two important financial risk problems: fraudulent transaction detection and customer repayment-risk prediction.

For fraud detection, the project applies Logistic Regression alongside SMOTE and PCA to address class imbalance and support classification. The evaluated workflow achieved an ROC-AUC of approximately 0.887, demonstrating the potential of machine learning for distinguishing fraudulent transactions from legitimate financial activity.

For customer repayment-risk prediction, Decision Tree, Random Forest, and XGBoost are explored to examine historical financial and payment behaviour. This workflow focuses on identifying patterns associated with potential repayment difficulties and missed payments.

Together, these workflows demonstrate how machine learning techniques can support financial risk analysis through transaction classification and predictive assessment of customer repayment behaviour.

The project also highlights the importance of selecting appropriate evaluation metrics, handling imbalanced datasets, preparing financial features carefully, and interpreting predictions responsibly.

## TECHNOLOGIES USED

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Class Imbalance Handling:** SMOTE (Imbalanced-learn)
- **Dimensionality Reduction:** Principal Component Analysis (PCA)
- **Algorithms:** Logistic Regression, Decision Tree, Random Forest, XGBoost
- **Development Environment:** Jupyter Notebook
