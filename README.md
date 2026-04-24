# Flight Price Prediction (98.5% Accuracy)

This repository contains a high-performance machine learning project that predicts domestic flight prices in India. Using a **Random Forest Regressor**, the model achieves near-perfect accuracy by analyzing factors like airline brand, flight duration, class, and days remaining before departure.

## 📊 Project Overview
The goal of this project is to analyze how flight ticket prices fluctuate based on various features and to build a regression model that can accurately estimate fares.

* **Dataset Source:** [Kaggle - Flight Price Prediction](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction)
* **Total Records:** 300,153
* **Model Accuracy ($R^2$):** 0.9849
* **Average Error (MAE):** ₹1,077

## 🚀 Key Results
The model demonstrates excellent generalization between training and testing data:

| Metric | Score |
| :--- | :--- |
| **Training $R^2$** | **0.9975** |
| **Testing $R^2$** | **0.9849** |
| **Mean Absolute Error (MAE)** | **₹1,077.96** |



## 💡 Key Insights from EDA
* **Class:** The price gap between Economy and Business class is the single most significant factor in ticket pricing.
* **Booking Timing:** Prices remain relatively stable until approximately 20 days before departure, after which they increase exponentially.
* **Airlines:** Vistara and Air India represent the premium segment, while AirAsia and SpiceJet are the primary budget options.

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Libraries:** * `Pandas` & `NumPy` (Data Manipulation)
    * `Scikit-Learn` (Machine Learning & Preprocessing)
    * `Seaborn` & `Matplotlib` (Data Visualization)

## 📁 Repository Structure
```text
├── images/                   # Visualizations (EDA & Model Results)
├── flight-price-prediction.ipynb # Main Jupyter Notebook
├── requirements.txt          # Python dependencies
└── README.md                 # Project Documentation
```

## ⚙️ How to Run
1.  **Clone the repo:**
    ```bash
    git clone https://github.com/your-username/flight-price-prediction.git
    ```
2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Run the Notebook:**
    Open `flight-price-prediction.ipynb` in Jupyter Notebook or VS Code and run all cells.

## 📈 Feature Importance
The model relies heavily on the following features to determine price:
1. **Class** (Business vs. Economy)
2. **Duration** of the flight
3. **Days Left** before departure
4. **Airline** brand
