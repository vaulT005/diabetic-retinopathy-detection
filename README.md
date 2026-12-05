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
Retinal fundus images from the Kaggle Diabetic Retinopathy dataset (2019).

The images are organized into class-specific folders and processed using PyTorch's ImageFolder.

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
This project is developed for educational purposes only. It is not a clinically validated diagnostic system and should not be used as a substitute for professional medical examination.
