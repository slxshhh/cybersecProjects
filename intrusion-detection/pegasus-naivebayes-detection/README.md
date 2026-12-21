<p align="right"> <strong>🇺🇸 English</strong> | <a href="./README.pt-br.md">🇧🇷 Português</a> </p>

# Pegasus Spyware Telemetry Detection using Categorical Naive Bayes

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python) ![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F79A3E?style=for-the-badge&logo=scikit-learn&logoColor=white) ![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity%20%2F%20SOC-red?style=for-the-badge) ![Recall Metric](https://img.shields.io/badge/Recall%20\(Detection%20Rate\)-93.78%25-brightgreen?style=for-the-badge)

## 📌 Project Overview

This project develops and evaluates a probabilistic **Machine Learning classifier (Categorical Naive Bayes)** applied to cybersecurity and network telemetry analysis. Its primary goal is to operate as a **first-line filter in Security Operations Centers (SOC)** to detect intrusions and data exfiltration associated with advanced spyware such as **Pegasus**.

Although sophisticated spyware operates via *zero-click* vulnerabilities and remains virtually invisible inside the infected device, data exfiltration produces an identifiable statistical signature across network traffic and system logs.

---

## 📊 Highlighted Performance Metrics

| Metric | Value | Practical Meaning in a SOC |
| :--- | :---: | :--- |
| **Recall (Sensitivity)** | **93.78%** | **Threat Capture Rate:** The model identified and flagged 196 out of 209 actual attacks. |
| **F1-Score** | **79.67%** | Overall harmonic balance accounting for sampling challenges. |
| **Precision** | **69.26%** | Proportion of alerts confirmed as genuinely malicious. |
| **Accuracy** | **66.67%** | Overall classification accuracy on the test set. |

<img width="652" height="489" alt="image" src="https://github.com/user-attachments/assets/77dc1ffa-2f5f-4e26-9a99-63a199ce9de2" />

* **Prioritizing Recall:** In defensive monitoring, a **False Negative ($FN = 13$)** represents an undetected intrusion, whereas a **False Positive ($FP = 87$)** simply triggers a manual check by an analyst. The model prioritizes minimizing $FN$.

---

## 🛠️ Data Pipeline & Architecture

1. **Cleaning & Imputation:** Missing anomaly records are treated as a neutral class (`'None'`).
2. **Quantile Discretization (`pd.qcut`):** The continuous variable `data_volume` (bytes transferred) is binned into 4 categorical tiers (`Low`, `Medium-Low`, `Medium-High`, `High`).
3. **Categorical Encoding (`OrdinalEncoder`):** Ordinal mapping of qualitative attributes such as device types, protocols (HTTP, HTTPS, SSH, FTP), events, and processes.
4. **Modeling:** `CategoricalNB` with Laplace Smoothing ($\alpha = 1.0$) to handle the zero-frequency problem.

---

## 📂 Repository Structure

```text
.
├── README.md                      # Project overview and results
├── synthetic_pegasus_dataset.csv  # Network telemetry dataset
├── src/
│   └── train_and_evaluate.py      # Modular, executable Python script
└── docs/
    ├── relatorio_tecnico.pdf      # Complete academic/technical report (ABNT)
    └── slides_apresentacao.pdf    # Presentation slides
```

---

## 🚀 How to Run

### 1. Prerequisites

Ensure you have Python 3.10+ installed along with the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### 2. Running the Refactored Script

Execute the script directly from the terminal:

```bash
python src/train_and_evaluate.py --data synthetic_pegasus_dataset.csv
```

---

## 🔬 Brief Theoretical Foundation

Bayes' Theorem computes the *posterior* probability of a sample being malicious ($Y$) given the evidence observed in its *features* ($X$):

$$
P(Y \mid X_1, \dots, X_n) = \frac{P(Y) \prod_{i=1}^{n} P(X_i \mid Y)}{P(X_1, \dots, X_n)}
$$

* **Conditional Independence Assumption:** Naive Bayes assumes independence between variables such as `process` and `protocol`. Although this assumption is violated in real-world cybersecurity (attacks frequently correlate specific processes and protocols), the algorithm preserves class ranking capability and delivers high-speed triage in real-time workflows.