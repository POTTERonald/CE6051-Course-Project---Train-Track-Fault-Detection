# 🚄 Railway Track Fault Detection using CNN
<h3 align="center">Project Members</h3>
<p align="center">
  Saumy Tiwari &emsp; Prashant Baranwal &emsp; Vikash Singh Tomar &emsp; Shreyas Rao &emsp; Ryan Lobo &emsp; Siddharth Nair
</p>

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://www.tensorflow.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A deep learning–based system to **automatically detect railway track faults** from images, improving safety and reducing manual inspection efforts.  
The model classifies **224×224 RGB images** into 10 defect categories, including **Crack**, **Indentations**, **Squats**, and **Non-defective**.

---

## 📌 Features
- **Custom CNN Architecture** with 8 convolutional layers, batch normalization, dropout, and dense layers.
- **10-class classification** of structural defects.
- **Visualization tools** for filters, activations, and weight distributions.
- Achieved **81.63% training accuracy** and **53.27% validation accuracy**.
- **Web-based demo** for real-time predictions.

---

## 🛠 Tech Stack
- **Python**  
- **TensorFlow / Keras**  
- **Google Colab** (Training)  
- **Matplotlib, Seaborn** (Visualization)

---

## 📊 Results

| Metric              | Value   |
|---------------------|---------|
| Training Accuracy   | 81.63%  |
| Validation Accuracy | 53.27%  |
| Epochs              | 30      |
| Classes             | 10      |

---

## 🔍 Insights
**Strengths**
- Strong learning for frequent defect classes (e.g., Crack).
- Clean architecture with smooth convergence.
- Effective feature hierarchy as seen in activation maps.

**Limitations**
- Class imbalance affects rare defect categories (Squats, Missing Hook).
- Overfitting observed after ~15 epochs.

---

## 🚀 How to Run
1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git

2. Install dependencies:
   ```bash
   pip install -r requirements.txt

3. Open the training notebook:
   [Colab Link](https://colab.research.google.com/drive/1xz0ijryHnDZoF0HfOvEU-eovaOoYfcS8?usp=sharing)

---

## 📂 Dataset & Resources
- Dataset: [Google Drive Link](https://drive.google.com/drive/folders/1RET4FEspKf6v8Q6eIfJ2Prs8YkOQdJA3)
- Model & Code: [Colab Notebook](https://colab.research.google.com/drive/1xz0ijryHnDZoF0HfOvEU-eovaOoYfcS8?usp=sharing)
- Live Demo: [Web App](https://cheerful-mouse-eagerly.ngrok-free.app/)
- Project Report: [CE6051 ML in Civil Engineering Group Project](https://drive.google.com/file/d/1DKTFu_nRtc1PxW-Igaseex7-_efM3UBe/view?usp=sharing)



