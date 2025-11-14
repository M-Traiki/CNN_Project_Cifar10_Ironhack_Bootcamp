
# CIFAR-10 Image Classification Project

This project demonstrates a full workflow for training and evaluating a deep learning model on the **CIFAR‑10** dataset using **TensorFlow/Keras**.

## 📌 Overview

The notebook includes:
- Loading and preprocessing the CIFAR‑10 dataset  
- Visualizing sample images  
- Preparing labels and exploring class distribution  
- Building, training, and evaluating a neural network model  
- Plotting accuracy and loss curves  

## 📁 Dataset

The CIFAR‑10 dataset consists of 60,000 color images in 10 classes:
`airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck`.

## 🧠 Model

The notebook builds and trains a convolutional neural network (CNN) using:
- TensorFlow / Keras  
- Softmax output for multi‑class classification  
- Evaluation on the test set  

## 📊 Visualizations

The included plots show:
- Example images from the dataset  
- Class frequency histogram  
- Training/validation accuracy curves  
- Training/validation loss curves  

## ▶️ How to Run

1. Install dependencies:
   ```bash
   pip install tensorflow matplotlib numpy
   ```
2. Open the notebook:
   ```bash
   jupyter notebook main.ipynb
   ```
3. Run all cells to train and evaluate the model.

## 📦 Files

- `main.ipynb` – The complete training & evaluation workflow  
- `README.md` – Project description (this file)

---

Feel free to modify the architecture, add data augmentation, or experiment with different optimizers!
