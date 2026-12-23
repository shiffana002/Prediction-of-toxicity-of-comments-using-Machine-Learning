# Prediction-of-toxicity-of-comments-using-Machine-Learning
# Toxic Tweet Detection Using Machine Learning

## 📌 Project Overview

This project focuses on detecting toxic and non-toxic tweets using Machine Learning techniques. It analyzes the text content of tweets and classifies them into two categories:

- **0 – Non-Toxic**
- **1 – Toxic**

The project uses Natural Language Processing (NLP) techniques to clean and process tweet data and applies the Multinomial Naive Bayes algorithm for classification.

## 🎯 Objectives

- To identify toxic content in social media tweets.
- To preprocess and clean text data.
- To convert text into numerical features using TF-IDF.
- To train a Machine Learning classification model.
- To predict whether a given tweet is toxic or non-toxic.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- NLTK
- Scikit-learn

## 📂 Dataset Description

The project uses a balanced tweet dataset named `FinalBalancedDataset.csv`.

**Dataset details:**
- Total records: 56,745
- Input column: Tweet
- Target column: Toxicity
- Classification: Binary classification (Toxic / Non-Toxic)

## ⚙️ Project Workflow

1. **Data Collection:** Load the tweet dataset using Pandas.
2. **Data Preprocessing:** Clean the tweets by removing unwanted characters and applying tokenization and lemmatization.
3. **Feature Extraction:** Convert text into numerical features using TF-IDF Vectorization.
4. **Data Splitting:** Divide the dataset into training and testing sets.
5. **Model Training:** Train the Multinomial Naive Bayes classification model.
6. **Model Evaluation:** Evaluate the model using the ROC curve and ROC-AUC score.
7. **Prediction:** Test the model with new tweet text.

## 🤖 Machine Learning Algorithm

**Multinomial Naive Bayes**

Multinomial Naive Bayes is a classification algorithm commonly used for text classification tasks. It predicts whether a tweet belongs to the toxic or non-toxic category based on its extracted text features.

## 📊 Model Evaluation

The model uses the following evaluation technique:

- ROC Curve
- ROC-AUC Score

## 🚀 How to Run the Project

1. Clone this repository:

   `git clone YOUR_REPOSITORY_URL`

2. Install the required libraries:

   `pip install pandas numpy matplotlib nltk scikit-learn`

3. Download the dataset (`FinalBalancedDataset.csv`) and place it in the project folder.

4. Open the Jupyter Notebook:

   `jupyter notebook`

5. Run the notebook cells step by step.

## 🔮 Future Improvements

- Improve model accuracy using advanced Machine Learning algorithms.
- Implement a user-friendly web application.
- Test the model with real-time social media text.
- Explore deep learning techniques for better text classification.


