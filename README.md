# Binance Futures Testnet Trading Bot

A Python-based trading bot developed as part of the Python Developer Internship assignment. The application connects to the Binance Futures Testnet (USDT-M), allowing users to place Market and Limit orders through a Command Line Interface (CLI).

## Features

- Place **Market Orders**
- Place **Limit Orders**
- Supports **BUY** and **SELL**
- Command Line Interface (CLI)
- Input validation
- Logging of API requests, responses, and errors
- Exception handling for invalid input and network/API failures
- Modular and reusable code structure

---

## Project Structure

```
binance-testnet-trading-bot/
│
├── bot/
│   ├── __init__.py
│   ├── client.py
│   ├── orders.py
│   ├── validators.py
│   ├── logging_config.py
│   └── cli.py
│
├── logs/
│   ├── market_order.log
│   └── limit_order.log
│
├── .env
├── main.py
├── requirements.txt
└── README.md
```

---

## Requirements

- Python 3.10+
- Binance Futures Testnet Account
- Binance Testnet API Key
- Binance Testnet Secret Key

---

## Installation

Clone the repository

```bash
git clone https://github.com/<your-username>/binance-testnet-trading-bot.git
```

Move into the project folder

```bash
cd binance-testnet-trading-bot
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## Configure API Keys

Create a `.env` file in the project root.

```
API_KEY=YOUR_BINANCE_TESTNET_API_KEY
API_SECRET=YOUR_BINANCE_TESTNET_SECRET_KEY
BASE_URL=https://testnet.binancefuture.com
```

---

## Running the Application

### Market Order

```bash
python main.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001
```

### Limit Order

```bash
python main.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 65000
```

---

## Output

The application displays:

- Order Summary
- Order ID
- Order Status
- Executed Quantity
- Average Price (if available)
- Success/Failure Message

---

## Logging

All API requests, responses, and errors are stored inside the `logs` directory.

Example log files:

- market_order.log
- limit_order.log

---

## Error Handling

The application handles:

- Invalid symbol
- Invalid quantity
- Invalid order type
- Missing price for Limit Orders
- API errors
- Network failures
- Authentication errors

---

## Technologies Used

- Python
- python-binance
- argparse
- logging
- python-dotenv

---

## Assumptions

- Binance Futures Testnet account is active.
- API credentials are valid.
- Internet connection is available.
- The trading symbol exists on Binance Futures Testnet.

---

## Future Improvements

- Stop-Limit Orders
- OCO Orders
- Grid Trading
- TWAP Orders
- Interactive CLI
- Web Dashboard
- Docker Support

---

## Author

**R.B.D.S. Gangadhar Mangarathi**

Python Developer Internship Assignment
