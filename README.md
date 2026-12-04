# Assignment 12 – Image Classification with a Neural Network (Fashion MNIST)

**Program:** Diploma in Business Intelligence Analyst (BIA) – Willis College
**Course:** Introduction to AI – Lesson 12: Neural Network and Deep Learning Basics
**Author:** Meryulis Zambrano

---

## Project Overview

This project builds, trains and evaluates a **feedforward Artificial Neural Network (ANN)** that classifies images of clothing into **10 categories**. It also compares several network designs and a traditional machine learning model (Logistic Regression) to show the advantages of deep learning.

---

## Dataset

**Fashion MNIST** (Zalando Research) – loaded directly with `tf.keras.datasets.fashion_mnist`.

- **70,000 grayscale images** of 28 x 28 pixels
- **60,000** training images and **10,000** test images
- **10 balanced classes** (6,000 training images each):

| Label | Class | Label | Class |
|---|---|---|---|
| 0 | T-shirt/top | 5 | Sandal |
| 1 | Trouser | 6 | Shirt |
| 2 | Pullover | 7 | Sneaker |
| 3 | Dress | 8 | Bag |
| 4 | Coat | 9 | Ankle boot |

**Why Fashion MNIST?** It contains everyday objects, it is more challenging than handwritten digits (some classes look very similar), and its small grayscale images are a good fit for a simple feedforward network.

---

## Methodology

### 1. Dataset Preparation
- Loaded the dataset with TensorFlow/Keras.
- Checked the class distribution (balanced).
- Visualized 6 sample images from each class.

### 2. Image Preprocessing
- **Normalization:** pixel values scaled from 0–255 to 0–1.
- **One-hot encoding** of the labels (required by categorical cross-entropy).
- **Data augmentation** with Keras preprocessing layers: rotation, translation, zoom and horizontal flip. (These layers are the current replacement for the deprecated `ImageDataGenerator`.)

### 3. Neural Network Implementation
- **Baseline model:** `Flatten` (784 inputs) → `Dense(128, ReLU)` → `Dense(10, Softmax)`
- **Compilation:** Adam optimizer, categorical cross-entropy loss, accuracy metric
- **Training:** batch size 64, 15 epochs, 10% validation split

### 4. Model Evaluation
- Accuracy, precision, recall and F1-score on the test set
- Classification report and confusion matrix
- F1-score by class and examples of misclassified images
- Training/validation loss and accuracy curves

### 5. Model Improvements (Experiments)

| Model | Hidden layers | Optimizer | Augmentation |
|---|---|---|---|
| Baseline | 128 | Adam | No |
| Model 2 | 256 + 128 | Adam | No |
| Model 3 | 256 + 128 + Dropout 0.3 | Adam | No |
| Model 4 | 256 + 128 + Dropout 0.3 | SGD | No |
| Model 5 | 256 + 128 + Dropout 0.3 | Adam | Yes |

### 6. Deep Learning vs Traditional ML
- A **Logistic Regression** model is trained on the same flattened images for comparison.

### 7. Application Demonstration
- Hypothetical use case: **automatic product categorization for an online fashion retailer**, including scalability, real-time processing and integration challenges.

---

## Results

The full results (comparison table, confusion matrix, classification report and graphs) are in the notebook and in the PDF report.

> Note: results can change slightly every time the models are trained, because neural networks start with random weights.

---

## Repository Files

| File | Description |
|---|---|
| `Assignment_12_Fashion_MNIST_ANN.ipynb` | Google Colab notebook with code, explanations and outputs |
| `Assignment_12_Report.pdf` | Two-page report |
| `README.md` | Project description and setup instructions |

---

## Setup Instructions

### Option 1 – Google Colab (recommended)
1. Open [Google Colab](https://colab.research.google.com/).
2. Go to **File → Upload notebook** and select `Assignment_12_Fashion_MNIST_ANN.ipynb` (or open it from this GitHub repository with **File → Open notebook → GitHub**).
3. Go to **Runtime → Run all**.
4. No files need to be uploaded: the dataset is downloaded automatically by TensorFlow.

*Optional:* to train faster, go to **Runtime → Change runtime type → T4 GPU**.

### Option 2 – Local Jupyter Notebook
1. Install Python 3.10 or newer.
2. Install the libraries:
   ```bash
   pip install numpy pandas tensorflow scikit-learn matplotlib seaborn jupyter
   ```
3. Run:
   ```bash
   jupyter notebook Assignment_12_Fashion_MNIST_ANN.ipynb
   ```
4. Run all the cells from top to bottom.

**Approximate running time:** 5–10 minutes on CPU (6 models in total).

---

## Libraries

| Library | Use |
|---|---|
| TensorFlow / Keras | Building and training the neural networks |
| NumPy / pandas | Data manipulation and results tables |
| scikit-learn | Evaluation metrics and Logistic Regression |
| Matplotlib / seaborn | Images, training graphs and confusion matrices |

---

## AI Use Disclosure

AI tools (Claude) were used to support code development, code review, visualizations and report writing.
