# Diabetic Retinopathy Detection Using ResNet18

## About the Project
This is an introductory Deep Learning project developed as part of my college coursework.

The project uses Transfer Learning with a pretrained ResNet18 model to classify retinal fundus images into five diabetic retinopathy severity levels.

It demonstrates the application of Deep Learning and Computer Vision in medical image classification.

## Technologies Used
- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn
- PIL (Pillow)

## Deep Learning Model
- ResNet18
- Transfer Learning
- Convolutional Neural Network (CNN)

## Dataset
## Dataset

Dataset: [Diabetic Retinopathy 224x224 (2019) – Kaggle](https://www.kaggle.com/datasets/sovitrath/diabetic-retinopathy-224x224-2019-data)

The dataset contains preprocessed retinal fundus images resized to 224×224 pixels for diabetic retinopathy classification.

The dataset was downloaded using the KaggleHub Python library.

```python
import kagglehub

path = kagglehub.dataset_download(
    "sovitrath/diabetic-retinopathy-224x224-2019-data"
)

print(path)
```

## Project Workflow
1. Load retinal fundus images.
2. Resize images to 224 × 224 pixels.
3. Apply image preprocessing and data augmentation.
4. Split the dataset into 80% training and 20% validation.
5. Load a pretrained ResNet18 model.
6. Modify the final fully connected layer for five-class classification.
7. Train the model using the Adam optimizer and CrossEntropyLoss.
8. Evaluate predictions and visualize classification results.

## Diabetic Retinopathy Classes
- 0 – No DR
- 1 – Mild
- 2 – Moderate
- 3 – Severe
- 4 – Proliferative DR

## Evaluation
- Training and validation accuracy
- Confusion matrix
- Classification report
- Sample prediction visualization

## Purpose
This project helped me understand Deep Learning fundamentals, CNN architectures, transfer learning, image preprocessing, and multi-class image classification.

## Disclaimer
Built this project solely for learning and educational purposes. It isn't an official medical tool, so please don't rely on it for a diagnosis, always check in with a real doctor for medical advice.
