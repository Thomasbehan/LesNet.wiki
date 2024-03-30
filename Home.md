![GitHub stars](https://img.shields.io/github/stars/Thomasbehan/SkinVestigatorAI?style=social) ![GitHub forks](https://img.shields.io/github/forks/Thomasbehan/SkinVestigatorAI?style=social) ![GitHub issues](https://img.shields.io/github/issues/Thomasbehan/SkinVestigatorAI)

Welcome to the SkinVestigatorAI wiki! SkinVestigatorAI is an AI tool designed to assist medical professionals in the early detection of skin cancer. By leveraging deep learning techniques and a dataset of skin lesion images, SkinVestigatorAI is capable of classifying skin lesions as benign or malignant with high accuracy. This wiki provides an overview of the project, its components, and the underlying technology.

## Table of Contents

1. [Mission Statement](#mission-statement)
2. [Dataset](#dataset)
3. [Model Architecture](#model-architecture)
4. [Training Process](#training-process)
5. [Evaluation and Performance](#evaluation-and-performance)
6. [Potential Applications](#potential-applications)
7. [Future Improvements](#future-improvements)

## Mission Statement

To leverage the power of artificial intelligence to improve early detection and diagnosis of skin cancer. We believe that by providing a user-friendly, accurate, and reliable tool for medical professionals, we can help save lives and foster increased interest in using AI to solve complex medical problems.

Skin cancer is one of the most common types of cancer worldwide, and early detection is crucial for successful treatment. The SkinVestigatorAI project aims to provide a tool that can help medical professionals quickly and accurately assess skin lesions to determine whether they are benign or malignant.

## Dataset
The DataScraper tool within this application is designed to download and preprocess skin lesion images from the ISIC Archive for use in machine learning projects. The images
are stored in three separate directories for training, validation, and testing, featuring a total of 40,194 images. This substantial dataset aims to provide a comprehensive basis for accurate skin lesion analysis and classification.

The data is organised as follows:
- Train: 32,155 images
- Test: 8,039 images

### Data Source
The dataset used for training the model is sourced from the International Skin Imaging Collaboration (ISIC) Archive. The ISIC Archive is a large-scale resource for skin image analysis, providing open access to a wide variety of images for the development and evaluation of automated diagnostic systems.

For more information about the ISIC Archive and to access the data, visit [ISIC Archive](https://www.isic-archive.com).

### Data Organization
The images are organized into three folders:

1. `data/train`: Contains 80% of the total images, which are used for training the model.
2. `data/test`: Contains 20% of the total images, used for testing the model's performance during and after training.

## Model Architecture

The architecture is meticulously designed to capture the intricate patterns and features of skin lesions through multiple stages of convolutional layers, each followed by max pooling to reduce spatial dimensions and dropout layers to prevent overfitting. The model's core is structured as follows:

See the [Model Architecture](Model-Architecture.md) wiki page for more details on the model structure and design choices.

## Training Process

The model is trained using a combination of data augmentation, optimization techniques, and callbacks to ensure the best possible performance. The training process consists of several steps, including preprocessing the data, building the model, training the model, evaluating the model, and saving the model.

For a detailed explanation of the training process, refer to the [Training Process](Training-Process.md) wiki page.

## Evaluation and Performance

The performance of the SkinVestigatorAI model is evaluated using metrics such as accuracy, precision, recall, and F1 score. The model demonstrates high accuracy in classifying skin lesions as benign or malignant, making it a valuable tool for medical professionals.

## Potential Applications

The SkinVestigatorAI can be used in a variety of settings, including:

- Assisting dermatologists in the diagnosis of skin cancer
- Screening tool for general practitioners to identify patients who may require further evaluation by a specialist
- Educational tool for medical students and professionals to improve their diagnostic skills
- Etc...