# 🖼️ CIFAR-10 Image Classification using CNN, Mini-VGGNet & Transfer Learning

## 📌 Project Overview

This project implements and compares multiple deep learning models for image classification using the CIFAR-10 dataset. The project includes data preprocessing, exploratory data analysis (EDA), CNN model development, transfer learning, model evaluation, and visualization techniques to understand how Convolutional Neural Networks learn image features.

---

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA) on the CIFAR-10 dataset.
- Preprocess image data for deep learning.
- Build a Baseline CNN model.
- Develop a deeper Mini-VGGNet architecture.
- Apply Transfer Learning using MobileNetV2.
- Compare the performance of different models.
- Visualize CNN learning using Feature Maps, Learned Filters, and GradCAM.

---

## 📂 Dataset

- **Dataset:** CIFAR-10
- **Training Images:** 50,000
- **Testing Images:** 10,000
- **Classes:** 10
  - Airplane
  - Automobile
  - Bird
  - Cat
  - Deer
  - Dog
  - Frog
  - Horse
  - Ship
  - Truck

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- OpenCV

---

## 📊 Models Implemented

### 1. Baseline CNN
- 2 Convolution Layers
- MaxPooling
- Dropout
- Dense Layers

### 2. Mini-VGGNet
- Multiple Convolution Blocks
- MaxPooling
- Dropout
- Fully Connected Layer

### 3. MobileNetV2 (Transfer Learning)
- ImageNet Pretrained Weights
- Global Average Pooling
- Custom Classification Head

---

## 📈 Results

| Model | Test Accuracy |
|--------|--------------:|
| Baseline CNN | **81.21%** |
| Mini-VGGNet | **87.21%** |
| MobileNetV2 | **31.33%** |

**Best Performing Model:** Mini-VGGNet (87.21%)

---

## 📌 Evaluation Techniques

- Accuracy & Loss Curves
- Confusion Matrix
- Classification Report
- Misclassified Image Analysis
- Feature Map Visualization
- Learned Filter Visualization
- GradCAM Heatmaps
- Model Performance Comparison

---

## 📁 Project Structure

```
CNN/
│── models/
│── images/
│── report/
│── notebook.ipynb
│── README.md
│── requirements.txt
```

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/CNN.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook and run all cells.

---

## 📷 Project Outputs

- Sample Images
- Class Distribution
- Pixel Distribution
- Training Accuracy & Loss Graphs
- Confusion Matrix
- Feature Maps
- Learned Filters
- GradCAM Heatmaps
- Model Comparison Graph

---

## 📚 Future Improvements

- Fine-tune MobileNetV2
- Experiment with ResNet and EfficientNet
- Hyperparameter Optimization
- Deploy the model as a web application

---

## 👨‍💻 Author

**Shrey Patel**

B.Tech Computer Science Engineering

Interested in Artificial Intelligence, Machine Learning, Deep Learning, NLP, and Computer Vision.

---
