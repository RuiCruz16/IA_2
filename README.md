# Binary Classification of Software Defects

This project is part of the **Artificial Intelligence** course (**3rd Year, 2nd Semester**). It focuses on the binary classification of software defects using a real-world dataset of software commits. Each instance in the dataset is described by 21 code-related metrics, with the goal of predicting whether a commit contains a defect (1) or not (0).

## Project Overview

The assignment follows the supervised learning pipeline, including:
- **Exploratory Data Analysis (EDA):** Understanding the dataset’s characteristics, such as class distribution, data types, and missing values.
- **Data Preprocessing:** Handling missing data, encoding categorical variables, normalization, and feature selection.
- **Model Implementation:** Comparing the following supervised learning algorithms implemented in the notebook:
  - **k-Nearest Neighbors (k-NN)**
  - **Stacked Autoencoder with CNN and GRU**
  - **Support Vector Machines (SVM)**
  - **Decision Tree**
- **Evaluation Metrics:** Accuracy, Precision, Recall, F1-score, Confusion Matrices, and Training/Testing times.
- **Visualization:** Using Matplotlib and Seaborn for tables, plots, and confusion matrices.

## Execution Guide

This project is implemented in a Jupyter Notebook and can be executed by running the cells sequentially. For best compatibility and performance, we highly recommend using Google Colab.

### Running on Google Colab

To run this project smoothly on Google Colab, follow these steps:

1. Download the Jupyter Notebook `(.ipynb)` file from this repository.
2. Go to [Google Colab](https://colab.google/) and upload the notebook.
3. In Colab, open the file you just uploaded.
4. Create a new folder named `playground-series-s3e23` in the Colab environment.
5. Upload **all the contents** of the local `playground-series-s3e23` folder (from this repository) into the new folder you just created in Colab.
6. Once all files are in place, run all notebook cells from top to bottom.

## Dataset Information

The dataset used in this project is sourced from the Kaggle competition: [Playground Series - Season 3, Episode 23](https://www.kaggle.com/competitions/playground-series-s3e23/data). It contains labeled data for binary classification tasks, specifically focusing on software defect prediction.

## Libraries and Tools

The following Python libraries are used in this project:
- **Pandas:** For data manipulation and preprocessing.
- **NumPy:** For numerical computations.
- **Scikit-learn:** For implementing machine learning models and evaluation metrics.
- **Matplotlib/Seaborn:** For data visualization and presentation of results.
