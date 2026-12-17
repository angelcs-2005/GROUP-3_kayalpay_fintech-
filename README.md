# GROUP-3_kayalpay_fintech-
## Project Work Allocation

The project work has been divided among seven members across three major components: Credit Scoring, UPI Fraud Detection and AML, and Complaint Classification using NLP.

### Member 1 – Credit Scoring: Data Preparation
- Loading and understanding loan application datasets.
- Data cleaning and preprocessing.
- Identification and prevention of data leakage.
- Feature engineering.
- Preparation of time-based training and validation datasets.

### Member 2 – Credit Scoring: Machine Learning
- Implementation of Logistic Regression and Gradient Boosting models.
- Model training and performance evaluation.
- AUC, Gini, KS statistic and decile analysis.
- Probability calibration.
- Profitability-based credit approval threshold selection.

### Member 3 – Credit Scoring: Deep Learning and Evaluation
- Development of a Deep Neural Network model.
- Comparison of machine learning and deep learning models.
- Fairness and bias analysis.
- Generation of model reason codes.
- Population Stability Index (PSI) analysis.
- Development and testing of the credit scoring API.

### Member 4 – UPI Fraud Detection: Data Preparation and Supervised Learning
- Loading, exploration and preprocessing of UPI transaction data.
- Development of historical transaction-based features.
- Handling class imbalance.
- Implementation of a supervised Gradient Boosting model.
- Evaluation of fraud detection performance.

### Member 5 – UPI Fraud Detection: Unsupervised Learning and AML
- Development of an Autoencoder model.
- Implementation of Isolation Forest.
- Comparison of supervised and unsupervised approaches.
- Evaluation using Precision@K and Recall@K.
- Operational cost analysis.
- Implementation of AML structuring detection rules.

### Member 6 – Complaint Classification: Traditional NLP
- Loading and exploration of complaint datasets.
- Text cleaning and preprocessing while preserving Hinglish and Manglish expressions.
- TF-IDF vectorisation.
- Implementation of Logistic Regression.
- Evaluation using Macro-F1 score and confusion matrix.

### Member 7 – Complaint Classification: Deep Learning and Evaluation
- Development of an embedding-based deep learning model using BiLSTM, GRU or 1-D CNN.
- Model comparison and evaluation.
- Implementation of P1, P2 and P3 complaint priority routing.
- Optimisation of P1 complaint recall.
- Analysis of misclassified complaints.
- Generation of final test predictions.
- Development of an optional FAQ chatbot.

## Dataset Allocation

| Project Component | Dataset |
|---|---|
| Credit Scoring | `loan_applications_train.csv`, `loan_applications_test.csv` |
| UPI Fraud Detection and AML | `upi_transactions.csv.gz` |
| Complaint Classification | `complaints_train.csv`, `complaints_test.csv` |

## Project Deliverables
- Three Jupyter notebooks covering all project components.
- Model evaluation and comparison.
- Required prediction submission files.
- Credit scoring API and tests.
- Model card.
- Two-page CRO memo.
- Final project presentation.
