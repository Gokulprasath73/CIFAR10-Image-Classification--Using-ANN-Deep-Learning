# 🖼️ CIFAR-10 Image Classification using Artificial Neural Network (ANN)

## 📌 Project Overview

This project implements an **Artificial Neural Network (ANN)** to classify color images from the **CIFAR-10** dataset using **TensorFlow** and **Keras**.

The model is trained to classify images into one of the following ten categories:

- ✈️ Airplane
- 🚗 Automobile
- 🐦 Bird
- 🐱 Cat
- 🦌 Deer
- 🐶 Dog
- 🐸 Frog
- 🐴 Horse
- 🚢 Ship
- 🚚 Truck

---

## 📂 Dataset

The project uses the **CIFAR-10** dataset available in Keras.

- 50,000 Training Images
- 10,000 Testing Images
- Image Size: 32 × 32
- RGB Color Images
- 10 Classes

Dataset Loading:

```python
from tensorflow.keras.datasets import cifar10

(X_train, y_train), (X_test, y_test) = cifar10.load_data()
```

---

## 🛠 Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Pillow
- Jupyter Notebook


## 📊 Model Training

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Activation: ReLU & Softmax
- Epochs: 20
- Batch Size: 32

---

## 📁 Project Structure

```
CIFAR10-ANN-Image-Classification/
│
├── CIFAR10_ANN.ipynb
├── README.md
├── requirements.txt
└── images/
```

📌 Note

This project uses a fully connected **Artificial Neural Network (ANN)** for educational purposes. While ANN can perform image classification, **Convolutional Neural Networks (CNNs)** generally achieve significantly better accuracy on image datasets like CIFAR-10.



**Gokul Prasath**

If you found this project helpful, feel free to ⭐ star this repository.
