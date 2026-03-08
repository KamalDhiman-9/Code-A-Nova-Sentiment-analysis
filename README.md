# Code-A-Nova-Sentiment-analysis
These are my first month projects as a intern in Code-a-Nova
# 💬 Sentiment Analysis System
### NLP Project | Opinion Mining using Machine Learning & Python

---

## 📌 Project Overview

A **Sentiment Analysis System** is an AI application that analyzes text data — such as
reviews, customer feedback, or social media posts — to determine the underlying sentiment.

This project covers the full pipeline:
- ✅ Text data collection & exploration
- ✅ NLP-based text preprocessing
- ✅ Feature extraction using TF-IDF
- ✅ Training & comparing multiple ML models
- ✅ Real-time sentiment prediction on custom input

**Output:** Classifies any text as 😊 **Positive**, 😞 **Negative**, or 😐 **Neutral**

---

## 📁 Project Structure

```
sentiment-analysis/
│
├── sentiment_analysis.py          ← Main Python script (full pipeline)
│
├── sentiment_distribution.png     ← Generated: class balance chart
├── confusion_matrix.png           ← Generated: prediction accuracy grid
├── model_comparison.png           ← Generated: all models side-by-side
│
└── sentiment_README.md            ← This file
```

---

## ⚙️ Requirements & Installation

### Python Version
Python 3.8 or higher is recommended.

### Install Dependencies
```bash
pip install pandas numpy scikit-learn nltk matplotlib seaborn
```

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical operations |
| `scikit-learn` | ML models, TF-IDF, evaluation metrics |
| `nltk` | Tokenization, stopwords, lemmatization |
| `matplotlib` | Plotting charts and graphs |
| `seaborn` | Enhanced visualizations (heatmaps) |

---

## ▶️ How to Run

### 1. Run the full pipeline
```bash
python sentiment_analysis.py
```

### 2. Predict on your own text (Interactive Mode)
Open `sentiment_analysis.py`, scroll to the bottom and uncomment:
```python
interactive_mode()
```
Then run the script and type any text to get instant predictions!

### 3. Use your own dataset
Replace the sample data section with:
```python
df = pd.read_csv("your_dataset.csv")
# Required columns: 'text' and 'sentiment'
# Sentiment values must be: 'positive', 'negative', or 'neutral'
```

---

## 🧠 How It Works — Full NLP Pipeline

```
 Raw Text Input (review / tweet / feedback)
          │
          ▼
 ┌─────────────────────────┐
 │   TEXT PREPROCESSING    │
 │  • Lowercase            │
 │  • Remove URLs/mentions │
 │  • Remove punctuation   │
 │  • Tokenization         │
 │  • Remove stopwords     │
 │  • Lemmatization        │
 └────────────┬────────────┘
              │
              ▼
 ┌─────────────────────────┐
 │   FEATURE EXTRACTION    │
 │  • TF-IDF Vectorizer    │
 │  • Unigrams + Bigrams   │
 │  • Top 5000 features    │
 └────────────┬────────────┘
              │
              ▼
 ┌─────────────────────────┐
 │   ML CLASSIFICATION     │
 │  • Logistic Regression  │
 │  • Naive Bayes          │
 │  • Linear SVM           │
 └────────────┬────────────┘
              │
              ▼
     😊 Positive
     😞 Negative
     😐 Neutral
```

---

## 🔑 Key Concepts Explained (Beginner-Friendly)

| Concept | What It Means |
|---------|---------------|
| **Tokenization** | Breaking a sentence into individual words or tokens |
| **Stopwords** | Very common words removed before analysis (e.g., "the", "is", "a") |
| **Lemmatization** | Reducing words to their base/root form ("running" → "run") |
| **TF-IDF** | A score that reflects how important a word is in a document |
| **Unigram** | A single word feature (e.g., "great") |
| **Bigram** | A two-word feature (e.g., "not good") — captures negation |
| **Logistic Regression** | A model that predicts the probability of each sentiment class |
| **Naive Bayes** | A fast probabilistic classifier — works very well for text |
| **Linear SVM** | Finds the best decision boundary between sentiment classes |
| **Confusion Matrix** | A grid showing how many predictions were correct vs wrong |
| **Precision** | Out of all predicted positives, how many were actually positive? |
| **Recall** | Out of all actual positives, how many did the model find? |
| **F1-Score** | Harmonic mean of Precision and Recall — overall balance metric |

---

## 📊 Expected Results

| Model | Expected Accuracy |
|-------|-----------------|
| Logistic Regression | ~90 – 95% |
| Naive Bayes | ~85 – 92% |
| Linear SVM | ~90 – 96% |

> **Note:** Accuracy improves significantly with larger, real-world datasets.

---

## 💡 Example Predictions

| Input Text | Predicted Sentiment |
|------------|-------------------|
| "This product is absolutely amazing! I love it." | 😊 Positive |
| "Terrible quality, broke after one day. Waste of money." | 😞 Negative |
| "It works as described. Nothing special, nothing bad." | 😐 Neutral |
| "Worst experience ever! I want a refund immediately." | 😞 Negative |
| "Decent value for the price. Would consider buying again." | 😐 Neutral |

---

## 🚀 Ideas to Extend This Project

1. **Larger Dataset** — Use IMDB (50K reviews) or Sentiment140 (Twitter) from Kaggle
2. **Deep Learning** — Replace TF-IDF + ML with LSTM or BERT transformer for higher accuracy
3. **Web App** — Build a Flask or Streamlit browser-based interface
4. **Aspect-Based Sentiment** — Detect sentiment for specific aspects like price, quality, delivery
5. **Real-Time Tweets** — Connect to the Twitter/X API and analyze live tweets
6. **Multilingual** — Extend to support Hindi, Spanish, or other languages

---

## 🐛 Common Issues & Fixes

| Problem | Cause | Fix |
|---------|-------|-----|
| `ModuleNotFoundError` | Library not installed | Run `pip install <module_name>` |
| NLTK `LookupError` | Missing NLTK data | The script auto-downloads; check internet connection |
| Low accuracy | Too little training data | Use a larger real-world dataset |
| `UnicodeDecodeError` | CSV encoding issue | Add `encoding='utf-8'` when reading CSV |
| Slow performance | Large dataset | Reduce `max_features` in TfidfVectorizer |

---

## 📚 Learn More

- [NLTK Documentation](https://www.nltk.org/)
- [Scikit-learn Text Feature Extraction](https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction)
- [IMDB Dataset on Kaggle](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)
- [Sentiment140 Twitter Dataset](https://www.kaggle.com/datasets/kazanova/sentiment140)

---

*Built with ❤️ using Python, NLTK, and Scikit-learn*
