# 🫁 AI-Based Chest X-Ray Disease Detection

> Deep Learning Project — Healthcare AI

## 📌 Overview

An AI-powered system that analyses chest X-ray images to detect pulmonary diseases including pneumonia, tuberculosis, and early-stage lung cancer. The model uses a Convolutional Neural Network (CNN) to automate and improve diagnostic accuracy, assisting healthcare professionals in early detection.

---

## 🎯 Objectives

- Automate chest X-ray classification using deep learning
- Detect pulmonary conditions: pneumonia, tuberculosis, lung cancer
- Improve diagnostic speed and accuracy over manual review

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| TensorFlow & Keras | CNN model building and training |
| OpenCV | Image preprocessing and augmentation |
| NumPy & Pandas | Data handling |
| Matplotlib | Visualisation of results |
| Jupyter Notebook | Development environment |

---

## 📁 Project Structure

```
chest-xray-disease-detection/
│
├── data/
│   └── sample_images/           # Sample X-ray images (subset)
│
├── notebooks/
│   └── chest_xray_cnn.ipynb     # Model training and evaluation notebook
│
├── src/
│   ├── model.py                 # CNN architecture
│   └── preprocess.py            # Image preprocessing pipeline
│
├── outputs/
│   ├── model/                   # Saved trained model
│   └── results/                 # Accuracy plots, confusion matrix
│
├── requirements.txt
└── README.md
```

---

## 🧠 Model Architecture

- Convolutional Neural Network (CNN)
- Multiple Conv2D + MaxPooling layers
- Dropout for regularisation
- Dense output layer with Softmax activation (multi-class classification)

---

## 📈 Results

- Classification of: Normal, Pneumonia, Tuberculosis, Lung Cancer
- Evaluated using: Accuracy, Loss curves, Confusion Matrix

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/AmerAhmed-creator/chest-xray-disease-detection.git
cd chest-xray-disease-detection

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook notebooks/chest_xray_cnn.ipynb
```

---

## 📜 Requirements

```
tensorflow
keras
opencv-python
numpy
pandas
matplotlib
jupyter
```

---

## 👤 Author

**Amer Ahmed Mohammed**
[GitHub](https://github.com/AmerAhmed-creator) • [Email](mailto:mdamerahmedoffical@gmail.com)
