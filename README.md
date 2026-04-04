<img width="998" height="336" alt="image" src="https://github.com/user-attachments/assets/2896161b-8d51-4d57-9b92-d13fd5232937" />

# Network Anomaly Detection using RPCA 

--- 
## Contributors
- Aaditya Paul  
- Aadi Haldar  
- Iniya M  
- Deepika Reddy  
---
Amrita School of Artificial Intelligence  
---
## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Dataset Description](#dataset-description)
  - [Attack Categories](#attack-categories)
  - [Key Characteristics](#key-characteristics)
- [Methodology](#methodology)
  - [Traffic Representation](#1-traffic-representation)
  - [RPCA Decomposition](#2-rpca-decomposition)
- [RPCA Update Equation Derivation](#rpca-update-equation-derivation)
  - [Optimization Problem](#optimization-problem)
  - [Update for L](#update-for-l)
  - [Update for S](#update-for-s)
  - [Dual Variable Update](#dual-variable-update)
- [Classification using MLP](#3-classification-using-mlp)
- [System Pipeline](#system-pipeline)
- [Implementation Details](#implementation-details)
  - [Tools](#tools)
  - [Data Processing](#data-processing)
  - [Memory Optimization](#memory-optimization)
- [Results](#results)
- [Advantages](#advantages)
- [Limitations](#limitations)
- [Future Work](#future-work)
- [References](#references)

---
## Overview
Modern networks generate massive volumes of traffic where malicious activities such as DDoS attacks, port scans, brute-force attempts, and data exfiltration are often hidden within normal behavior. Traditional signature-based systems fail to detect evolving and zero-day attacks.

This project presents an **unsupervised anomaly detection framework** using **Robust Principal Component Analysis (RPCA)** combined with a **Multilayer Perceptron (MLP)** classifier. The system decomposes network traffic into structured (normal) and sparse (anomalous) components, enabling effective detection and classification of cyber threats.

---

## Key Features
- Unsupervised anomaly detection using RPCA
- No reliance on attack signatures
- Protocol-agnostic approach (TCP, UDP, ICMP)
- Scalable pipeline with memory-safe processing
- Hybrid model combining optimization and deep learning
- High classification accuracy on real-world dataset

---
## Dataset Description

| Category            | Details |
|--------------------|--------|
| **Dataset Name**   | CICIDS 2017 |
| **Source**         | https://www.kaggle.com/datasets/dhoogla/cicids2017 |
| **Provider**       | Canadian Institute for Cybersecurity (CIC) |
| **Duration**       | 5 days (July 3–7, 2017) |
| **Data Type**      | Network traffic (PCAP + flow-based CSV features) |
| **Total Records**  | ~2.8 million+ flows |
| **Features**       | 79 features per flow |
| **Protocols**      | TCP, UDP, ICMP |
| **Traffic Type**   | Mixed (Benign + Malicious) |
| **Labeling**       | Fully labeled (normal vs attack + attack type) |
| **Imbalance**      | Highly imbalanced (majority benign traffic) |

---

### Attack Categories

| Attack Type            |
|-----------------------|
| DDoS                  |
| DoS                   |
| Brute Force (FTP/SSH) |
| Port Scanning         |
| Web Attacks (XSS, SQL Injection) |
| Infiltration          |
| Botnet                |
| Heartbleed            |

---

### Key Characteristics

| Property                  | Description |
|---------------------------|------------|
| **Realism**              | Simulates real-world user behavior and traffic patterns |
| **Feature Type**         | Flow-based (generated using CICFlowMeter) |
| **Traffic Diversity**    | Includes multiple application protocols (HTTP, HTTPS, FTP, SSH, Email) |
| **Use Case**             | Intrusion detection, anomaly detection, ML benchmarking |
| **Suitability for RPCA** | High-dimensional + sparse anomalies align well with low-rank + sparse decomposition |

---

## Methodology

### 1. Traffic Representation
Network traffic is modeled as a matrix:
- Rows/columns represent flows, time windows, or aggregated traffic
- No heavy feature engineering required

---

### 2. RPCA Decomposition

We decompose the traffic matrix $X$ into:

- Low-rank component $L$: normal traffic  
- Sparse component $S$: anomalies  

---

## RPCA Update Equation Derivation

---

### Optimization Problem

$$\min_{L,S} \ \|L\|_* + \lambda \|S\|_1, \quad \text{s.t. } X = L + S$$

$$
\mathcal{L}(L,S,Y) = \|L\|_* + \lambda \|S\|_1 + \langle Y, X - L - S \rangle + \frac{\mu}{2} \|X - L - S\|_F^2
$$

---

### Update for $L$

$$
L^{k+1} = \arg\min_L \; \|L\|_* + \langle Y, X - L - S \rangle + \frac{\mu}{2} \|X - L - S\|_F^2
$$

Let $R = X - S$:

$$\Rightarrow \langle Y, R - L \rangle = \langle Y, R \rangle - \langle Y, L \rangle \quad \text{(constant term in } R\text{)}$$

$$
\begin{aligned}
&= \|L\|_* - \langle Y, L \rangle + \frac{\mu}{2}\|R - L\|_F^2 \
&= \|L\|_* - \langle Y, L \rangle + \frac{\mu}{2}\bigl(\|R\|_F^2 + \|L\|_F^2 - 2\langle R, L \rangle \bigr) \
&= \|L\|_* + \frac{\mu}{2}\|L\|_F^2 - \langle \mu R + Y, L \rangle + \text{const.} \
&= \|L\|_* + \frac{\mu}{2} \left\|L - \left(R + \frac{Y}{\mu}\right)\right\|_F^2 + \text{const.}
\end{aligned}
$$

$$
\Rightarrow L^{k+1} = \text{SVT}_{1/\mu}\\left( X - S^k + \frac{1}{\mu} Y^k \right)
$$

---

### Update for $S$

$$
S^{k+1} = \arg\min_S \; \lambda \|S\|_1 + \langle Y, X - L - S \rangle + \frac{\mu}{2} \|X - L - S\|_F^2
$$

Let $Q = X - L$:

$$
\begin{aligned}
&= \lambda \|S\|_1 + \langle Y, Q - S \rangle + \frac{\mu}{2} \|Q - S\|_F^2 \
&= \lambda \|S\|_1 - \langle Y, S \rangle + \frac{\mu}{2}\left\|S - \left(Q + \frac{Y}{\mu}\right)\right\|_F^2 + \text{const.}
\end{aligned}
$$

$$
\Rightarrow S^{k+1} = \text{soft}_{\lambda/\mu}\\left( X - L^{k+1} + \frac{1}{\mu} Y^k \right)
$$

---

### Dual Variable Update

$$
Y^{k+1} = Y^k + \mu \left( X - L^{k+1} - S^{k+1} \right)
$$

---

### 3. Classification using MLP
- Sparse matrix $S$ is used as features
- MLP classifies anomalies into:
  - DDoS
  - Port Scan
  - Brute Force
  - Infiltration

---

## System Pipeline

1. Data preprocessing  
2. Matrix construction  
3. RPCA (ADMM) decomposition  
4. MLP classification  

---

## Implementation Details

### Tools
- Python (NumPy, SciPy, scikit-learn)
- MATLAB (RPCA computation)
- Dataset: CICIDS 2017

---

### Data Processing
- Combined dataset
- 80% normal, 20% anomalies
- No normalization or feature engineering

---

### Memory Optimization
- Chunk-based processing
- Disk storage for intermediate results
- Scalable to large datasets

---

## Results

- Effective anomaly isolation using RPCA
- High classification accuracy (>95%)
- Strong precision, recall, and F1-score
- Clear class separation in confusion matrix

---

## Advantages
- Fully unsupervised anomaly detection
- Works on unseen attack patterns
- Minimal preprocessing required
- Interpretable decomposition

---

## Limitations
- Computational cost of RPCA
- Depends on matrix representation quality
- ADMM parameter tuning required
- Classification requires labeled data

---

## Future Work
- Real-time deployment
- GPU acceleration
- Streaming anomaly detection
- Graph-based network modeling

---

## References
- Robust PCA for Cyber Network Anomaly Detection (arXiv)
- CICIDS 2017 Dataset

---


