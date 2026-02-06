# TOPSIS-Based Model Selection for Text Classification

This project applies the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** multi-criteria decision-making method to identify the **best pre-trained model for Text Classification**.

The evaluation balances **model performance** and **computational efficiency** to select the most suitable model.

---

## Author

**Saarthi Arora**  
**Roll No.: 102303457**

---

## Objective

To evaluate and rank multiple **pre-trained text classification models** using the TOPSIS approach based on:

- Accuracy  
- F1 Score  
- Inference Speed (test samples per second)

---

## Pre-Trained Models Evaluated

- `distilbert-base-uncased-emotion`
- `bert-base-uncased-emotion`
- `roberta-base-emotion`
- `albert-base-v2-emotion`

---

## Evaluation Criteria & Impact

| Criteria | Description | Impact | Weight |
|----------|------------|--------|--------|
| Accuracy | Overall prediction correctness | Benefit (+) | 0.35 |
| F1 Score | Balance of precision & recall | Benefit (+) | 0.35 |
| Test Samples / Second | Inference speed | Benefit (+) | 0.30 |

All criteria are **benefit criteria**, meaning higher values are preferred.

---

## Methodology

1. Construct the decision matrix  
2. Normalize the decision matrix  
3. Apply weights to normalized values  
4. Determine the ideal best and ideal worst solutions  
5. Calculate Euclidean distance from ideal solutions  
6. Compute TOPSIS score  
7. Rank the models  

---

## Input Decision Matrix

| Model | Accuracy | F1 Score | Speed |
|--------|----------|----------|--------|
| DistilBERT | 93.80 | 93.79 | 398.69 |
| BERT | 94.05 | 94.06 | 190.15 |
| RoBERTa | 93.95 | 93.97 | 195.64 |
| ALBERT | 93.60 | 93.65 | 182.79 |

---

## TOPSIS Output & Ranking

| Model | TOPSIS Score | Rank |
|--------|--------------|------|
| distilbert-base-uncased-emotion | **0.994559** | **1** |
| roberta-base-emotion | 0.059909 | 2 |
| bert-base-uncased-emotion | 0.035230 | 3 |
| albert-base-v2-emotion | 0.000000 | 4 |

---

## Conclusion

Based on the TOPSIS evaluation, **DistilBERT** is identified as the most suitable pre-trained model for text classification on the Emotion dataset.

Although BERT and RoBERTa achieve competitive accuracy and F1 scores, DistilBERT’s **exceptionally high inference speed (398.69 samples/sec)** gives it a dominant advantage when multiple criteria are considered simultaneously.

---

## Technologies Used

- Python  
- NumPy  
- Pandas  
- Jupyter Notebook  
- TOPSIS (Multi-Criteria Decision Making Technique)
