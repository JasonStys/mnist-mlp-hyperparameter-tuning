# MNIST MLP Hyperparameter Tuning

This repository contains a CS478 deep learning notebook that trains and compares multilayer perceptron models on the MNIST handwritten digit dataset. The project explores how hidden layer count, activation function, and learning rate affect validation accuracy.

## Project Overview

The notebook builds fully connected neural networks using TensorFlow and Keras. It loads the MNIST dataset, flattens each 28 by 28 image into a 784 feature vector, normalizes pixel values, one hot encodes digit labels, trains a baseline model, plots training performance, and then runs a small hyperparameter experiment across eight model configurations.

The goal is to compare how different model settings influence classification accuracy on handwritten digits.

## Dataset

The project uses the MNIST handwritten digit dataset.

- Training images: 60,000
- Validation images: 10,000
- Image size: 28 by 28 pixels
- Flattened input size: 784 features
- Number of classes: 10 digits

## Model Design

The notebook uses a configurable multilayer perceptron builder.

The model supports:

- 2 or 3 hidden layers
- ReLU or sigmoid activation
- Different SGD learning rates
- 64 hidden units per layer
- Softmax output layer for 10 digit classes

The baseline model used:

```text
Hidden layers: 2
Activation function: ReLU
Learning rate: 0.1
Hidden units per layer: 64
Optimizer: SGD
Loss function: categorical cross entropy
Epochs: 20
```

The baseline model reached:

```text
Validation accuracy: 97.32 percent
```

## Hyperparameter Experiments

The notebook evaluates eight configurations.

| Hidden Layers | Activation Function | Learning Rate | Validation Accuracy |
| --- | --- | --- | --- |
| 2 | ReLU | 0.10 | 97.05 percent |
| 2 | ReLU | 0.01 | 92.96 percent |
| 2 | ReLU | 0.50 | 97.70 percent |
| 2 | Sigmoid | 0.10 | 92.77 percent |
| 2 | Sigmoid | 0.01 | 68.95 percent |
| 2 | Sigmoid | 0.50 | 96.81 percent |
| 3 | Sigmoid | 0.10 | 90.97 percent |
| 3 | ReLU | 0.10 | 97.42 percent |

## Key Findings

The strongest result came from the two hidden layer ReLU model with a learning rate of 0.50, which reached 97.70 percent validation accuracy.

ReLU performed consistently well across tested learning rates.

Sigmoid performed poorly with the lowest learning rate of 0.01, reaching 68.95 percent validation accuracy.

Adding a third hidden layer did not automatically improve performance. The three layer ReLU model performed well, but the two layer ReLU model with the higher learning rate had the best result.

## Training Visualizations

The notebook includes plots for:

- Training accuracy
- Validation accuracy
- Training loss
- Validation loss

These plots show that validation accuracy increased quickly over the first few epochs, while loss decreased as training progressed.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- pandas
- Matplotlib
- Jupyter Notebook
- Google Colab

## Repository Structure

```text
.
├── Jason_Stys_CS_478_01_CA6_Playing_with_hyperparameters.ipynb
├── Jason_Stys_CS_478-01_CA6_Playing_with_hyperparameters-1.pdf
├── README.md
└── requirements.txt
```

## How to Run

Clone the repository.

```bash
git clone https://github.com/your-username/mnist-mlp-hyperparameter-tuning.git
cd mnist-mlp-hyperparameter-tuning
```

Install the required packages.

```bash
pip install tensorflow pandas matplotlib notebook
```

Launch Jupyter Notebook.

```bash
jupyter notebook
```

Open the notebook file and run all cells from top to bottom.

## Skills Demonstrated

- TensorFlow and Keras model development
- MNIST image classification
- Neural network hyperparameter tuning
- Fully connected neural network design
- Activation function comparison
- Learning rate comparison
- Model training and validation
- Accuracy and loss visualization
- TensorFlow Dataset pipeline usage
- Jupyter Notebook workflow

## Possible Future Improvements

- Add confusion matrix evaluation
- Add test set evaluation
- Compare Adam and SGD optimizers
- Add dropout and batch normalization experiments
- Add early stopping
- Save the best model automatically
- Convert the experiment loop into a reusable training script
