# Heart Disease Prediction Using Artificial Neural Networks

## Project Overview

This project focuses on predicting the presence of heart disease using an Artificial Neural Network (ANN) for binary classification.

The workflow includes data exploration, preprocessing, feature engineering, neural network development, model training, and performance evaluation.

A Logistic Regression model is also implemented as a baseline to compare its performance with the ANN model.

## Dataset

The dataset contains 918 records and 11 input features.

- **Number of samples:** 918
- **Number of input features:** 11
- **Target variable:** `HeartDisease`
- **Task:** Binary Classification

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib

## Project Workflow

### 1. Data Preprocessing

Numerical and categorical features are processed separately.

- Applied Min-Max Scaling to numerical features.
- Applied One-Hot Encoding to categorical features.
- Split the dataset into training, validation, and test sets.
- Fitted preprocessing transformations only on the training data to prevent data leakage.

### 2. ANN Model Architecture

A fully connected neural network was developed using TensorFlow/Keras.

The architecture consists of:

| Layer | Configuration |
|---|---|
| Input Layer | 20 features |
| Dense Layer 1 | 64 neurons, ReLU |
| Dropout | 0.3 |
| Dense Layer 2 | 32 neurons, ReLU |
| Output Layer | 1 neuron, Sigmoid |

**Total trainable parameters:** 3,457

### 3. Model Training

The model was trained using the following configuration:

- **Optimizer:** Adam
- **Learning Rate:** 0.001
- **Loss Function:** Binary Crossentropy
- **Batch Size:** 32
- **Maximum Epochs:** 200
- **Early Stopping:** Patience = 15
- **Best Epoch:** 8

Early Stopping was used to monitor validation loss and restore the model weights from the best-performing epoch.

## Model Evaluation

The final ANN model was evaluated on an independent test set containing 138 samples.

### Test Set Performance

| Metric | Score |
|---|---:|
| Accuracy | 88.41% |
| Precision | 88.46% |
| Recall | 90.79% |
| F1-Score | 89.61% |
| ROC-AUC | 0.926 |

### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

### ROC Curve

![ROC Curve](results/roc_curve.png)

### Training History

![Training History](results/training_history.png)

## Model Comparison

ANN and Logistic Regression were compared using the validation set.

### Validation Set Results

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 84.06% | 83.75% | 88.16% | 85.90% | 92.17% |
| ANN | 84.78% | 84.81% | 88.16% | 86.45% | 91.81% |

The ANN achieved slightly higher Accuracy, Precision, and F1-Score, while Logistic Regression achieved a slightly higher ROC-AUC.

The performance differences are relatively small and do not establish a definitive advantage for either model.

**Note:** The results above are based on the validation set. The ANN test set results are reported separately in the Model Evaluation section.

## Conclusion

This project demonstrates the implementation of an Artificial Neural Network for a binary classification problem.

The ANN achieved 88.41% accuracy and a ROC-AUC of 0.926 on the independent test set.

The comparison with Logistic Regression also highlights the importance of evaluating neural networks against simpler machine learning approaches.

## Project Structure

```text
01-Heart-Disease-Prediction/
│
├── heart_disease_prediction.ipynb
├── README.md
│
└── results/
    ├── training_history.png
    ├── confusion_matrix.png
    └── roc_curve.png