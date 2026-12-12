
# Problem Set 01: Chest X-Ray Classification Using CNN

## 1. Project Overview
This project classifies pediatric chest X-ray images
into NORMAL and PNEUMONIA categories using CNN.

## 2. Dataset Description
The dataset contains three folders:
- Train
- Test
- Validation

Each folder contains:
- NORMAL
- PNEUMONIA

## 3. Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn

## 4. Data Preprocessing
- Images resized to 180x180 pixels.
- Images converted to grayscale.
- Pixel values normalized between 0 and 1.
- Batch size set to 32.

## 5. CNN Architecture
- Convolutional Layers
- Max Pooling Layers
- Flatten Layer
- Dense Layer
- Dropout Layer
- Sigmoid Output Layer

## 6. Model Training
- Optimizer: Adam
- Loss: Binary Crossentropy
- Epochs: 10

## 7. Model Evaluation
Test Accuracy: 80%

NORMAL Recall: 48%
PNEUMONIA Recall: 99%

## 8. Findings
The model performed better at identifying
PNEUMONIA images than NORMAL images.

Further improvements are needed to improve
the classification of NORMAL images.

## 9. Conclusion
A CNN model was developed for educational
chest X-ray image classification.

This model is not intended for clinical diagnosis.
