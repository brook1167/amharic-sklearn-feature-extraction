
# Amharic Text Feature Extraction with Scikit-learn

A practical introduction to **Natural Language Processing (NLP)** using Amharic text and Python's Scikit-learn library.

This project demonstrates how to transform raw Amharic text written in the Ge'ez (Ethiopic) script into numerical representations using different text feature extraction techniques.

## Project Overview

Machine learning algorithms cannot directly process raw text. Therefore, text data must first be converted into numerical features that algorithms can understand and analyze.

This project explores several text feature extraction techniques using Amharic sentences. It provides practical examples of how different vectorization methods represent textual data numerically.

The project is designed for beginners who want to understand the fundamentals of NLP and text representation, particularly for low-resource languages such as Amharic.

## Feature Extraction Techniques

The project covers the following techniques:

### 1. Bag of Words (BoW)

Converts text into numerical vectors based on the frequency of each unique word in a document.

### 2. Binary Bag of Words

Represents the presence or absence of words in a document using binary values (0 or 1), regardless of how frequently a word appears.

### 3. Word N-grams

Extracts consecutive sequences of words from text.

- **Unigrams:** Single words.
- **Bigrams:** Sequences of two consecutive words.
- **Trigrams:** Sequences of three consecutive words.

### 4. Character N-grams

Extracts sequences of characters rather than complete words. This technique can help capture subword patterns and morphological characteristics in Amharic text.

### 5. TF-IDF (Term Frequency–Inverse Document Frequency)

Measures the importance of a word in a document relative to its frequency across the entire collection of documents.

It helps assign higher weights to words that are more informative and lower weights to words that appear frequently across many documents.

## Technologies Used

- Python
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
Amharic-Text-Feature-Extraction/
│
├── notebooks/
│   └── feature_extraction.ipynb
│
├── README.md
└── requirements.txt
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/Amharic-Text-Feature-Extraction.git
```

2. Navigate to the project directory:

```bash
cd Amharic-Text-Feature-Extraction
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

