# Voice Command Classification using CNN and MFCC

## Overview
This project implements a simple voice command classification system to
distinguish between spoken commands such as **"yes"** and **"no"**.
The solution uses MFCC features extracted from audio signals and a
1D Convolutional Neural Network (CNN) implemented in PyTorch.

The project was developed and experimented with using Jupyter Notebook.

---

## Dataset
The project is based on a speech commands dataset containing short audio
recordings of spoken words.  
The dataset is organized into two classes:
- yes
- no

(The dataset is not included in the repository.)

---

## Feature Extraction
- Audio files are loaded using **librosa**
- MFCC (Mel Frequency Cepstral Coefficients) features are extracted
- Variable-length audio samples are handled using padding and truncation
- Final MFCC feature shape used for training: **(13, 40)**

---

## Model Architecture
- 1D Convolutional Neural Network (CNN)
- ReLU activation and max pooling layers
- Adaptive average pooling to avoid hard-coded feature dimensions
- Fully connected layers for binary classification

---

## Training
- Framework: **PyTorch**
- Loss Function: CrossEntropyLoss
- Optimizer: Adam
- Train-test split used for evaluation
- Model trained and saved for inference

---

## Evaluation
- Model performance evaluated using accuracy
- Confusion matrix used to analyze predictions

---

## Inference
The project supports:
- File-based inference using audio files
- Live microphone-based inference (local execution)

---

## Project Structure
spotmies/
├── data/
│ ├── processed/
│ ├── yes/ (ignored)
│ └── no/ (ignored)
├── notebooks/
│ ├── 01_data_exploration.ipynb
│ ├── 02_feature_extraction.ipynb
│ ├── 03_model_training.ipynb
│ ├── 04_evaluation.ipynb
│ └── 06_live_inference.ipynb
├── models/
│ └── cnn_mfcc.pth
├── README.md
└── .gitignore


---

## Technologies Used
- Python
- Librosa
- PyTorch
- NumPy
- Scikit-learn
- Jupyter Notebook
