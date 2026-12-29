
# AI-Based Brain Tumor Classification Using Deep Learning

## Project Overview

This project aims to develop a deep learning-based
system for classifying brain MRI images using
Convolutional Neural Networks (CNN).

The model analyzes MRI images and classifies them
into four categories:

1. Glioma
2. Meningioma
3. Pituitary Tumor
4. No Tumor

The objective is to explore the application of
artificial intelligence and deep learning in
medical image analysis.

## Research Objectives

- Develop a CNN-based image classification model.
- Perform preprocessing of MRI images.
- Train and evaluate a deep learning model.
- Compare classification performance.
- Analyze model predictions.
- Explore explainable AI for medical imaging.

## Dataset

Dataset: Brain Tumor MRI Dataset

Source: Kaggle

Dataset link:
https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

The dataset contains MRI images belonging to
four different classification categories.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- OpenCV

## Deep Learning Architecture

Convolutional Neural Network (CNN)

Main components:

1. Image Input Layer
2. Convolutional Layers
3. ReLU Activation
4. Max Pooling
5. Flatten Layer
6. Fully Connected Layers
7. Softmax Classification Layer

## Methodology

1. Dataset collection
2. MRI image preprocessing
3. Image resizing and normalization
4. Training and testing dataset preparation
5. CNN architecture development
6. Model training
7. Model validation
8. Performance evaluation
9. Prediction visualization

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Project Structure

brain-tumor-classification/

├── README.md

├── brain_tumor_classification.ipynb

├── models/

│   └── brain_tumor_model.keras

├── outputs/

│   ├── accuracy_graph.png

│   ├── loss_graph.png

│   └── confusion_matrix.png

└── dataset/

    ├── Training/

    └── Testing/

## Installation

Install the required libraries:

pip install tensorflow numpy pandas matplotlib
pip install scikit-learn opencv-python

## How to Run

1. Download the dataset from Kaggle.
2. Extract the dataset into the project directory.
3. Open the Jupyter Notebook.
4. Install the required dependencies.
5. Execute the notebook cells.
6. Evaluate the trained model.

## Expected Outcomes

- Automated classification of MRI images.
- CNN-based image recognition.
- Performance evaluation using classification metrics.
- Visualization of training and validation performance.

## Future Scope

- Transfer learning using ResNet and EfficientNet.
- Explainable AI using Grad-CAM.
- Model generalization across different MRI datasets.
- Improved image preprocessing techniques.
- Investigation of advanced medical image analysis methods.

## Research Applications

This project explores the application of
deep learning in medical image analysis
and computer-assisted research.

## Author

G. Shyam Sai Charan

B.Tech - Computer Science and Engineering
Artificial Intelligence and Data Science

Chhattisgarh Swami Vivekanand Technical University
(CSVTU), Bhilai

## Disclaimer

This is an educational and research project.
It is not a clinically validated diagnostic system
and must not be used for medical diagnosis.
