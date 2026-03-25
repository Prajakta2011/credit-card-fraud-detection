# Credit Card Fraud Detection using Machine Learning

## 📝 Abstract
Credit card fraud is a significant problem, resulting in billions of dollars in losses annually. This project demonstrates how machine learning can be used to detect fraudulent transactions by identifying patterns in historical data. We compare several machine learning algorithms to determine the most effective model for this classification task.

## 📁 Project Structure
- `notebooks/`: Contains Jupyter Notebooks for each algorithm.
  - `Credit Card Fraud Detection - Decision Tree.ipynb`
  - `Credit Card Fraud Detection - K-Nearest Neighbor.ipynb`
  - `Credit Card Fraud Detection - Logistic Regression.ipynb`
  - `Credit Card Fraud Detection - Support Vector Machines.ipynb`
- `reports/`: Final project reports and presentations.
  - `Credit Card Fraud Detection Using Machine Learning.pdf`
  - `AI-Report-Presentation.pptx`
- `data/`: Placeholder for the dataset (instructions to download below).
- `requirements.txt`: Python dependencies.
- `.gitignore`: Files to be excluded from version control.

## 📊 Dataset Information
The dataset used in this project is the **Credit Card Fraud Detection** dataset from Kaggle.
- **Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- **Content:** The dataset contains transactions made by credit cards in September 2013 by European cardholders. It presents transactions that occurred in two days, where we have 492 frauds out of 284,807 transactions.
- **Attributes:** 31 attributes (V1-V28 are PCA-transformed, Time, Amount, and Class).
- **Target:** `Class` (1 for fraud, 0 otherwise).

## 🚀 Algorithms Used
1. **K-Nearest Neighbors (KNN)**
2. **Logistic Regression (LR)**
3. **Support Vector Machines (SVM)**
4. **Decision Trees (DT)**

## 🛠️ How to Run
1. **Clone the repository:**
   ```bash
   git clone https://github.com/Prajakta2011/credit-card-fraud-detection.git
   cd credit-card-fraud-detection
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Download the dataset:**
   Download `creditcard.csv` from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) and place it in the project root or the `data/` folder (ensure the path in notebooks matches).
4. **Run the notebooks:**
   Open any notebook in the `notebooks/` folder using Jupyter Lab or Jupyter Notebook.

## 📈 Results
The project compared four different models. The **K-Nearest Neighbors (KNN)** and **Decision Tree** models achieved the highest accuracy in detecting fraudulent transactions. Detailed results, including confusion matrices and classification reports, can be found within the respective notebooks and the final report in the `reports/` folder.

## 📜 Conclusion
The primary objective of this project was to identify the most suitable machine learning model for credit card fraud detection. By evaluating multiple techniques, we were able to demonstrate high accuracy in fraud detection, which is crucial for improving customer security and satisfaction in the financial sector.

---
*Created by Prajakta Pandurang Masal as part of a Machine Learning project portfolio.*
