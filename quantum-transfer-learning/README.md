# Quantum Transfer Learning with Hybrid CNN-VQC Models

## Project Overview

This project investigates hybrid quantum-classical transfer learning using a pretrained convolutional neural network (CNN) combined with a variational quantum circuit (VQC).

The workflow consists of:

1. Classical transfer learning baseline using ResNet-18
2. Variational quantum circuit implementation in Qiskit
3. Hybrid CNN-VQC pipeline
4. Quantum state tomography and entanglement analysis
5. Comparative analysis between classical and hybrid approaches

The project was implemented for ELEC/PHYS 450/550 (Spring 2026).

---

## Repository Structure

project/
│
├── notebooks/
│   ├── 01_classical_baseline.ipynb
│   ├── 02_vqc_standalone.ipynb
│   ├── 03_hybrid_pipeline.ipynb
│   ├── 04_state_tomography.ipynb
│   └── 05_comparative_analysis.ipynb
│
├── figures/
├── checkpoints/
├── report/
└── README.md

---

## Classical Baseline

- Transfer learning with pretrained ResNet-18
- Fashion-MNIST classification (3 classes)
- Validation accuracy ≈ 94%
- Scaling analysis and confusion matrix evaluation

---

## Quantum Components

### Variational Quantum Circuit

- Hardware-efficient ansatz
- RY/RZ rotation layers
- Ring CNOT entanglement

### Quantum Encoding

- Amplitude encoding
- Pauli-Z expectation measurements

### Gradient Computation

- Parameter-shift rule

---

## State Tomography

The project includes:

- Single-qubit density matrix reconstruction
- Bloch vector estimation
- Bell-state fidelity estimation
- Entanglement verification

---

## Hybrid CNN-VQC Pipeline

CNN Feature Extractor
        ↓
Feature Compression
        ↓
Amplitude Encoding
        ↓
Variational Quantum Circuit
        ↓
Quantum Measurements
        ↓
Final Classifier

---

## Comparative Results

| Model | Accuracy |
|---|---|
| Classical CNN | 94.1% |
| Hybrid CNN-VQC | 42.5% |

The hybrid model demonstrates quantum feature processing and entanglement generation, but suffers from simulation overhead and limited qubit scalability.

---

## Technologies Used

- PyTorch
- Qiskit
- NumPy
- Matplotlib
- Scikit-learn

---

## Author

Zeynep Akkuş  
Koç University — Electrical and Electronics Engineering