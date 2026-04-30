📈 Stock Price Prediction using LSTM

🚀 Project Overview

This project implements a deep learning model to predict stock prices using Long Short-Term Memory (LSTM) networks. Historical stock data is fetched, processed, and used to train a neural network capable of forecasting future trends.

---

🧠 AI Tools Used

«⚠️ This project was developed with assistance from Claude AI Tool by Anthropic.»

- Claude AI Tool – Used for code structuring, optimization, and model design guidance
- TensorFlow / Keras – Deep learning model
- yFinance – Data collection
- Scikit-learn – Data preprocessing

---

⚙️ Features

- Real-time stock data fetching
- Data preprocessing and normalization
- LSTM-based deep learning model
- Training and validation pipeline
- Visualization of predictions

---

🏗️ Model Architecture

- LSTM Layer (50 units)
- Dropout Layer
- LSTM Layer (50 units)
- Dropout Layer
- Dense Output Layer

---

📊 Workflow

1. Fetch stock data using yFinance
2. Normalize dataset using MinMaxScaler
3. Create time-series sequences
4. Train LSTM model
5. Predict and visualize results

---

📦 Installation

pip install yfinance pandas numpy matplotlib scikit-learn tensorflow

---

▶️ Usage

Option 1: Run in Google Colab (Recommended)

1. Upload the ".ipynb" notebook to Google Colab
2. Run all cells sequentially
3. The model will automatically:
   - Download stock data
   - Train the LSTM model
   - Display predictions

Option 2: Run Locally using Jupyter Notebook

jupyter notebook

- Open the ".ipynb" file
- Run all cells step-by-step

---

📌 Note

- Ensure stable internet for data fetching
- Model performance depends on historical data quality
- This is a research/demo project, not financial advice

---

👤 Author

Aswin Dhayal S

---

🧠 About Claude AI Tool

This project highlights the use of Claude AI Tool for:

- Structuring deep learning pipelines
- Debugging and improving model logic
- Enhancing overall code quality

---

⚡ Final Thought

This project demonstrates applied knowledge in:

- Deep Learning
- Time Series Forecasting
- AI-assisted development using Claude AI Tool

---
