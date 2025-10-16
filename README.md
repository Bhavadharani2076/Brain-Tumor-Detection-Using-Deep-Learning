# 🧠 NeuroScan – Brain Tumor Detection using EfficientNetV2L

**NeuroScan** is a deep learning–based project that detects **brain tumors from MRI scans** using the **EfficientNetV2L** architecture.  
This model leverages transfer learning to classify MRI images into *tumorous* and *non-tumorous* categories with high precision and speed.

---

## 📘 Project Overview

Brain tumor detection is a critical task in medical diagnostics. Manual identification of tumors from MRI scans is time-consuming and requires expert knowledge.  
This project demonstrates how **EfficientNetV2L**, a state-of-the-art CNN model, can be fine-tuned to detect brain tumors accurately using deep learning.

### 🔍 Key Features:
- Uses **EfficientNetV2L** for high accuracy and computational efficiency.  
- **Transfer learning and fine-tuning** for medical imaging tasks.  
- **Data augmentation** to improve generalization.  
- Clear **visualizations** of training accuracy, loss, and predictions.

---

## 📊 Dataset

**Dataset Source:** [The Cancer Imaging Archive (TCIA)](https://wiki.cancerimagingarchive.net/pages/viewpage.action?pageId=37224922)

This dataset contains MRI brain scan images categorized into:
- Tumor present  
- No tumor  

It is publicly available and widely used for deep learning research in medical imaging.

---

## ⚙️ Installation & Setup

You can run this notebook on **Google Colab** or in your **local environment** (GPU recommended).

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Bhavadharani2076/NeuroScan.git
cd NeuroScan
```

### 2️⃣ Install Dependencies
Ensure Python ≥ 3.8 is installed.

```bash
pip install tensorflow keras numpy pandas matplotlib scikit-learn opencv-python
```

---

## 🚀 How to Run

1. Open the Jupyter notebook:
   ```bash
   jupyter notebook EfficientNetV2L.ipynb
   ```
2. Run all the cells sequentially.  
3. The notebook will:
   - Load and preprocess MRI scan data  
   - Build and compile the EfficientNetV2L model  
   - Train and validate the model  
   - Display accuracy, loss curves, and predictions  

---

## 🧩 Model Architecture

EfficientNetV2L is a powerful CNN model designed for optimal efficiency and accuracy.  
It uses **progressive learning**, **compound scaling**, and **depth-wise convolutions** to achieve high performance on complex image classification tasks.

In this project:
- Pretrained weights from ImageNet are used.  
- Custom dense and dropout layers are added for binary classification.  
- The model is fine-tuned on the MRI dataset for enhanced medical image performance.

---

## 🧑‍💻 Author

**S Bhavadharani**  
GitHub: [@Bhavadharani2076](https://github.com/Bhavadharani2076)  
Domain: Deep Learning | Medical Imaging  
Project Type: Academic / Research  

---

## 📚 References

- [EfficientNetV2: Smaller Models and Faster Training](https://arxiv.org/abs/2104.00298)  
- [TensorFlow Official Documentation](https://www.tensorflow.org/)  
- [The Cancer Imaging Archive (TCIA)](https://wiki.cancerimagingarchive.net/pages/viewpage.action?pageId=37224922)

---

## 🩺 Disclaimer

This project is for **educational and research purposes only**.  
It should **not** be used for real-world medical diagnosis without proper clinical validation.

---
