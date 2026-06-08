# network_test_model
An AI-powered network security tool that uses a Neuro-Fuzzy (ANFIS) model to automatically detect and classify cyber attacks through a simple desktop interface.

# Network Intrusion Detection System using ANFIS 🛡️📊

## Description
This project implements an Adaptive Neuro-Fuzzy Inference System (ANFIS) specialized in classifying network traffic anomalies and detecting cyber security intrusions. Built from scratch using NumPy, the system leverages the transparency of Fuzzy Logic systems combined with the optimization performance of Neural Networks. Using the UNSW-NB15 benchmark network security dataset, the framework selects the most critical network traffic features via a Random Forest engine, trains the ANFIS structure using backpropagation, and outputs real-time security predictions across multiple network attack categories through an interactive desktop application.


## Features
- **Custom ANFIS Engine:** A multi-layered neuro-fuzzy network built using pure NumPy, implementing manual mathematical forward-pass calculations, triangular membership fuzzification, and backpropagation parameter tuning.
- **Automated Feature Selection:** Utilizes a Random Forest classifier to analyze high-dimensional network data and automatically select the most relevant traffic features for model optimization.
- **Interactive GUI Dashboard:** An intuitive Tkinter desktop interface that lets security administrators enter custom real-time network parameters, calculate instant threat predictions, and maintain a detailed, exportable session history log.
- **Robust Pipeline Logging:** Implements file-based and console-based unified logging (`anfis.log`) tracking system states, feature scaling, mathematical anomalies, and training parameters.


## Technologies Used
* **Python 3.x**
* **Tkinter** (Graphical desktop application layout interface)
* **NumPy** (Fuzzy matrix operations, array structures, and gradient descent calculations)
* **Pandas** (High-throughput security dataset manipulation and preprocessing)
* **Scikit-Learn** (MinMax state scaling, One-Hot data encoding, and Random Forest evaluation metrics)


## How to Use
1. **Prepare the Data:** Download the `UNSW_NB15_training-set.csv` and `UNSW_NB15_testing-set.csv` dataset files and place them in the project's root workspace directory.
2. **Train the Network Model:** Execute the training pipeline script to extract feature importance weights, compute performance logs, and export trained parameter checkpoints:
   ```bash
   python train_anfis.py