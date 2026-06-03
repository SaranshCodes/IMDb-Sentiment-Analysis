# IMDb Sentiment Analysis using BERT

## Overview

A simple NLP project that fine-tunes **BERT Base Uncased** on the IMDb movie reviews dataset for binary sentiment classification.

**Classes:**

* Positive
* Negative

## Tech Stack

* Python
* PyTorch
* Hugging Face Transformers
* Datasets
* Scikit-learn

## Model

* Base Model: `bert-base-uncased`
* Max Length: 256
* Epochs: 2
* Learning Rate: 2e-5
* Batch Size: 8

## Workflow

1. Load IMDb dataset
2. Tokenize reviews using BERT tokenizer
3. Fine-tune BERT for sequence classification
4. Evaluate on validation/test data
5. Save trained model and tokenizer
6. Predict sentiment for custom reviews

## Notes

* Trained on a reduced subset of IMDb reviews for faster experimentation.
* GPU training enabled using CUDA and RTX 3050.
* Project created to learn the Hugging Face fine-tuning workflow and BERT-based sentiment analysis.
