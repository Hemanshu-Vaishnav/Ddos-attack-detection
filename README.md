# DDoS Attack Detection using Machine Learning

## Project Overview
This project focuses on the detection of Distributed Denial of Service (DDoS) attacks in Software Defined Networking (SDN) environments using various Machine Learning (ML) algorithms. By analyzing network traffic features, the project aims to classify traffic as either benign or malignant (DDoS attack) with high accuracy.

The project implements and compares multiple classifiers, including Deep Neural Networks (DNN), XGBoost, and traditional ML models, to identify the most effective approach for real-time DDoS detection.

## Problem Statement
DDoS attacks pose a significant threat to network availability and reliability, particularly in modern SDN architectures. Traditional detection methods often struggle with the dynamic nature of these attacks. This project addresses the need for an intelligent, automated detection system capable of distinguishing between normal traffic and attack patterns with high precision and low latency.

## Dataset
The project utilizes the `dataset_sdn.csv` dataset, which contains traffic features extracted from an SDN environment.

*   **Target Variable:** `label` (0 for Benign, 1 for Malign/DDoS)
*   **Class Distribution:** Approximately 39% Attack traffic and 61% Benign traffic.
*   **Key Features:** `rx_kbps`, `tot_kbps`, `pktcount`, `bytecount`, `dur`, `flows`, `packetins`, `Protocol` (TCP/UDP/ICMP), etc.

## Methodology

### 1. Data Preprocessing
*   **Data Cleaning:** Rows with null values in critical columns like `rx_kbps` and `tot_kbps` were removed to ensure data integrity.
*   **Feature Engineering:** The categorical feature `Protocol` was one-hot encoded to create numerical representations (`Protocol_TCP`, `Protocol_UDP`, etc.).
*   **Normalization:** Numerical features were scaled using `MinMaxScaler` to normalize the data range, improving model convergence.
*   **Data Splitting:** The dataset was split into training (70%) and testing (30%) sets to evaluate model generalization.

### 2. Machine Learning Models
The following machine learning models were implemented and evaluated:
*   **Deep Neural Network (DNN):** A multi-layer perceptron with ReLU activation and Sigmoid output.
*   **XGBoost (Extreme Gradient Boosting):** An optimized gradient boosting library known for high performance.
*   **K-Nearest Neighbors (KNN):** A distance-based classifier.
*   **Support Vector Machine (SVM):** Using RBF kernel for non-linear classification.
*   **Decision Tree:** A tree-based model for interpretable decision rules.
*   **Logistic Regression:** A linear model for baseline comparison.
*   **Stochastic Gradient Descent (SGD):** An iterative optimization algorithm for linear classifiers.

## Model Performance
The models were evaluated based on their accuracy on the test set. **XGBoost** emerged as the top-performing model.

| Model | Accuracy |
| :--- | :--- |
| **XGBoost** | **99.99%** |
| Deep Neural Network (DNN) | 98.30% |
| Decision Tree | 96.50% |
| K-Nearest Neighbors (KNN) | 96.24% |
| SVM (RBF Kernel) | 95.23% |
| SGD Classifier | 76.40% |
| Logistic Regression | 75.37% |

## Installation and Usage

### Prerequisites
*   Python 3.x
*   Jupyter Notebook

### Dependencies
Install the required Python packages using `pip`:

```bash
pip install -r requirements.txt
```

### Running the Project
1.  Clone the repository.
2.  Navigate to the project directory.
3.  Launch Jupyter Notebook:
    ```bash
    jupyter notebook
    ```
4.  Open `notebook/Machine_Learning_Based_DDOS_Detection.ipynb`.
5.  Run the cells sequentially to reproduce the analysis and model training.

## Project Structure
```
.
├── data/
│   └── dataset_sdn.csv          # Dataset file (not tracked by git)
├── notebook/
│   └── Machine_Learning_Based_DDOS_Detection.ipynb  # Main analysis notebook
├── .gitignore                   # Git ignore file
├── README.md                    # Project documentation
└── requirements.txt             # Python dependencies
```

## Future Work
*   Implement real-time traffic monitoring and detection.
*   Explore feature selection techniques to reduce model complexity.
*   Test the models on different SDN datasets to verify robustness.
