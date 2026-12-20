# Brain Tumor Classification Using CNN

## Project Overview
This project uses a Convolutional Neural Network (CNN) to classify brain MRI images into four categories based on their characteristics.

The model is trained to identify the following categories:
- Glioma
- Meningioma
- No Tumor
- Pituitary

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-image
- Jupyter Notebook

## Project Workflow
1. Dataset Loading
2. Training and Testing Data Preparation
3. Image Reading and Preprocessing
4. Image Resizing to 150 × 150 pixels
5. Label Encoding
6. Conversion of Images into NumPy Arrays
7. CNN Architecture Design
8. Model Compilation
9. Model Training
10. Model Evaluation
11. Brain MRI Image Classification

## Deep Learning Model
Convolutional Neural Network (CNN)

### Model Architecture
- Convolutional Layer: 32 filters
- Max Pooling Layer
- Flatten Layer
- Dense Layer: 100 neurons
- Dense Layer: 50 neurons
- Output Layer: 4 neurons

## Model Configuration
- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Activation Functions: ReLU and Softmax
- Epochs: 100
- Batch Size: 100

## Classification Categories
1. Glioma
2. Meningioma
3. No Tumor
4. Pituitary

## Learning Outcomes
- Understanding Convolutional Neural Networks.
- Working with medical image datasets.
- Image preprocessing and resizing.
- Building CNN models using TensorFlow and Keras.
- Implementing multi-class image classification.
- Evaluating deep learning models.

## Disclaimer
This project is developed for educational purposes only. It is not intended for medical diagnosis or clinical decision-making.
