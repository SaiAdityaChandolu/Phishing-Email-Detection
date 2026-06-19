# Phishing Email Detection System using NLP and Machine Learning

## Overview

This project focuses on detecting phishing emails using Natural Language Processing (NLP) and Machine Learning techniques. The system classifies emails as either **Phishing** or **Legitimate** by analyzing email content and engineered features. The objective is to help users identify potentially malicious emails and improve cybersecurity awareness.

## Features

* Detection of phishing and legitimate emails
* NLP-based text processing using TF-IDF Vectorization
* Feature engineering using email characteristics
* Machine Learning model training and evaluation
* Real-time prediction through a deployed web application
* Interactive user interface built with Gradio
* Deployment on Hugging Face Spaces

## Dataset

The model was trained using a combination of seven publicly available email datasets:

* CEAS_08
* Enron
* Ling
* Nazario
* Nigerian Fraud
* SpamAssassin
* Phishing Email Dataset

The combined dataset contains both phishing and legitimate emails, enabling the model to learn diverse email patterns.

## Data Preprocessing

The following preprocessing steps were applied:

* Handling missing values
* Removing duplicate records
* Combining datasets
* Shuffling and re-indexing records
* Text cleaning and normalization
* URL extraction and analysis

## Feature Engineering

Several features were created to improve model performance:

* Email text content
* URL count
* URL presence indicator
* Subject length
* Body length
* Word count
* Exclamation count
* Capital letter count

## Machine Learning Models

The following algorithms were implemented and compared:

### Logistic Regression

* Fast and interpretable model
* Effective for text classification problems
* Provides feature importance through coefficients

### Random Forest

* Ensemble learning algorithm
* Captures complex patterns in data
* Reduces overfitting through multiple decision trees

## Evaluation Metrics

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Cross Validation

## Key Findings

* Words such as **account**, **bank**, **payment**, and **verification** were strong phishing indicators.
* Technical and workplace-related terms such as **python**, **linux**, **project**, and **thanks** were commonly associated with legitimate emails.
* Logistic Regression demonstrated strong performance due to the effectiveness of TF-IDF features.
* Combining multiple datasets improved model generalization and robustness.

## Deployment

The trained model was deployed using:

* Gradio
* Hugging Face Spaces

Users can paste email content into the web application and receive an instant prediction indicating whether the email is phishing or legitimate.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Natural Language Processing (NLP)
* TF-IDF Vectorization
* Logistic Regression
* Random Forest
* Gradio
* Hugging Face Spaces

## Future Enhancements

* Integration of BERT and RoBERTa models
* Email header analysis
* Sender reputation verification
* URL reputation analysis
* Real-time email client integration
