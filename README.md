# Bead Geometry Prediction using Machine Learning

This repository contains a comprehensive machine learning pipeline for predicting the bead geometry in welding processes (specifically Bead Height, Bead Width, and Bead Depth) based on various process parameters.

## 🚀 Overview

The project utilizes a Taguchi L27 based experimental dataset, which is further enhanced through data augmentation to train robust predictive models. It compares multiple machine learning architectures to find the most accurate model for predicting weld bead characteristics.

## 📊 Dataset Specifications

The models are trained on the following parameters:

### Input Features (Process Parameters)
- **Weld Speed (mm/s)**: The velocity at which the welding torch moves.
- **TA (deg)**: Torch Angle relative to the workpiece.
- **Wire Feed (m/min)**: The speed at which the welding wire is fed.
- **Voltage (V)**: The electrical potential used in the welding process.

### Target Variables (Bead Geometry)
- **Bead Height (mm)**
- **Bead Width (mm)**
- **Bead Depth (mm)**

## 🛠️ Machine Learning Models

The project implements and evaluates the following models:

1.  **Artificial Neural Network (ANN)**: A multi-layer perceptron with L2 regularization.
2.  **Random Forest (RF)**: An ensemble method using 300 estimators with a maximum depth of 6.
3.  **Support Vector Regression (SVR)**: Utilizing RBF kernels for non-linear mapping.
4.  **K-Nearest Neighbors (KNN)**: Using Euclidean distance for similarity-based prediction.
5.  **Linear Regression (LR)**: Serving as a baseline for performance comparison.

## 🧪 Methodology

- **Data Augmentation**: Since the original dataset is small (L27), a custom augmentation technique is applied by adding controlled Gaussian noise to the input features while keeping targets constant, expanding the dataset to 567 samples.
- **Scaling**: Features and targets are scaled using `MinMaxScaler` to ensure uniform contribution and faster convergence.
- **Validation**: An 80/20 train-test split is used for evaluation.
- **Performance Metrics**: Models are evaluated using $R^2$ Score, Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and Mean Absolute Error (MAE).

## 📈 Performance Summary

| Model | $R^2$ Score (Typical) | Key Advantage |
| :--- | :--- | :--- |
| **Random Forest** | ~0.99 | High accuracy, robust to noise |
| **ANN** | ~0.93 | Captures complex non-linearities |
| **SVR** | ~0.95 | Effective in high-dimensional spaces |
| **KNN** | ~0.99 | Simple yet powerful for local patterns |

## 📦 Installation

To run the notebook, ensure you have the following dependencies installed:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow openpyxl
```

## 📂 Project Structure

- `Bead_Geometry_Prediction.ipynb`: The main professional pipeline (Recommended for review).
- `L27.ipynb`: The original experimental notebook.
- `L27.xlsx`: The experimental dataset.
- `model_comparison_results.csv`: Summary of performance metrics across all models.

## 📝 License

This project is for research and educational purposes.
