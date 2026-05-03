# 📧 Spam Message Detection using NLP

## 🔹 Project Overview
This project is an NLP-based machine learning system that classifies messages as **Spam** or **Not Spam (Ham)**. It uses text preprocessing and TF-IDF feature extraction to convert textual data into numerical form and applies a Naive Bayes algorithm for classification.

---

## 🔹 Problem Statement
With the increasing use of digital communication, spam messages and emails have become a major issue. This project aims to automatically detect spam messages using Natural Language Processing (NLP) techniques.

---

## 🔹 Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- TF-IDF Vectorizer

---

## 🔹 Dataset
- Real-world email/message dataset
- Contains labeled data:
  - **1 → Spam**
  - **0 → Not Spam**

---

## 🔹 Methodology

### 1. Data Loading
- Loaded dataset using Pandas

### 2. Data Preprocessing (NLP)
- Converted text to lowercase  
- Removed punctuation  
- Removed stopwords  
- Tokenized text  

### 3. Feature Extraction
- Used **TF-IDF Vectorizer**
- Converted text into numerical features  

### 4. Train-Test Split
- Split dataset into training (80%) and testing (20%)

### 5. Model Training
- Used **Multinomial Naive Bayes**
- Trained model on processed data  

### 6. Model Evaluation
- Accuracy Score  
- Confusion Matrix  

### 7. Prediction System
- Input → Clean → TF-IDF → Predict → Output  

---

## 🔹 Results
- Achieved approximately **97% accuracy**
- Model performs well in detecting spam messages

---

## 🔹 Example
