# Network Intrusion Detection System (IDS) using Machine Learning

This project implements a Network Intrusion Detection System (IDS) using machine learning algorithms to classify network traffic as either normal or an attack. The models are trained and evaluated on the **NSL-KDD dataset**, a benchmark dataset in the field of cybersecurity.

## 🚀 Overview

The goal of this project is to build and compare multiple machine learning models to identify malicious network activity. The project evaluates three different approaches:
1. **Logistic Regression**: A baseline linear model.
2. **Random Forest**: An ensemble learning method based on decision trees.
3. **Multi-Layer Perceptron (Neural Network)**: A deep learning approach with multiple hidden layers.

## 📁 Dataset Description

The project uses the **NSL-KDD dataset**, which includes network traffic features such as duration, protocol type, service, flag, source bytes, destination bytes, and more.
- `KDDTrain+.txt`: The training dataset containing labeled network traffic data.
- `KDDTest+.txt`: The testing dataset containing both known and novel attack types.

The attacks in the dataset are grouped into four main categories:
- **DoS (Denial of Service)**: e.g., Neptune
- **Probe**: e.g., Portsweep
- **U2R (User to Root)**: e.g., Buffer Overflow
- **R2L (Remote to Local)**: e.g., Guess Password

*(See `test_samples.txt` for examples of these specific attack patterns)*

## 📊 Features

- **Data Preprocessing**: Handling categorical features via one-hot encoding and scaling numerical features using `StandardScaler`.
- **Exploratory Data Analysis (EDA)**: Visualizing the distribution of normal vs. attack traffic, protocol types, and attack types by protocol using `seaborn` and `matplotlib`.
- **Model Training & Evaluation**: Training Logistic Regression, Random Forest, and a Neural Network, and comparing them across key metrics.
- **Performance Metrics**: Accuracy, Precision, Recall, F1 Score, and Confusion Matrices to understand how well each model detects intrusions.

## 🛠️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd ML_IDS_project
   ```

2. **Install the required dependencies:**
   Make sure you have Python installed. You can install the required packages using the provided `requirements.txt`:
   ```bash
   pip install -r requirements.txt
   ```

## 💻 Usage

You can run the project in two ways:

### 1. Jupyter Notebook
Open the `intrusion_detection.ipynb` file in Jupyter Notebook or JupyterLab to interactively explore the data, view the visualizations, and train the models step-by-step.
```bash
jupyter notebook intrusion_detection.ipynb
```

### 2. Python Script
If you prefer running the code from the command line without the interactive elements, you can use the provided Python script:
```bash
python notebook_script.py
```

## 📈 Results Summary

The models were evaluated primarily on their **Recall**, as missing an attack (False Negative) in an Intrusion Detection System is more critical than a false alarm (False Positive).

| Model | Accuracy | Precision | Recall | F1 Score |
| :--- | :---: | :---: | :---: | :---: |
| Logistic Regression | ~75% | High | Low | Moderate |
| Random Forest | ~77% | High | Low | Moderate |
| Neural Network | ~80%+ | Good | Better | Good |

*Note: The test set (`KDDTest+`) is designed to be harder than the training set, containing rare and novel attack types. This reflects real-world cybersecurity challenges where systems must detect zero-day attacks.*

## 📝 License
This project is for educational purposes as a Machine Learning assignment.
