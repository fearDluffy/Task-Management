🧠 NLP Text Classification Model (Disaster Tweets)
📌 Project Overview

Unstructured text data such as tweets, emails, chats, surveys, and social media posts is generated at massive scale every day. Extracting meaningful insights from this data is challenging due to its unstructured nature.

Text classification is a fundamental supervised machine learning task in Natural Language Processing (NLP) that involves assigning predefined categories to text documents. This project focuses on building an NLP-based text classification model to identify whether a tweet is related to a real disaster or not.

🎯 Problem Statement

Given a tweet, predict whether it refers to a real disaster (1) or not a disaster (0) using machine learning techniques.

This project is based on the Kaggle dataset
“Natural Language Processing with Disaster Tweets”.

📊 Dataset Description

Training set: 7,613 labeled tweets

Test set: 3,263 unlabeled tweets

Target variable:

1 → Disaster-related tweet

0 → Non-disaster tweet

Each tweet may include:

Text

Keyword (optional)

Location (optional)

🔍 Exploratory Data Analysis (EDA)
1️⃣ Class Distribution

Non-disaster tweets: 4,342 (57%)

Disaster tweets: 3,271 (43%)

📌 The dataset is reasonably balanced, so no resampling techniques (e.g., SMOTE) were applied.

2️⃣ Missing Values

~2,500 missing values in location

61 missing values in keyword

3️⃣ Tweet Length Analysis
Metric	Disaster Tweets	Non-Disaster Tweets
Avg. words	15.17	14.70
Avg. characters	108.1	95.7

📌 Disaster-related tweets tend to be longer and more descriptive.

🧹 Text Preprocessing

Before model training, the text data was cleaned and standardized using the following steps:

✔ Text Cleaning

Removal of punctuation, URLs, hashtags, and special characters

Lowercasing text

Removing extra whitespaces

Handling slangs and abbreviations

✔ NLP Processing

Stop-word removal (NLTK English stopwords)

Stemming – trimming word suffixes

Lemmatization – converting words to base form

🔢 Text Vectorization

Machine learning models require numerical input, so text data was transformed into vectors using the following techniques:

1️⃣ Bag of Words (BoW)

Count Vectorizer – word frequency counts

TF-IDF Vectorizer – balances word importance across corpus

2️⃣ Word Embeddings

Word2Vec

Captures semantic and syntactic relationships

Overcomes BoW limitations of ignoring context

📌 Dataset was split into:

Training set: 80%

Test set: 20%

🤖 Machine Learning Models

The following supervised learning models were trained and evaluated:

✔ Logistic Regression

Strong baseline model for text classification

Efficient and interpretable

✔ Naive Bayes

Probabilistic classifier based on Bayes’ Theorem

Performs well on text data due to word independence assumptions

Model performance was evaluated on the test dataset using predicted labels.

📈 Results & Observations

TF-IDF generally performed better than raw count vectors

Naive Bayes showed strong baseline performance

Logistic Regression provided stable and interpretable results

⚙️ Technologies Used

Programming Language: Python

Libraries:

NumPy, Pandas

Scikit-learn

NLTK, Gensim

Environment: Jupyter Notebook

🚀 Future Enhancements

Implement SVM, XGBoost, and ensemble models

Apply hyperparameter tuning (GridSearchCV)

Use advanced embeddings like GloVe, FastText

Fine-tune transformer-based models (BERT)

Deploy model using Flask / Streamlit

👨‍💻 Author

Ankit Kumar
B.Tech CSE | Machine Learning & NLP Enthusiast

📌 License

This project is intended for educational and research purposes.




