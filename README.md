# 📧 Spam Classifier using NLP and Logistic Regression

This repository contains a simple, yet effective Machine Learning pipeline to classify emails or SMS messages as **Spam** or **Not Spam (Ham)**. It uses Natural Language Processing (NLP) techniques for text cleaning and a Logistic Regression model for classification.

---

## 🚀 Features

* **Text Preprocessing:** Cleans raw message text by removing special characters, converting to lowercase, removing English stopwords, and applying stemming.
* **Feature Extraction:** Uses TF-IDF (Term Frequency-Inverse Document Frequency) to convert text into numerical features.
* **Machine Learning Model:** Implements a Logistic Regression classifier using `scikit-learn`.
* **Inference Function:** Includes a built-in `predict_email()` function to easily test new, unseen messages.

---

## 🛠️ Prerequisites and Dependencies

Make sure you have Python 3.x installed. You will need the following Python libraries:

* `pandas`
* `nltk`
* `scikit-learn`

You can install them via pip:

```bash
pip install pandas nltk scikit-learn
