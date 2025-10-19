# CoinDCX Futures Trading Library

Python library for automated cryptocurrency futures trading on CoinDCX Exchange with INR (Indian Rupees) as collateral.

[![Python](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## 📋 Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Documentation](#documentation)
- [Examples](#examples)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)

## ✨ Features

- **Complete REST API Coverage**: Access all CoinDCX Futures endpoints
- **WebSocket Support**: Real-time price updates, order updates, and position changes
- **Multiple Order Types**: Market, Limit, Stop-Loss, Take-Profit orders
- **INR Collateral**: Trade with Indian Rupees as margin
- **Position Management**: Open, close, modify positions with ease
- **Risk Management**: Built-in margin calculations and liquidation monitoring
- **Type Safety**: Full Python type hints for better IDE support
- **Error Handling**: Comprehensive error handling and retry logic

## 🚀 Installation

### 1. Clone Repository

```bash
git clone https://github.com/vivek10051/coindcx-futures.git
cd coindcx-futures
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure API Credentials

Create a `.env` file in the project root:

```bash
COINDCX_API_KEY=your_api_key_here
COINDCX_API_SECRET=your_secret_key_here
```

**Get API Keys:**
1. Login to [CoinDCX](https://coindcx.com)
2. Go to API Dashboard
3. Create new API key with **Trading** permissions
4. Copy API Key and Secret Key to `.env` file

## 🎯 Quick Start

### Basic Usage

```python
from coindcx_futures import CoinDCXFutures, OrderSide, OrderType

# Initialize client (loads credentials from .env)
client = CoinDCXFutures()

# Get current ETH price
trades = client.get_trades("B-ETH_USDT")
current_price = float(trades[0]['price'])
print(f"Current ETH: ₹{current_price:,.2f}")

# Place a buy order
order = client.place_order(
    pair="B-ETH_USDT",
    side=OrderSide.BUY,
    order_type=OrderType.LIMIT_ORDER,
    quantity=0.1,                    # 0.1 ETH
    price=3800,                      # Limit price
    leverage=3,                      # 3x leverage
    margin_currency="INR",           # INR collateral
    position_margin_type="isolated"  # Isolated margin
)

print(f"✓ Order placed: {order[0]['id']}")

# Get positions
positions = client.get_positions()
for pos in positions:
    if pos.active_pos != 0:
        print(f"{pos.pair}: {pos.active_pos} @ ₹{pos.avg_price}")
```

### Using Utility Functions

```python
from coindcx_futures import CoinDCXFutures
from utils import (
    get_current_price,
    calculate_margin_required,
    validate_order_params,
    find_position_leverage
)

client = CoinDCXFutures()

# Get current price
price = get_current_price(client, "B-ETH_USDT")

# Calculate margin
margin = calculate_margin_required(quantity=0.1, price=price, leverage=3)
print(f"Margin required: ₹{margin:,.2f}")

# Validate before placing order
validation = validate_order_params(client, "B-ETH_USDT", 0.1, price, 3)
if validation['valid']:
    print("✓ Parameters valid")
else:
    print("✗ Errors:", validation['errors'])
```

## 📚 Documentation

### For Users
- **[README.md](README.md)** - This file
- **[example_usage.py](example_usage.py)** - Working code examples
- **[test_limit_orders.py](test_limit_orders.py)** - Interactive CLI tool
- **[utils.py](utils.py)** - Utility functions

### For AI Assistants
- **[CLAUDE.md](CLAUDE.md)** - Comprehensive guide for AI assistants
  - Detailed API documentation
  - Common patterns and workflows
  - Error handling strategies
  - Best practices
  - Troubleshooting guide

### Official Resources
- **[CoinDCX-Futures-API.pdf](CoinDCX-Futures-API.pdf)** - Official API docs
- **[CoinDCX Support](https://support.coindcx.com)** - Help center

## 📝 Examples

### Example 1: Simple Market Buy

```python
from coindcx_futures import CoinDCXFutures, OrderSide, OrderType

client = CoinDCXFutures()

# Buy 0.1 ETH at market price with 2x leverage
order = client.place_order(
    pair="B-ETH_USDT",
    side=OrderSide.BUY,
    order_type=OrderType.MARKET_ORDER,
    quantity=0.1,
    leverage=2,
    margin_currency="INR",
    position_margin_type="isolated"
)

print(f"✓ Bought 0.1 ETH: {order[0]['id']}")
```

### Example 2: Limit Order with Stop Loss

```python
from coindcx_futures import CoinDCXFutures, OrderSide, OrderType
import time

client = CoinDCXFutures()

# Place limit buy order
order = client.place_order(
    pair="B-ETH_USDT",
    side=OrderSide.BUY,
    order_type=OrderType.LIMIT_ORDER,
    quantity=0.1,
    price=3800,
    leverage=3,
    margin_currency="INR",
    position_margin_type="isolated"
)

print(f"✓ Order placed: {order[0]['id']}")

# Wait for order to fill
time.sleep(5)

# Set stop loss on position
positions = client.get_positions()
for pos in positions:
    if pos.pair == "B-ETH_USDT" and pos.active_pos != 0:
        stop_loss = pos.avg_price * 0.95  # 5% below entry

        client.set_position_tpsl(
            position_id=pos.id,
            stop_loss_price=stop_loss
        )

        print(f"✓ Stop loss set at ₹{stop_loss:,.2f}")
```

### Example 3: Monitor Positions

```python
from coindcx_futures import CoinDCXFutures
from utils import get_position_pnl, check_liquidation_risk

client = CoinDCXFutures()

# Get PnL for ETH position
pnl = get_position_pnl(client, "B-ETH_USDT")
if pnl:
    print(f"Position: {pnl['size']} ETH")
    print(f"Entry: ₹{pnl['entry_price']:,.2f}")
    print(f"Current: ₹{pnl['current_price']:,.2f}")
    print(f"PnL: ₹{pnl['unrealized_pnl']:,.2f} ({pnl['pnl_percent']:.2f}%)")

# Check liquidation risk
at_risk = check_liquidation_risk(client)
for risk in at_risk:
    print(f"⚠️  {risk['pair']}: {risk['risk_percent']:.1f}% from liquidation")
```

### Example 4: WebSocket Real-time Updates

```python
import asyncio
from coindcx_futures import CoinDCXFutures

async def main():
    client = CoinDCXFutures()

    # Connect WebSocket
    await client.connect_websocket()

    # Define callback
    async def on_order_update(data):
        print(f"Order update: {data}")

    # Register callback
    client.on_order_update(on_order_update)

    # Subscribe to price updates
    await client.subscribe_prices("B-ETH_USDT")

    # Keep running
    while True:
        await asyncio.sleep(1)

# Run
asyncio.run(main())
```

## 📁 Project Structure

```
coindcx-futures/
├── coindcx_futures.py          # Main library
├── utils.py                    # Utility functions
├── example_usage.py            # Code examples
├── test_limit_orders.py        # Interactive CLI tool
├── requirements.txt            # Dependencies
├── .env                        # API credentials (create this)
├── .gitignore                  # Git ignore rules
├── README.md                   # User documentation (this file)
├── CLAUDE.md                   # AI assistant guide
└── CoinDCX-Futures-API.pdf     # Official API docs
```

## ⚠️ Important Notes

### Leverage Lock
Once you open a position with specific leverage, all future orders for that pair must use the **same leverage**. To change leverage, close all positions first.

**Solution:**
```python
from utils import find_position_leverage

# Find correct leverage for pair
leverage = find_position_leverage(client, "B-ETH_USDT")
print(f"Use leverage: {leverage}x")
```

### INR Futures Wallet
Ensure funds are in your **Futures Wallet** (not Spot Wallet). Transfer from Spot to Futures on CoinDCX web interface.

### Minimum Trade Sizes
Each instrument has minimum requirements:
```python
details = client.get_instrument_details("B-ETH_USDT")
min_size = details['instrument']['min_trade_size']  # e.g., 0.001 ETH
```

## 🛠️ Utility Functions

The `utils.py` file provides helpful functions:

| Function | Description |
|----------|-------------|
| `get_current_price()` | Get current market price |
| `find_position_leverage()` | Find required leverage for pair |
| `calculate_margin_required()` | Calculate margin needed |
| `validate_order_params()` | Validate order before placing |
| `place_order_with_retry()` | Place order with automatic retry |
| `get_position_pnl()` | Get current position PnL |
| `set_stop_loss_percent()` | Set stop loss by percentage |
| `check_liquidation_risk()` | Check positions near liquidation |
| `get_account_summary()` | Get account overview |

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

**IMPORTANT**: Cryptocurrency futures trading carries substantial risk of loss. This software is provided "as is" without warranty of any kind. Use at your own risk.

- **Not Financial Advice**: This tool is for educational purposes only
- **Test First**: Always test with minimum amounts first
- **Use Stop Losses**: Always implement risk management
- **Understand Leverage**: Higher leverage = higher risk
- **Monitor Positions**: Keep track of liquidation prices

The authors and contributors are not responsible for any financial losses incurred through use of this software.

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/vivek10051/coindcx-futures/issues)
- **CoinDCX Support**: https://support.coindcx.com
- **API Documentation**: CoinDCX-Futures-API.pdf

## 🌟 Acknowledgments

- Original repository: [vivek10051/coindcx-futures](https://github.com/vivek10051/coindcx-futures)
- CoinDCX Exchange for API access
- Python community for excellent libraries

---

**Happy Trading! 🚀**

*Remember: Only trade what you can afford to lose.*
