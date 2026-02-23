# 🧠 MNIST Digit Classification using Deep Learning

## 📌 Project Overview

This project implements a handwritten digit classification model using
the MNIST dataset.\
A neural network is built using TensorFlow/Keras to classify digits
(0--9) from 28×28 grayscale images.

The goal of this project is to understand: - Image preprocessing\
- Neural network architecture\
- Loss functions\
- Optimizers\
- Model evaluation techniques

------------------------------------------------------------------------

## 📂 Dataset

-   60,000 training images
-   10,000 testing images
-   Image size: 28 × 28 pixels
-   Grayscale images (pixel values: 0--255)
-   10 classes (digits 0--9)

Each image contains 784 pixels (28×28).

------------------------------------------------------------------------

## 🛠️ Technologies Used

-   Python\
-   NumPy\
-   Matplotlib\
-   TensorFlow\
-   Keras\
-   Scikit-learn

------------------------------------------------------------------------

## 🏗️ Model Architecture

Input Layer (784 neurons)\
↓\
Dense Hidden Layer\
↓\
Dropout Layer\
↓\
Output Layer (10 neurons, Softmax)

-   Activation function: ReLU\
-   Output activation: Softmax\
-   Loss function: sparse_categorical_crossentropy\
-   Optimizer: Adam\
-   Evaluation metric: Accuracy

------------------------------------------------------------------------

## 🔄 Preprocessing Steps

1.  Reshaped 28×28 images into 784-length vectors.
2.  Normalized pixel values using: X = X / 255.0
3.  Used sparse labels (no need for one-hot encoding).

------------------------------------------------------------------------

## 🚀 Training

Model trained using: model.fit(X_train, y_train, batch_size=batch_size,
epochs=epoch)

------------------------------------------------------------------------

## 📊 Evaluation

-   Accuracy score\
-   Confusion matrix\
-   Classification report

Predictions generated using: y_pred = model.predict(X_test)\
y_pred = np.argmax(y_pred, axis=1)

------------------------------------------------------------------------

## 📈 Results

The model typically achieves 97--99% accuracy depending on architecture
and epochs.

------------------------------------------------------------------------

## 💡 Future Improvements

-   Implement CNN instead of Dense layers\
-   Add EarlyStopping\
-   Hyperparameter tuning\
-   Data augmentation
