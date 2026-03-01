# 🔍 Deep Learning–Based Anomaly Detection in Cybersecurity Logs

This repository contains an implementation of anomaly detection techniques applied to cybersecurity log data. The goal is to identify suspicious or malicious activities by modeling normal behavior and detecting deviations.

The project uses deep learning models including Autoencoders, LSTM Autoencoders, and GRU Autoencoders to systematically detect anomalies in time-based log sequences.

---

## 📌 Project Overview

Cybersecurity log analysis and anomaly detection are critical in identifying threats such as:

- Intrusion attempts
- Unauthorized access
- Suspicious behavior
- Zero-day attacks

This project demonstrates how deep learning can help automate detection of abnormal log patterns in large volumes of data.

---

## 🧠 Models Implemented

| Model | Description |
|-------|-------------|
| **Autoencoder (Dense)** | Reconstructs input patterns and flags large reconstruction errors as anomalies |
| **LSTM Autoencoder** | Uses sequential memory to model temporal patterns in log sequences |
| **GRU Autoencoder** | Similar to LSTM but faster due to simpler gating structure |

Each model is trained on normal traffic and evaluated on logs containing both normal and anomalous behavior.


---

## 📊 Dataset

The data consists of cybersecurity logs with features such as:

- Timestamp
- Source IP
- Destination IP
- Event type
- Behavior metrics

---
