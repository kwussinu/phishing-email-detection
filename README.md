# phishing-email-detection

# Detecting Phishing Emails Using Deep Learning

**Author:** Komlan Wussinu  
**University of Denver | MS in Data Science and AI **

## Overview

This project investigates the effectiveness of deep learning in detecting phishing emails by comparing a traditional TF-IDF logistic regression classifier with a Long Short-Term Memory (LSTM) neural network.

The objective is to improve phishing detection while evaluating the trade-off between missed threats and false positives.

## Dataset

The project uses the [Phishing Email Dataset](https://huggingface.co/datasets/fadzero02/phishing-email-dataset) from Hugging Face.

- Original dataset: 18,650 emails
- Cleaned dataset: 17,512 emails
- Legitimate emails: 10,976
- Phishing emails: 6,536
- Training, validation, and testing split: 70/15/15

## Methodology

Two classification approaches were implemented:

- **Logistic Regression:** TF-IDF vectorization with unigram and bigram features.
- **LSTM Neural Network:** 10,000-token vocabulary, 300-token sequence length, 64-dimensional embeddings, 64 LSTM units, 20% dropout, and sigmoid activation.

Four LSTM configurations were evaluated by adjusting the learning rate, sequence length, and gradient clipping. The gradient-clipped model achieved the strongest LSTM validation performance.

## Final Results

Both models were evaluated on a held-out test set of 2,627 emails.

| Metric | Logistic Regression | LSTM |
|---|---:|---:|
| Accuracy | **97.60%** | 95.89% |
| Precision | **97.61%** | 91.85% |
| Recall | 95.92% | **97.66%** |
| F1-Score | **96.76%** | 94.66% |
| False Positives | **23** | 85 |
| False Negatives | 40 | **23** |

## Key Findings

- The LSTM reduced missed phishing emails by **42.5%** compared with logistic regression.
- Logistic regression achieved better overall accuracy and precision.
- Gradient clipping improved observed LSTM training stability.
- Model selection depends on the relative costs of missed threats and false alarms.

## Technologies

Python, TensorFlow, Keras, Scikit-learn, Pandas, NumPy, Matplotlib, Jupyter Notebook, and Natural Language Processing (NLP).

## Getting Started

Clone the repository and install the dependencies:

```bash
git clone https://github.com/kwussinu/phishing-email-detection.git
cd phishing-email-detection
pip install jupyter tensorflow scikit-learn pandas numpy matplotlib datasets
jupyter notebook
```

Open `Phishing_Email_Detection_Project_Wussinu.ipynb` to explore the implementation, experiments, and results.

## Future Work

- Fine-tuning pretrained Transformer models such as BERT.
- Classification threshold optimization.
- Evaluation against independent phishing datasets.
- Integration with enterprise email security systems.

## Conclusion

Deep learning demonstrated stronger phishing recall, while traditional machine learning delivered better overall classification performance. These findings highlight the importance of balancing detection effectiveness with operational requirements in cybersecurity.

---

Developed by **Komlan Wussinu** | Cybersecurity, Data Science & Artificial Intelligence
