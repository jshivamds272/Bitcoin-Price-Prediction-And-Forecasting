# Bitcoin Price Prediction and Forecasting

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/) [![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-orange?logo=jupyter&logoColor=white)](https://jupyter.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A notebook-based study of Bitcoin market data and time-series forecasting. The project includes exploratory analysis and workflows using ARIMA and LSTM models.

## Project contents

<details open>
<summary>Explore notebooks and data</summary>

| File | Description |
| --- | --- |
| [`Data_Analysis.ipynb`](Data_Analysis.ipynb) | Exploratory analysis of the Bitcoin data. |
| [`Data_Set_prepration.ipynb`](Data_Set_prepration.ipynb) | Dataset preparation workflow. |
| [`ARIMA_model.ipynb`](ARIMA_model.ipynb) | ARIMA forecasting workflow. |
| [`LSTM.ipynb`](LSTM.ipynb) | LSTM-based forecasting workflow. |
| [`DataSets/bicoin_data.csv`](DataSets/bicoin_data.csv) | Historical data file included with the project. |
| [`DataSets/bitcoin_test_data.csv`](DataSets/bitcoin_test_data.csv) | Test data file included with the project. |

</details>

## Data source

The original project README documents BTC/USD data obtained from the Twelve Data API at five-minute intervals for **1 October 2021 to 20 October 2021**. The project includes CSV files, so an API key is not needed to run analyses against those files. If retrieving new data, consult Twelve Data’s current API and data-use terms; keep API keys in local environment variables and never commit credentials.

## Getting started

1. Clone the repository and open it in JupyterLab or Jupyter Notebook.
2. Run the data analysis and preparation notebooks before the forecasting notebooks where needed.
3. Install the Python packages imported by each notebook in your environment.

```bash
python -m venv .venv
# Activate the environment, then install Jupyter and notebook-specific packages.
python -m pip install jupyter
jupyter lab
```

Forecasts are sensitive to market volatility, data selection, and modelling assumptions. This project is for educational purposes only and is not financial or investment advice.

## License

Project code is available under the [MIT License](LICENSE). Market data and third-party services may be subject to separate terms.
