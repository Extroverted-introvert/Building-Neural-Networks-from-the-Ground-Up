# From Scratch to PyTorch: A Deep Dive into Neural Networks

This repository contains a series of iPython notebooks designed as a hands-on, step-by-step guide to understanding and building neural networks. The project starts with the fundamental building block—the Perceptron—implemented from scratch in NumPy, and progressively builds up to a complete Multi-Layer Perceptron (MLP) trained on a real-world dataset using the PyTorch framework.

The core of this project is a binary classification task on the **Heart Disease dataset**, where we predict the presence or absence of heart disease based on patient data.

## 🚀 Project Overview

This project is structured as a learning journey across four key stages:

1.  **The Single Neuron:** Understanding how a single perceptron makes linear decisions.
2.  **The Power of Layers:** Building a Multi-Layer Perceptron (MLP) to handle non-linear patterns.
3.  **The Learning Mechanism:** Implementing backpropagation and gradient descent manually to see how a network learns.
4.  **The Modern Framework:** Abstracting the manual work by building, training, and evaluating an MLP using PyTorch.

## ✨ Key Concepts Covered

*   **Neural Network Fundamentals:** Perceptron, Multi-Layer Perceptron (MLP), Feedforward Networks.
*   **Core Mechanics:** Forward Pass, Backward Pass (Backpropagation), and the Chain Rule.
*   **Activation Functions:** Sigmoid, ReLU, LeakyReLU and their role in introducing non-linearity.
*   **Training & Optimization:** Gradient Descent, Loss Functions (MSE, BCE), and Optimizers (Adam).
*   **Implementation:** From-scratch implementation using **NumPy** to build intuition.
*   **Modern Deep Learning:** Practical application using **PyTorch**, including `nn.Module`, `autograd`, and the full training pipeline.
*   **Data Science Workflow:** Data preprocessing, feature scaling, train-test splitting, and model evaluation (accuracy, confusion matrix).

## 🗂️ Repository Structure

The project is divided into four notebooks, each focusing on a specific concept. They are designed to be followed in order.

### 1. `01_Perceptron_and_Binary_Classification.ipynb`

This notebook introduces the simplest neural network model: the Perceptron. It covers the theory of linear separability and demonstrates how a single neuron can act as a binary classifier.

**In this notebook, you will:**
*   Understand the structure of a single perceptron.
*   Implement the perceptron learning rule from scratch using NumPy.
*   Visualize how a linear decision boundary is learned.
*   Discover the limitations of linear models when applied to non-linearly separable data like the Heart Disease dataset.

### 2. `02_Multilayer_Perceptron_Deeply.ipynb`

Building on the limitations of the single perceptron, this notebook introduces the Multi-Layer Perceptron (MLP). It focuses on the importance of hidden layers and non-linear activation functions for modeling complex patterns.

**In this notebook, you will:**
*   Implement a manual forward pass for an MLP in both NumPy and PyTorch.
*   Visualize how hidden layers transform the input space using activation maps.
*   Understand why non-linear activations (like ReLU and Sigmoid) are crucial for a network's learning capacity.
*   Apply the MLP concept to the Heart Disease dataset to see its potential.

### 3. `03_Backpropagation.ipynb`

This notebook demystifies the learning process of a neural network by manually implementing the backpropagation algorithm. It breaks down the math of gradient descent and the chain rule into understandable code.

**In this notebook, you will:**
*   Derive the gradients for a 2-layer neural network step-by-step.
*   Implement a full backward pass from scratch in NumPy.
*   Create a complete training loop to update model weights and biases manually.
*   Visualize the training process by plotting the loss curve over epochs.

### 4. `04_MLPs_with_PyTorch.ipynb`

This final notebook transitions from manual implementations to a modern deep learning framework. It demonstrates how to build, train, and evaluate the same MLP for the Heart Disease classification task efficiently using PyTorch.

**In this notebook, you will:**
*   Define a neural network using PyTorch's `nn.Sequential` module.
*   Prepare data using PyTorch Tensors and `sklearn` for preprocessing.
*   Use high-level tools like `nn.BCELoss` and the `Adam` optimizer.
*   Write a standard PyTorch training loop and evaluate the model's performance with accuracy and a confusion matrix.

## 💾 Dataset

This project uses the **Heart Disease Data Set** from the UCI Machine Learning Repository. The goal is to perform binary classification to predict the presence (`1`) or absence (`0`) of heart disease. The dataset is included in the repository as `heart.csv`.

## ⚙️ Getting Started

### Prerequisites

You need Python 3.x and the following libraries installed.

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/your-username/your-repository-name.git
    cd your-repository-name
    ```

2.  Install the required packages:
    ```bash
    pip install -r requirements.txt
    ```

    **`requirements.txt`**
    ```
    numpy
    pandas
    matplotlib
    seaborn
    scikit-learn
    torch
    ```

### How to Use

The notebooks are numbered and intended to be run in sequence for a complete learning experience.

1.  Start with `01_Perceptron_and_Binary_Classification.ipynb`.
2.  Proceed through `02_MLP_Deeply.ipynb` and `03_Backpropagation.ipynb`.
3.  Conclude with `04_MLPs_with_PyTorch.ipynb` to see everything come together.

Open the notebooks in a Jupyter environment (like Jupyter Lab or VS Code) and run the cells.

## 📊 Key Visualizations

Throughout the notebooks, you will generate several visualizations to build intuition, including:

| Decision Boundary (Perceptron) |  Activations Visualization (MLP) | Loss Curve (Training) | Confusion Matrix (Evaluation) |
| :---: | :---: | :---: | :---: |
| <img src="perceptron-decision-boundary.png" width="200"/> | <img src="activation-visualization.png" width="200"/> | <img src="loss_curve.png" width="200"/> | <img src="confusion-matrix.png" width="200"/> |
