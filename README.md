## 📌 **Project Overview**

This project builds a **Spam Message Classification system** using Natural Language Processing (NLP) and Machine Learning.
The goal is to classify whether a message is **spam** or **ham (not spam)** using:

* **TF-IDF Vectorization**
* **Support Vector Machine (SVM)**
* **Random Forest Classifier**

The project includes **data cleaning, text preprocessing, TF-IDF feature extraction, model training, performance evaluation**, and comparison between classifiers.

---

## 🗂️ **Repository Structure**

```
spam-message-classification-tfidf-svm-rf/
│── Spam_Classification_EDA_and_Modeling.ipynb
│── dataset/
│── visuals/
│── README.md
```

---

## 🛠️ **Technologies Used**

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/Numpy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/TFIDF-4B8BBE?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/SVM-800000?style=for-the-badge&logo=opencv&logoColor=white"/>
<img src="https://img.shields.io/badge/Random Forest-228B22?style=for-the-badge&logo=treehouse&logoColor=white"/>
<img src="https://img.shields.io/badge/NLP-000000?style=for-the-badge&logo=tensorflow&logoColor=white"/>
</p>

---

# 🔍 **Exploratory Data Analysis (EDA)**

The dataset was analyzed to understand:

### ✔ Spam vs Ham distribution

* Count plots
* Class imbalance detection

### ✔ Text Characteristics

* Word count distribution
* Message length variation
* Common spam/ham keywords

### ✔ Data Cleaning

Cleaning performed includes:

* Lowercasing
* Removing punctuation
* Removing numbers
* Stopword removal
* Lemmatization / Stemming (if applied)

---

# ✍️ **Text Preprocessing & TF-IDF**

### **TF-IDF (Term Frequency – Inverse Document Frequency)**

Used to convert text messages into numerical feature vectors.

Benefits:

* Captures importance of words
* Reduces weight of common words
* Works extremely well with SVM models

Preprocessing steps:

1. Clean text
2. Tokenization
3. Remove stopwords
4. Apply TF-IDF vectorizer

---

# 🤖 **Machine Learning Models**

Two ML models were trained and compared:

---

## **1️⃣ Support Vector Machine (SVM)**

SVM is ideal for text classification due to its:

* High accuracy
* Ability to handle high-dimensional data
* Robustness to overfitting

Often gives **best accuracy for spam classification**.

---

## **2️⃣ Random Forest Classifier**

Used for comparison with SVM.

Strengths:

* Captures nonlinear relationships
* Provides feature importance
* Handles noisy data well

---

# 📈 **Model Evaluation**

Metrics used:

* **Accuracy**
* **Precision**
* **Recall**
* **F1 Score**
* **Confusion Matrix**

Perfect — here is a polished **Model Performance section** for your README.md including your **SVC** and **Random Forest** results, formatted professionally.

You can paste this directly into your README:

---

# 📈 **Model Evaluation Results**

Two machine learning models were trained using **TF-IDF features**:

* **Support Vector Classifier (SVC)**
* **Random Forest Classifier**

Below are the detailed performance metrics.

---

## 🔷 **1️⃣ Support Vector Classifier (SVC)**

### **✔ Accuracy:** **97.30%**

### **Confusion Matrix**

| Actual \ Predicted | Ham (0) | Spam (1) |
| ------------------ | ------- | -------- |
| **Ham (0)**        | 996     | 30       |
| **Spam (1)**       | 0       | 119      |

### **Classification Report**

| Metric    | Ham (0)  | Spam (1) |
| --------- | -------- | -------- |
| Precision | **1.00** | **0.80** |
| Recall    | **0.97** | **1.00** |
| F1-score  | **0.98** | **0.89** |

* **Macro Avg F1-score:** 0.94
* **Weighted Avg F1-score:** 0.97

### **ROC-AUC Score:** **0.8993**

📌 **Interpretation:**

* Excellent performance on ham messages
* Very high recall for spam → **no spam messages were missed**
* Lower precision for spam → some ham messages were misclassified as spam

---

## 🟩 **2️⃣ Random Forest Classifier**

### **✔ Accuracy:** **97.75%**

### **Confusion Matrix**

| Actual \ Predicted | Ham (0) | Spam (1) |
| ------------------ | ------- | -------- |
| **Ham (0)**        | 991     | 33       |
| **Spam (1)**       | 0       | 124      |

### **Classification Report**

| Metric    | Ham (0)  | Spam (1) |
| --------- | -------- | -------- |
| Precision | **1.00** | **0.83** |
| Recall    | **0.97** | **1.00** |
| F1-score  | **0.99** | **0.91** |

* **Macro Avg F1-score:** 0.95
* **Weighted Avg F1-score:** 0.98

### **ROC-AUC Score:** **0.9161**

📌 **Interpretation:**

* Very high overall accuracy
* Like SVC, the classifier **never missed a spam message (Recall = 1.00)**
* Random Forest performs slightly better overall, especially in ROC-AUC and F1-score

---

# ⭐ **Final Comparison Summary**

| Model             | Accuracy  | Spam Precision | Spam Recall | Spam F1 Score | ROC-AUC   |
| ----------------- | --------- | -------------- | ----------- | ------------- | --------- |
| **SVC**           | 0.973     | 0.80           | **1.00**    | 0.89          | 0.899     |
| **Random Forest** | **0.978** | 0.83           | **1.00**    | **0.91**      | **0.916** |

### 🏆 **Best Overall Model:** **Random Forest Classifier**

* Higher accuracy
* Higher ROC-AUC
* Better F1-score for spam classification

Both models perform exceptionally well, but Random Forest provides slightly stronger and more stable results.

---

# ⭐ **Conclusion**

* TF-IDF combined with **SVM** performs extremely well for spam message detection.
* Random Forest also performs reasonably, but SVM typically gives more accurate results on text data.
* Preprocessing plays a major role in improving classification quality.
* The system can be extended into a real-time SMS/email spam detection tool.

---

# 🚀 **Future Improvements**

* Implement Naive Bayes (works well with TF-IDF)
* Add deep learning models (LSTM, BERT)
* Deploy model using Flask/Streamlit
* Handle multilingual spam detection
* Optimize hyperparameters using GridSearchCV

---

# 🙌 **Acknowledgements**

Dataset: SMS Spam Collection Dataset (UCI / Kaggle)

