
# SMS Spam Detection and Classification

## Project Overview

This project aims to classify SMS messages as spam or ham using Natural Language Processing (NLP) and Machine Learning techniques.

The project was developed as part of the Data Science course.

## Team Members

- Zuhal İKİNCİ
- Emine Nisa TİRYAKİ

## Dataset

The SMS Spam Collection Dataset was obtained from Kaggle.

- Original dataset: 5,572 messages
- Cleaned dataset: 5,169 messages
- Ham messages: 4,516
- Spam messages: 653
- Dataset used for model development: 5,157 messages

Dataset source:
https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset

## Project Workflow

1. Importing Libraries
2. Loading the Dataset
3. Dataset Overview
4. Data Cleaning
5. Exploratory Data Analysis (EDA)
6. Statistical Hypothesis Testing
7. Text Preprocessing and Tokenization
8. Train-Test Split
9. TF-IDF Vectorization
10. Model Training
11. Model Evaluation
12. Cross-Validation
13. SMS Prediction

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

## Machine Learning Models

- Multinomial Naive Bayes
- Logistic Regression

## Model Performance

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Naive Bayes | 97.38% | 100% | 78.91% | 88.21% |
| Logistic Regression | 96.80% | 100% | 74.22% | 85.20% |

## Cross-Validation Results

Five-fold stratified cross-validation was performed on the training dataset.

| Model | Mean Accuracy | Mean F1-score |
|---|---|---|
| Naive Bayes | 96.48% | 83.46% |
| Logistic Regression | 96.51% | 83.62% |

## Key Findings

- The dataset is imbalanced.
- Spam messages are generally longer than ham messages.
- Hypothesis testing revealed a statistically significant difference in message lengths.
- Naive Bayes performed better on the held-out test set.
- Both models achieved similar cross-validation performance.

## Project Structure

- sms_spam.ipynb: Main Jupyter Notebook
- spam.csv: SMS dataset
- requirements.txt: Required Python libraries
- README.md: Project documentation
- .gitignore: Git ignore configuration

## Installation and Usage

Clone the repository:

    git clone https://github.com/zuhalikinci/sms-spam-detection-project.git

Navigate to the project directory:

    cd sms-spam-detection-project

Create a virtual environment:

    python -m venv .venv

Activate the virtual environment on Windows:

    .venv\Scripts\activate

Install the required libraries:

    pip install -r requirements.txt

Launch Jupyter Notebook:

    jupyter notebook

Open sms_spam.ipynb and run all cells in order.

## Limitations

The dataset is imbalanced and mainly contains English SMS messages. Some spam messages were incorrectly classified as ham.

## Conclusion

The results demonstrate that NLP and machine learning techniques can effectively classify SMS messages as spam or ham. Further improvements could include hyperparameter optimization, multilingual datasets and additional classification algorithms.
