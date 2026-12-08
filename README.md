# Email Spam Detection Using Naive Bayes

## 📌 Project Overview

Email Spam Detection is a Machine Learning project developed using Python to classify emails or text messages as **Spam** or **Not Spam (Ham)**.

The project uses the Naive Bayes classification algorithm, which applies probability-based techniques to identify spam messages based on their text content and word patterns.

It involves Exploratory Data Analysis (EDA), text preprocessing, feature extraction, model training, and performance evaluation.

## 🎯 Objectives

- Identify and classify spam and legitimate messages.
- Apply Naive Bayes for text classification.
- Analyze patterns and frequently occurring words in messages.
- Perform text cleaning and preprocessing.
- Build an effective spam detection model.

## ✨ Key Features

### 1. Data Preprocessing
- Handle missing values.
- Remove duplicate messages.
- Convert text into lowercase.
- Remove punctuation and special characters.
- Remove stopwords.
- Perform text tokenization.

### 2. Exploratory Data Analysis (EDA)
- Analyze spam and ham message distribution.
- Visualize message length distribution.
- Identify frequently occurring words.
- Analyze common spam-related keywords.
- Visualize word frequency using charts and word clouds.

### 3. Feature Extraction
- Convert text messages into numerical features.
- Apply CountVectorizer or TF-IDF Vectorizer.
- Prepare text data for Machine Learning.

### 4. Machine Learning Model
- Implement Naive Bayes classification.
- Split the dataset into training and testing sets.
- Train the model using processed text data.
- Classify new messages as Spam or Ham.

### 5. Model Evaluation

Evaluate the model using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 🛠️ Technologies Used

**Programming Language**
- Python

**Libraries**
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK (if used)
- WordCloud (if used)

**Machine Learning Algorithm**
- Multinomial Naive Bayes

**Development Tools**
- Jupyter Notebook
- VS Code
- Git & GitHub

## 📊 Dataset

The project can use an SMS Spam Collection dataset containing text messages classified into two categories:

| Category | Description |
|---|---|
| Spam | Unwanted or promotional messages |
| Ham | Normal and legitimate messages |

**Target Variable:** Label

- Spam = Unwanted message
- Ham = Legitimate message

## 🔄 Project Workflow

1. Import required Python libraries.
2. Load the email/SMS spam dataset.
3. Understand the dataset structure.
4. Perform Exploratory Data Analysis.
5. Clean and preprocess text data.
6. Remove stopwords and tokenize messages.
7. Convert text into numerical features using CountVectorizer or TF-IDF.
8. Split data into training and testing sets.
9. Train the Naive Bayes classifier.
10. Evaluate model performance.
11. Predict whether new messages are spam or ham.

## 🤖 Naive Bayes Algorithm

Naive Bayes is a supervised Machine Learning classification algorithm based on Bayes' Theorem.

It calculates the probability of a message belonging to a particular category based on the words present in the message.

In this project, Multinomial Naive Bayes is used to classify messages into Spam or Ham categories based on their extracted text features.

## 📈 Expected Outcome

The trained Machine Learning model identifies whether a given message is spam or legitimate.

The project demonstrates how Natural Language Processing (NLP) and Machine Learning can be used to automate spam message detection.

## 📂 Project Structure

```text
Email-Spam-Detection/
│
├── dataset/
│   └── spam.csv
│
├── notebooks/
│   └── email_spam_detection.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Email-Spam-Detection
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `email_spam_detection.ipynb` and execute the notebook cells.

## 🚀 Future Enhancements

- Develop a web application for real-time spam detection.
- Integrate an email spam filtering system.
- Improve classification performance through model tuning.
- Support multiple languages.
- Deploy the model using Flask or Streamlit.

## 👨‍💻 Contributors

Developed as a Machine Learning project.

## 📄 License

This project is developed for educational and learning purposes.
