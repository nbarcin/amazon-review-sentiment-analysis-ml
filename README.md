# ⭐ Amazon Review Sentiment Analysis with Machine Learning

This project performs sentiment analysis on Amazon product reviews using natural language processing (NLP) and machine learning techniques.

---

## 📊 Project Overview

Customer reviews contain valuable insights about products and user experiences. In this project, we analyze Amazon electronics reviews and classify them as **positive** or **negative**.

To simplify the problem, we convert it into a binary classification task:
- 1-star reviews → Negative (0)
- 5-star reviews → Positive (1)

---

## 📁 Dataset

The dataset used in this project:

🔗 https://www.kaggle.com/datasets/nihalba/amazon-reviews-electronics-5

It contains:
- Review text
- Rating scores

Preprocessing steps:
- Removed neutral reviews (3 stars)
- Converted ratings into binary classes (0 and 1)

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLP (Text Preprocessing)
- CountVectorizer (Bag of Words)

---

## ⚙️ Workflow

1. Data Cleaning
2. Text Preprocessing
   - Lowercasing
   - Removing punctuation & numbers
   - Tokenization & Lemmatization
3. Feature Extraction
   - CountVectorizer
4. Model Training
5. Model Evaluation
6. Model Comparison

---

## 🧠 Models Evaluated

- Logistic Regression
- LinearSVC
- Multinomial Naive Bayes
- Gradient Boosting
- AdaBoost
- Random Forest
- Decision Tree
- Bernoulli Naive Bayes
- K-Nearest Neighbors

---

## 🚀 Results

| Model | Accuracy |
|------|--------|
| **LinearSVC** | **~94%** |
| Logistic Regression | ~93.7% |


👉 Linear models performed best due to the high-dimensional sparse nature of text data.

---

## 🎯 Key Insights

- Linear models (LinearSVC, Logistic Regression) perform exceptionally well on text data
- Proper text preprocessing significantly improves performance
- Tree-based models are less effective for high-dimensional sparse text features

---

## 🔮 Future Improvements

- TF-IDF Vectorization
- Hyperparameter tuning
- Deep Learning models (LSTM, GRU)
- Transformer models (BERT)
- Deployment with Streamlit / Hugging Face

---

## 📌 About Me

This project is part of my machine learning and NLP portfolio, where I build end-to-end data science solutions.

🔗 Kaggle: https://www.kaggle.com/nihalba  
🔗 GitHub: https://github.com/nbarcin

---
