# Binance Futures Testnet Trading Bot

## Setup

pip install -r requirements.txt

Create a .env file:
API_KEY=your_key
API_SECRET=your_secret

## Run

Market Order:
python cli.py --symbol BTCUSDT --side BUY --order_type MARKET --quantity 0.001

Limit Order:
python cli.py --symbol BTCUSDT --side BUY --order_type LIMIT --quantity 0.001 --price 70000

## Features

- Market & Limit Orders
- BUY & SELL support
- CLI interface
- Logging (requests, responses, errors)
- Error handling

## Logs

Logs are stored in logs/bot.log