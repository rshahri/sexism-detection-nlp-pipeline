# Sexism Detection in Text — NLP Study

This repository contains a group project developed for the **Natural Language Processing course (2024/2025)** in the Master's Degree in Artificial Intelligence at the University of Bologna.

The project explores multiple NLP approaches for detecting sexist content in text, progressing from classical deep learning models to Transformer architectures and Large Language Models (LLMs) with prompting strategies.

---

## 📚 Overview

The study is divided into two main assignments:

### Assignment 1 — Model-Based Sexism Detection
- Dataset: **EXIST 2023 Task 1**
- Implemented baseline architectures using **BiLSTM with GloVe embeddings**
- Extended baseline with deeper LSTM configuration
- Fine-tuned Transformer models:
  - RoBERTa
  - XLM-RoBERTa

Results showed that Transformer models significantly outperform LSTM baselines in accuracy and F1-score, highlighting their ability to capture contextual semantics.

---

### Assignment 2 — LLM Prompting for Sexism Detection
- Evaluated instruction-tuned LLMs:
  - Mistral-7B-Instruct
  - Phi-3.5-mini-Instruct
- Compared **zero-shot vs few-shot prompting**
- Implemented prompt construction, response parsing, and evaluation pipeline

Few-shot prompting improved precision and overall balance between precision and recall, with Mistral few-shot achieving the best accuracy.

---

## ⚙️ Methods & Tools

- Python
- PyTorch / Hugging Face Transformers
- GloVe embeddings
- BitsAndBytes 4-bit quantization
- Standard NLP preprocessing and evaluation metrics (Accuracy, Precision, Recall, F1)

---

## 📊 Key Findings

- Transformer models outperform BiLSTM baselines for sexism detection
- Multilingual training did not significantly improve results on English-only evaluation
- Zero-shot LLM prompting favors recall but increases false positives
- Few-shot prompting provides more balanced classification performance
- Subtle sexism, sarcasm, and humor remain challenging for all models

---

## 🚀 Future Work

Potential extensions include:
- Fine-tuning LLMs instead of prompting
- Explainability analysis for sexist prediction decisions
- Multi-task learning across hate speech and toxicity detection
- Dataset balancing and bias mitigation

---

## 👥 Contributors

- Reihaneh Shahri
- Negin Odarbashi
- Matteo Cunietti

---

## 📎 Notes

This repository is intended for academic and educational purposes.
