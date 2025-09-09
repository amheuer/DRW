# Cryptocurrency Market Prediction

This project was created to predict cryptocurrency prices over time as part of the DRW - Crypto Market Prediction Kaggle Competition. The solution is designed to comply with competition rules, ensuring no time series leakage or use of validation set trends.

## Project Overview

1. **XGBoost Model**: Python was used to develop an XGBoost model for predicting cryptocurrency prices. XGBoost was chosen for its versatility and efficacy with datasets with many features.

2. **PyTorch Autoencoder**: A PyTorch-based autoencoder was implemented to account for signals that shift between the training and validation sets. This ensures the model remains robust and generalizes well to unseen data.

3. **Compliance with Rules**: The project strictly adheres to competition rules, avoiding time series leakage and ensuring that validation set trends are not used during training.

## How to Run

1. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Open the Jupyter Notebook:

   ```bash
   jupyter notebook DRW.ipynb
   ```

3. Follow the steps in the notebook to preprocess the data, train the model, and generate predictions.