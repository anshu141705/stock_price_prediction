Stock Closing Price Prediction for Reliance

📈 Project Overview

This project predicts the closing price of Reliance Industries Limited (RIL) stock using a combination of historical stock data and news sentiment analysis. The model leverages a Neural Network to capture patterns from both structured numerical data and unstructured textual news data.

By incorporating news sentiment, the model aims to improve accuracy by considering the impact of market-moving news alongside traditional stock indicators.

🧠 Key Features

Historical Stock Data Analysis: Uses opening prices, volume,MA5(last 1 week average closing price) & MA10(last 2 week average closing price),.

News Sentiment Analysis: Scrapes or ingests financial news, computes sentiment scores (positive/negative/neutral).

Neural Network Model: Combines numeric features and sentiment scores to predict closing prices.

Predictive Insights: Helps in understanding how news affects stock prices.

🛠️ Technologies & Tools

Python – Core programming language

TensorFlow / Keras – Neural Network modeling

Pandas & NumPy – Data processing

Vader – Sentiment analysis

Matplotlib / Seaborn – Data visualization

⚙️ How It Works

Data Collection:

Historical stock data for Reliance (OHLC – Open, High, Low, Close) from yfinance.

Financial news articles relevant to RIL

Preprocessing:

Normalize stock data

Compute sentiment scores for each news article

Feature Engineering:

Merge stock features with sentiment scores

Create time-series input sequences for the neural network

Model Training:

Neural Network (Dense layers) trained on combined features

Mean Squared Error(MSE), Mmean Absolute Error(MAE), r2 score

Prediction & Evaluation:

Predict future closing prices

Evaluate using metrics like MSE, MAE, and R²

📊 Results

Incorporating news sentiment improved prediction accuracy compared to using stock data alone.

Visualizations show predicted vs actual closing prices over time.

