# NAMSA-BiLSTM: Sentiment Analysis

## Overview
NAMSA-BiLSTM (Negation-Aware Multi-Scale Attention BiLSTM) is a proposed deep learning architecture for binary sentiment classification on the IMDb movie review dataset.

## Architecture
- Pretrained Google News Word2Vec embeddings (300D)
- Multi-Scale CNN with kernel sizes 2, 3 and 4
- Bidirectional LSTM
- Negation-Aware Attention
- Gated Multi-Pooling
- Fully Connected Classification Layers

## Dataset
- IMDb Movie Reviews
- 50,000 reviews
- 25,000 positive and 25,000 negative reviews
- Binary sentiment classification

## Technologies
- Python
- PyTorch
- Gensim
- Word2Vec
- Scikit-learn
- Google Colab

## Initial Test Results

| Metric | Score |
|---|---:|
| Accuracy | 89.36% |
| Precision | 88.52% |
| Recall | 90.45% |
| F1-score | 89.47% |

## Repository Contents
- `NAMSA_BiLSTM.ipynb` – Complete implementation, training and evaluation.

## How to Run
1. Open the notebook in Google Colab.
2. Enable GPU runtime.
3. Install the required dependencies.
4. Download the IMDb dataset and Google News Word2Vec embeddings as instructed in the notebook.
5. Run the notebook cells sequentially.

## Note
This is an experimental proposed architecture. Its novelty and performance relative to existing methods require further literature review and comparative evaluation.
