# text-classification-NLP

# News Headline Text Classification

## Overview
This project implements a Machine Learning model that automatically classifies news headlines into predefined categories using Natural Language Processing (NLP) techniques. The system processes raw text data, extracts meaningful features, and predicts the most relevant topic for each headline.

---

## Categories
The model is trained to classify headlines into the following categories:

- COMEDY  
- SPORTS  
- CRIME  
- EDUCATION  

---

## Dataset
**Name:** News Category Dataset  
**Format:** JSON  

Each record contains:

- **headline:** Text of the news headline  
- **category:** Corresponding news category label  

---

## Project Workflow

### 1. Data Preparation
- Filtered dataset to keep only selected categories  
- Balanced the dataset across classes  
- Encoded categorical labels into numeric values  

### 2. Text Preprocessing
- Convert text to lowercase  
- Remove punctuation  
- Remove stopwords  
- Clean and normalize tokens  

### 3. Feature Extraction
Bag-of-Words representation using **CountVectorizer** with n-grams:

- Unigram (single words)  
- Bigram (word pairs)  
- Trigram (up to three-word sequences)  

### 4. Model Selection
**Algorithm:** Multinomial Naive Bayes  

Chosen because it:

- Performs well for text classification  
- Is computationally efficient  
- Handles high-dimensional sparse data  
- Works effectively with count-based features  

### 5. Model Pipeline
A Scikit-learn Pipeline integrates preprocessing and classification:



---

## Train-Test Split
- 80% Training Data  
- 20% Testing Data  
- Stratified sampling to preserve class distribution  

---

## Evaluation Metrics
Model performance is evaluated using:

- Precision  
- Recall  
- F1-Score  
- Accuracy  

---

## Requirements

**Python Version:** Python 3.x  

### Libraries Used

- pandas  
- numpy  
- scikit-learn  

Install dependencies:

```bash
pip install pandas numpy scikit-learn
