# Pneumonia Detection Using Deep Learning and Computer Vision

## Project Overview
This healthcare AI project applies a Convolutional Neural Network (CNN) to classify chest X-ray images as normal or pneumonia. The project was developed as part of Health Data Science coursework at Cornell University.

## Dataset

The project uses the Chest X-Ray Images (Pneumonia) dataset from Kaggle.

| Dataset Split | Images |
|---|---:|
| Training (sampled) | 1,739 |
| Validation | 16 |
| Testing | 624 |
| Total used | 2,379 |

## Technologies Used

- Python
- PyTorch
- Torchvision
- Scikit-learn
- NumPy
- Matplotlib
- Seaborn
- KaggleHub
- Jupyter Notebook

## Model Architecture

A custom convolutional neural network consisting of:

- Three convolutional layers with 16, 32 and 64 filters
- ReLU activation functions
- Max pooling layers
- Adaptive average pooling
- Fully connected layers
- Dropout regularization (50%)
- Sigmoid-based binary classification

## Methodology

- Dataset acquisition using KaggleHub
- Deterministic data sampling
- Image normalization and augmentation
- CNN architecture development
- Binary cross-entropy loss with logits
- Adam optimizer with a learning rate of 0.001
- StepLR learning rate scheduling
- Model training over 50 epochs
- Classification performance evaluation

## Model Performance

| Metric | Result |
|---|---:|
| Final training accuracy | 92.64% |
| Best validation accuracy | 56.25% |
| Test accuracy | 64% |
| Balanced accuracy | 52.35% |
| ROC-AUC | 80.04% |
| Average precision | 84.94% |
| Pneumonia precision | 64% |
| Pneumonia recall | 100% |
| Pneumonia F1-score | 78% |
| Macro F1-score | 43.37% |
| Training time | 30 minutes, 10 seconds |

## Limitations and Future Improvements

Although the model achieved high pneumonia recall, its ability to correctly classify normal images was limited. The difference between training and validation accuracy suggests poor generalization and possible overfitting.

Future improvements include:

- Expanding the validation dataset
- Addressing class imbalance
- Optimizing classification thresholds
- Hyperparameter tuning
- Transfer learning using pretrained CNN architectures
- Independent model validation

## Dataset Source

https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia

## Author

**Prince Annor**

Cornell University

Master of Engineering in Chemical Engineering — Data Science and Artificial Intelligence

## Disclaimer

This project is intended for academic and research purposes only. It is not a clinically validated diagnostic system.

