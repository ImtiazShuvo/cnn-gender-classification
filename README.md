# CNN-Based Gender Classification from Facial Images

This project implements a **Convolutional Neural Network (CNN)** to predict gender from grayscale facial images.  
The model learns facial features directly from pixel data and performs binary gender classification using a deep learning pipeline built with **TensorFlow / Keras**.

The dataset contains facial images represented as flattened pixel arrays along with metadata such as **age, ethnicity, and gender labels**. The images are reconstructed into **48 × 48 grayscale facial images** before being used for model training.

The objective of this project is to demonstrate how convolutional neural networks can automatically learn discriminative facial features for classification tasks.

---

## Project Overview

The project follows a standard deep learning workflow:

1. Load and preprocess facial image dataset
2. Convert flattened pixel values into 2D grayscale images
3. Train a convolutional neural network for gender classification
4. Evaluate model performance using validation metrics
5. Visualize training and validation performance
6. Perform predictions on unseen facial images

The CNN architecture consists of multiple convolutional blocks for hierarchical feature extraction followed by dense layers for classification.

---

## Model Architecture

The CNN model contains the following components:

- Convolutional layers for spatial feature extraction
- Batch normalization for training stability
- Max pooling for spatial dimensionality reduction
- Fully connected dense layers for classification
- Dropout regularization to reduce overfitting

The final output layer uses a **sigmoid activation function** for binary gender classification.

---

## Training Process

The model is trained using:

- **Binary Cross Entropy loss**
- **Stochastic Gradient Descent (SGD) optimizer**
- **Batch training**
- **Validation split during training**

A custom callback is used to stop training early if the validation loss reaches a predefined threshold.

---

## Model Evaluation

During training, the following metrics are monitored:

- Training Loss
- Validation Loss
- Training Accuracy
- Validation Accuracy

Training curves are plotted to analyze the learning behavior and detect potential overfitting.

---

## Example Prediction

After training, the model is used to predict gender on unseen test images.  
The input image is expanded to match the expected batch format before being passed into the model for inference.

---

## Results

The trained CNN successfully learns meaningful facial features and achieves reasonable classification accuracy on validation data.  
The training and validation curves demonstrate stable learning and generalization.

Possible improvements for future work include:

- Data augmentation
- Hyperparameter tuning
- Transfer learning using pretrained CNN models
- Larger and more diverse datasets

---

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## Author

**Md Imtiaz Kamrul**

PhD Student  
Electrical and Computer Engineering  
The University of Alabama  

---
