# Deep Learning with Keras: Iris Classification

This repository contains the code and resources for a hands-on session focused on building a Deep Learning model using **Keras**. The project demonstrates how to classify flowers from the **Iris dataset** using a Neural Network.

## 📄 Project Description

The purpose of this notebook is to provide a practical introduction to deep learning workflows. It covers the essential steps from data loading to model evaluation, designed specifically for an educational course setting.

The workflow includes:
1.  **Data Loading**: Importing the Iris dataset using Scikit-Learn.
2.  **Exploratory Data Analysis (EDA)**: Visualizing feature relationships using Seaborn.
3.  **Preprocessing**:
    * Standardizing features with `StandardScaler`.
    * One-hot encoding targets with `LabelBinarizer`.
4.  **Model Architecture**: Creating a Feed-Forward Neural Network using the Keras `Sequential` API.
5.  **Training & Evaluation**: Training the model and evaluating its performance using accuracy metrics and confusion matrices.

## 🔧 Dependencies

To run this notebook, you will need Python installed along with the following libraries:

* **TensorFlow / Keras**: Deep learning framework.
* **Scikit-Learn**: For dataset loading and preprocessing tools.
* **Pandas**: Data manipulation.
* **NumPy**: Numerical computations.
* **Matplotlib & Seaborn**: Data visualization.

## 🚀 Usage Instructions

1.  **Clone or Download** this repository.
2.  **Install Requirements** (if not already installed):
    ```bash
    pip install tensorflow scikit-learn pandas numpy matplotlib seaborn
    ```
3.  **Launch the Notebook**:
    ```bash
    jupyter notebook Deep_Learning_using_keras_.ipynb
    ```
4.  **Run Cells**: Execute the cells sequentially to observe the data analysis, model training, and final evaluation results.

## 📊 Dataset

The project uses the classic **Iris flower dataset**, which consists of 150 samples from three species of Iris (*Iris setosa*, *Iris virginica*, and *Iris versicolor*). Four features were measured from each sample: the length and the width of the sepals and petals.

## 🤝 Context

This code was written for a **hands-on deep learning session**. It serves as a foundational example for students learning to implement neural networks in Python.