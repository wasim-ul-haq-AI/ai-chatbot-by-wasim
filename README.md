# 🤖 AI Chatbot by Wasim

## 📌 Project Overview

This project is a **basic AI-based Chatbot** built using **Natural Language Processing (NLP)** techniques in Python. The chatbot uses a dataset of predefined questions and answers to respond intelligently to user queries.

It is designed to simulate a ChatGPT-like experience using a simple but effective **retrieval-based approach**.

---

## 🚀 Features

* ChatGPT-like conversational interface (Streamlit UI)
* Dataset-based question-answer system
* NLP technique using TF-IDF Vectorization
* Cosine Similarity for finding best matching answers
* Continuous conversation support
* Lightweight and fast response system

---

## 📊 Dataset Description

The dataset contains **300+ Q&A pairs**:

* 100 Questions about Artificial Intelligence (AI)
* 100 Questions about Machine Learning (ML)
* 100 Questions about Natural Language Processing (NLP)

Each entry consists of:

* **Question** column
* **Answer** column

---

## 🛠️ Technologies Used

* Python 🐍
* Streamlit 🎈
* Pandas 📊
* Scikit-learn 🤖
* NLP (TF-IDF + Cosine Similarity)

---

## ⚙️ How It Works

1. User enters a question
2. The chatbot converts text into numerical vectors using TF-IDF
3. Cosine similarity is calculated between user input and dataset questions
4. The most similar question is selected
5. The corresponding answer is displayed

---

## 📁 Project Structure

```
AI Chatbot Project
│
├── chatbot.ipynb              # Jupyter Notebook version
├── chatbot (1).ipynb          # Backup notebook
├── ai_ml_nlp_dataset.csv      # Dataset (AI, ML, NLP Q&A)
├── clean_dataset.csv          # Cleaned dataset
└── README.md                  # Project documentation
```

---

## 📦 Installation

```bash
pip install streamlit pandas scikit-learn
```

---

## ▶️ How to Run

```bash
streamlit run app.py
```

---

## 📌 Future Improvements

* Upgrade to BERT / Transformer-based NLP model
* Add voice input/output
* Improve dataset size for better accuracy
* Deploy online using Streamlit Cloud
* Add memory-based conversation system

---

## 👨‍💻 Author

**Wasim Ul Haq**

---

## 🌟 Project Goal

The goal of this project is to understand the basics of NLP, machine learning, and chatbot development using a simple dataset-based approach before moving to advanced AI models.

---

⭐ If you like this project, feel free to star the repository on GitHub!
