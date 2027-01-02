# Early Prediction of Sepsis Using Deep Learning Techniques

## Project Overview

This is an individual Master's research project focused on early prediction of sepsis using clinical time-series data collected from Intensive Care Unit (ICU) patients.

The project aims to develop a deep learning framework that learns patterns from hourly patient measurements, handles missing clinical data, and provides early sepsis risk predictions.

## Objectives

- Predict sepsis risk using ICU clinical time-series data.
- Learn robust representations from incomplete measurements using self-supervised learning.
- Capture temporal and feature relationships using a Gated Transformer Network (GTN).
- Focus on clinically useful early predictions through time-aware and utility-aware training.
- Estimate prediction confidence and reliability.
- Explain model predictions using SHAP.

## Proposed Methodology

The proposed framework consists of the following stages:

1. **Data Preprocessing:** Handle missing values, create time windows and normalize clinical measurements.
2. **Self-Supervised Learning (SimMTM):** Apply masked time-series modeling to learn useful clinical representations through reconstruction.
3. **Gated Transformer Network (GTN):** Use temporal encoding, feature encoding, attention and gating to refine learned representations.
4. **Early-Time Attention:** Focus on clinically relevant changes during the early-warning period.
5. **Utility-Aware Training:** Apply a time-dependent training objective that considers early warnings and prediction errors.
6. **Confidence Estimation:** Estimate the reliability of model predictions.
7. **Evaluation and Explainability:** Evaluate model performance and analyse important clinical features using SHAP.

## Dataset

The initial implementation will use the **PhysioNet 2019 Sepsis Prediction Challenge dataset**.

Dataset: https://physionet.org/content/challenge-2019/1.0.0/

The dataset contains hourly ICU patient records in pipe-separated (`.psv`) files. It includes vital signs, laboratory measurements, demographic information and a `SepsisLabel` target.

The challenge labels identify the early-warning period beginning six hours before the defined sepsis onset.

The dataset will be stored locally in Google Colab and will not be uploaded to this public repository.

## Technologies

- Python
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- Imbalanced-learn
- Matplotlib
- Seaborn
- SHAP
- Google Colab
- GitHub

## Evaluation Metrics

The model will be evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- AUROC
- Confusion Matrix
- Clinical Utility Score

Ablation experiments will also be conducted to study the contribution of the proposed components.

## Repository Structure

```text
early-sepsis-prediction-using-deep-learning/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── src/
│   ├── preprocessing.py
│   ├── simmtm.py
│   ├── gtn.py
│   ├── utility_loss.py
│   ├── prediction.py
│   ├── evaluation.py
│   └── explainability.py
│
├── artifacts/
├── main.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Project Status

Currently in the implementation and experimentation stage.

The proposed architecture will be developed and evaluated using the selected ICU dataset. Reported research performance figures will be treated as targets for experimental verification, not as reproduced results.

## Research Disclaimer

This project is intended for academic research and educational purposes. It is not a medical diagnostic system and must not be used to make clinical decisions.

## Author

**Akalya A.**  
Master of Engineering – Computer Science and Engineering  
PSG College of Technology

**Project Guide:** Dr. Saranya K. G.
