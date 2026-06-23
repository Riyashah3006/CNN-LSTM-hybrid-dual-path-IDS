# CNN-LSTM-hybrid-dual-path-IDS
# Parallel Dual-Path CNN-LSTM for Network Intrusion Detection

This repository contains the official implementation of the hybrid parallel deep learning framework evaluated against the CICIDS2017 dataset, matching the benchmark accuracy target of 99.97%.

## Architecture Framework
- **Path 1**: Input ➔ 1D Convolutional Neural Network ➔ Long Short-Term Memory (Spatial-to-Temporal Features)
- **Path 2**: Input ➔ Long Short-Term Memory ➔ 1D Convolutional Neural Network (Temporal-to-Spatial Features)
- **Fusion**: Feature Vector Concatenation ➔ Dense Linear Classifier Head

## Dataset
- Evaluated on the comprehensive **CICIDS2017** network traffic dataset consisting of real-world benign and synchronized attack vectors.
