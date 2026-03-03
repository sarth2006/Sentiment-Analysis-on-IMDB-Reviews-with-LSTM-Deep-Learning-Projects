# 🎬 Sentiment Analysis on IMDB Reviews with LSTM

This project implements a deep learning-based sentiment analysis model
using an LSTM (Long Short-Term Memory) network to classify IMDB movie
reviews as positive or negative.

The project was developed as part of a Kaggle-based deep learning
workflow, focusing on text preprocessing, sequence modeling, and binary
classification.

------------------------------------------------------------------------

## 📌 Project Overview

The IMDB dataset contains labeled movie reviews for sentiment
classification. Since textual data is sequential and context-dependent,
an LSTM network is used to capture long-term dependencies in review
sequences.

The system performs:

-   Text preprocessing and tokenization\
-   Sequence padding\
-   Embedding-based text representation\
-   LSTM-based sentiment classification\
-   Model evaluation on test data

------------------------------------------------------------------------

## 🧠 Methodology

### 1️⃣ Data Preprocessing

-   Tokenization of review text
-   Vocabulary construction
-   Conversion of text to integer sequences
-   Padding sequences to fixed length

### 2️⃣ Model Architecture

-   Embedding Layer\
-   LSTM Layer\
-   Dense Output Layer with Sigmoid activation

### 3️⃣ Training

-   Binary Cross-Entropy loss\
-   Adam optimizer\
-   Train-validation split

### 4️⃣ Evaluation

-   Accuracy metric\
-   Loss and accuracy visualization

------------------------------------------------------------------------

## 🛠 Tech Stack

-   Python\
-   TensorFlow / Keras\
-   NumPy\
-   Matplotlib\
-   Pandas

------------------------------------------------------------------------

## 📂 Project Structure

    Sentiment_Analysis_IMDB_LSTM/
    │
    ├── notebooks/
    │   └── imdb_lstm.ipynb
    │
    ├── data/
    │   └── (IMDB dataset)
    │
    ├── requirements.txt
    ├── README.md
    └── .gitignore

------------------------------------------------------------------------

## ▶ How to Run

1.  Install dependencies:

``` bash
pip install -r requirements.txt
```

2.  Ensure the IMDB dataset is available (via Kaggle or local upload).

3.  Run the notebook:

``` bash
jupyter notebook
```

------------------------------------------------------------------------

## ⚠ Kaggle API Setup (Important)

This project requires downloading datasets from Kaggle.

### How to Configure Kaggle API

1.  Download `kaggle.json` from your Kaggle account.
2.  Create a `.kaggle` folder in your home directory.
3.  Move the file:

``` bash
mkdir ~/.kaggle
mv kaggle.json ~/.kaggle/
chmod 600 ~/.kaggle/kaggle.json
```

------------------------------------------------------------------------

## 🎯 Project Objective

-   Apply deep learning to NLP sentiment classification\
-   Understand sequence modeling with LSTM networks\
-   Implement end-to-end text preprocessing and training pipeline

------------------------------------------------------------------------

## 📎 Notes

-   This project is intended for educational and experimentation
    purposes.
-   No production deployment or API integration is implemented.

------------------------------------------------------------------------

## 👤 Author

Sarth Kaushik\
IIT Delhi
