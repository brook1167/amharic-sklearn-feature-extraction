Amharic Text Feature Extraction with Scikit-learn

A practical introduction to Natural Language Processing (NLP) using Amharic text and Scikit-learn. This project demonstrates how to transform raw Amharic text into numerical representations using different feature extraction techniques.

Project Overview

Machine learning algorithms cannot directly understand raw text. Therefore, text must first be converted into numerical features.

This repository explores different feature extraction techniques using Amharic sentences written in the Ge'ez script.

Feature Extraction Techniques

The project covers the following techniques:

1. Bag of Words (BoW)

Converts text into numerical vectors based on the frequency of each unique word.

2. Binary Bag of Words

Represents whether a word appears in a document using binary values (0 or 1).

3. Word N-grams

Extracts sequences of consecutive words, including unigrams and bigrams.

4. Character N-grams

Extracts sequences of characters from text instead of complete words.

5. TF-IDF (Term Frequency–Inverse Document Frequency)

Measures the importance of words within a document relative to the entire collection of documents.

Technologies Used

Python

Scikit-learn

Jupyter Notebook

Repository Structure

```text
amharic-sklearn-feature-extraction/
│
├── notebooks/
│   └── amharic_feature_extraction.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```
