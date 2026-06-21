# 🤖 Sentiment Analysis using RNN, LSTM & GRU

## 📌 Project Overview

This project is a Deep Learning based **Sentiment Analysis System** that classifies text reviews into **Positive** or **Negative** sentiments.

The project explores different **Recurrent Neural Network (RNN) architectures** for Natural Language Processing tasks:

- Simple RNN
- LSTM (Long Short-Term Memory)
- GRU (Gated Recurrent Unit)

The models were trained and evaluated to understand how different sequential learning architectures perform on text classification.

The best-performing model was selected for final sentiment prediction.

The complete pipeline includes:

- Text preprocessing
- Tokenization
- Sequence padding
- Training deep learning models
- Model evaluation
- Sentiment prediction


---

# 🎯 Objective

The objective of this project is to build a Deep Learning based NLP system that can automatically analyze text reviews and classify them into positive or negative sentiment categories.

The project focuses on understanding sequential text patterns using different RNN-based architectures.


---

# 🛠️ Technologies Used

## Programming Language

- Python


## Deep Learning Frameworks

- TensorFlow
- Keras


## NLP Libraries

- NLTK
- Tokenizer
- Text preprocessing techniques


## Data Processing

- NumPy
- Pandas


## Visualization

- Matplotlib


---

# 🧠 Deep Learning Models Explored

## 1. Simple RNN

A basic Recurrent Neural Network model used to learn sequential dependencies in text data.

Advantages:
- Simple architecture
- Faster training

Limitations:
- Struggles with long-term dependencies due to vanishing gradient problem


---

## 2. LSTM (Long Short-Term Memory)

LSTM is an improved version of RNN designed to remember important information for longer sequences.

Advantages:

- Handles long-term dependencies
- Reduces vanishing gradient issues
- Effective for text classification tasks


---

## 3. GRU (Gated Recurrent Unit)

GRU is another variant of RNN that provides similar benefits as LSTM with a simpler architecture.

Advantages:

- Fewer parameters
- Faster training
- Efficient sequence learning


---

# 🔄 Project Workflow

Input Text

  ↓

Text Cleaning

  ↓

Lowercasing

  ↓

Removing Special Characters

  ↓

Stopword Removal

  ↓

Stemming

  ↓

Tokenization

  ↓

Sequence Padding

  ↓

RNN / LSTM / GRU Models

  ↓

Model Evaluation

  ↓

Best Model Selection

  ↓

Sentiment Prediction



---

# 🧹 Data Preprocessing

The text data is processed using the following steps:

- Convert text into lowercase
- Remove unwanted characters
- Remove stopwords
- Apply stemming
- Convert words into numerical sequences using tokenizer
- Apply padding to maintain fixed input length


---

# 🏗️ Model Architecture


General architecture:


Input Layer

 ↓

Embedding Layer

 ↓

RNN / LSTM / GRU Layer

 ↓

Dense Layer

 ↓

Sigmoid Activation

 ↓

Binary Classification Output

(Positive / Negative)



---

# 📊 Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix


🔮 Future Improvements
Deploy model on cloud platforms
Create a complete web application
Improve accuracy using Bidirectional LSTM
Experiment with Transformer models
Add multilingual sentiment analysis
Add real-time review analysis


👩‍💻 Author

Shreya

Electronics & Computer Science Engineering Student

⭐ Conclusion

This project demonstrates the application of Deep Learning and Natural Language Processing techniques for sentiment classification.

By experimenting with multiple RNN-based architectures such as RNN, LSTM, and GRU, the project provides insights into sequential learning models and their effectiveness in text analysis.
