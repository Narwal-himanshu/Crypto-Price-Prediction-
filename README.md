🚀 Crypto Price Prediction System (LSTM)
📌 Overview

This project is about predicting cryptocurrency prices using deep learning. Instead of relying on basic models, we used an LSTM (Long Short-Term Memory) network, which is specially designed to handle time-based data like stock or crypto prices.

The idea is simple:
1. Learn from past price trends
2. Understand patterns over time
3. Predict future values

🎯 Objective
The main goal of this project is to build a system that can analyze historical cryptocurrency data and generate future price predictions with the help of an LSTM model.

🖌️ Why LSTM?
Cryptocurrency prices change continuously and depend heavily on past trends. LSTM is useful because it can “remember” previous data points and use that memory to make better predictions.
That’s why it performs better than traditional models for time-series data.

⚙️ How It Works
The overall flow of the project is:
Collect historical crypto data using yfinance
Clean and preprocess the dataset
Convert data into sequences (required for LSTM)
Train the LSTM model on past price data
Predict future prices
Compare predicted values with actual values using graphs

📊 Output
The system generates graphs that show:

Actual prices (real data)
Predicted prices (model output)

This helps in visually understanding how well the model is performing.
