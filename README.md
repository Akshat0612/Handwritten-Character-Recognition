# Handwritten Character Recognition

## Overview

This project implements a handwritten character recognition system using the EMNIST Letters dataset. The goal is to automatically recognize handwritten alphabet characters and convert them into machine-readable text, supporting applications such as document digitization, archival systems, and automated data entry.

The project explores both classical machine learning and deep learning approaches, comparing their performance on a large-scale handwritten character dataset.

## Features

* Handwritten alphabet character recognition
* Image preprocessing and normalization
* Comparative evaluation of multiple machine learning models
* Convolutional Neural Network (CNN) implementation
* Performance analysis using accuracy and confusion matrices

## Dataset

The project uses the **EMNIST Letters Dataset**, which contains handwritten alphabet characters collected from a large number of writers.

Dataset Statistics:

* Training Images: 88,800
* Test Images: 14,800
* Classes: 26 English alphabet letters

## Data Preprocessing

To improve model performance, the following preprocessing steps were applied:

* Image rotation correction
* Horizontal flipping
* Pixel normalization
* Image reshaping for machine learning and CNN models

## Models Implemented

### Machine Learning Models

* K-Nearest Neighbors (KNN)
* Support Vector Machine (SVM)
* Logistic Regression
* Decision Tree

### Deep Learning Model

* Convolutional Neural Network (CNN)

## Evaluation

The models were evaluated using:

* Classification Accuracy
* Confusion Matrix Analysis

The project compares the effectiveness of traditional machine learning techniques with deep learning approaches for handwritten character recognition.

## Technologies Used

* Python
* NumPy
* Pandas
* Scikit-learn
* TensorFlow
* Keras
* Matplotlib
* Seaborn

## Applications

* Document Digitization
* Automated Data Entry
* Optical Character Recognition (OCR)
* Educational and Archival Systems

## Future Improvements

* Hyperparameter tuning
* Data augmentation
* Transfer learning approaches
* Real-time handwritten text recognition
* Deployment as a web application

## Author

Akshat Goyal
