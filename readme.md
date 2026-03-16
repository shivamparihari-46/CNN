# Handwritten Digit Classification (MNIST)

This project implements different neural network models to classify handwritten digits using the **MNIST dataset**. The goal is to compare the performance of a **Perceptron, Artificial Neural Network (ANN), and Convolutional Neural Network (CNN)**.

## Dataset

The project uses the **MNIST dataset**, which contains grayscale images of handwritten digits (0–9).

* Image size: **28 × 28 pixels**
* Total classes: **10 digits (0–9)**

Files used:

* `mnist_train.csv`
* `mnist_test.csv`

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* TensorFlow / Keras

## Project Workflow

### 1. Data Loading

The MNIST dataset is loaded from CSV files using Pandas.

### 2. Data Preprocessing

* Separate features and labels
* Normalize pixel values (divide by 255)
* Reshape images into **28×28 format**
* Convert labels to **one-hot encoding**

### 3. Models Implemented

#### Perceptron

A simple neural network with:

* Flatten layer
* Dense output layer with softmax activation

#### Artificial Neural Network (ANN)

A deeper network with:

* Flatten layer
* Two hidden dense layers
* ReLU activation
* Softmax output layer

#### Convolutional Neural Network (CNN)

A CNN architecture with:

* Convolution layers
* Max pooling layers
* Fully connected layers
* Softmax output layer

### 4. Training

Models are trained using:

* **Categorical Crossentropy loss**
* **Adam / SGD optimizer**
* **Batch size: 32**
* **Epochs: 5**

### 5. Evaluation

Each model is evaluated on the test dataset and accuracy is compared.

## Results

The CNN model generally performs better than the Perceptron and ANN due to its ability to capture spatial features in images.

## How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/your-repo-name.git
```

2. Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
```

3. Run the notebook

```bash
jupyter notebook CNN.ipynb
```

## Author

Shivam Parihari

Thanks for visiting❤️
