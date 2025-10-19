# CoinDCX Futures Trading - Complete Guide for AI Assistants

## Project Overview

This is a Python library for automated cryptocurrency futures trading on **CoinDCX Exchange** (India's leading crypto exchange). The library supports trading with **INR (Indian Rupees)** as collateral.

**Repository**: https://github.com/vivek10051/coindcx-futures.git

---

## Table of Contents

1. [Project Structure](#project-structure)
2. [Setup & Installation](#setup--installation)
3. [Core Concepts](#core-concepts)
4. [API Authentication](#api-authentication)
5. [Common Operations](#common-operations)
6. [Important Constraints](#important-constraints)
7. [Error Handling](#error-handling)
8. [Best Practices](#best-practices)
9. [Example Workflows](#example-workflows)
10. [Troubleshooting](#troubleshooting)

---

## Project Structure

```
coindcx-futures/
├── coindcx_futures.py          # Main library (DO NOT MODIFY)
├── example_usage.py            # Working examples (REFERENCE ONLY)
├── test_limit_orders.py        # Interactive CLI tool
├── requirements.txt            # Dependencies
├── .env                        # API credentials (PRIVATE)
├── .gitignore                  # Git ignore rules
├── CoinDCX-Futures-API.pdf     # Official API documentation
├── CLAUDE.md                   # This file - AI assistant guide
└── README.md                   # User documentation
```

**Key Files:**
- **coindcx_futures.py**: Core library - never modify this file
- **.env**: Contains API credentials - must be kept secure
- **example_usage.py**: Reference implementation - use as template

---

## Setup & Installation

### 1. Prerequisites

```bash
# Python 3.8+ required
python --version

# Install dependencies
pip install -r requirements.txt
```

**Dependencies:**
- `requests>=2.28.0` - HTTP API calls
- `python-socketio[asyncio]>=5.7.0` - WebSocket support
- `python-dotenv>=0.19.0` - Environment variables
- `websocket-client>=1.3.0` - WebSocket client
- `aiohttp>=3.8.0` - Async HTTP support

### 2. API Credentials Setup

**Step 1: Obtain API Keys**
1. Login to https://coindcx.com
2. Navigate to API Dashboard
3. Create new API key with **Trading Permissions**
4. Copy API Key and Secret Key

**Step 2: Configure .env File**

Create/edit `.env` file:
```bash
# CoinDCX Futures API Credentials
COINDCX_API_KEY=your_api_key_here
COINDCX_API_SECRET=your_secret_key_here

# Optional: API endpoints (defaults shown)
# API_BASE_URL=https://api.coindcx.com
# WEBSOCKET_URL=wss://stream.coindcx.com
```

⚠️ **SECURITY**: Never commit `.env` to git (already in `.gitignore`)

### 3. Verify Setup

```python
from coindcx_futures import CoinDCXFutures

# Initialize client
client = CoinDCXFutures()

# Test connection
instruments = client.get_active_instruments()
print(f"✓ Connected! Found {len(instruments)} instruments")
```

---

## Core Concepts

### 1. Futures Trading Basics

**What are Futures?**
- Derivative contracts to buy/sell crypto at future date
- Use **leverage** (borrow money) to amplify returns
- Profits/losses are magnified by leverage multiplier

**Key Terms:**
- **Pair**: Trading instrument (e.g., `B-ETH_USDT` = Ethereum futures)
- **Leverage**: Multiplier for position size (1x-20x)
- **Margin**: Collateral required (Position Value / Leverage)
- **Long/Buy**: Betting price will go up
- **Short/Sell**: Betting price will go down
- **Liquidation**: Forced closure when losses exceed margin

### 2. Order Types

| Order Type | Description | Use Case |
|------------|-------------|----------|
| **Market Order** | Execute immediately at current price | Urgent entry/exit |
| **Limit Order** | Execute when price reaches target | Better price, patient |
| **Stop Loss** | Sell when price drops to limit losses | Risk management |
| **Take Profit** | Sell when price rises to lock gains | Profit booking |

### 3. Margin Types

**Isolated Margin** (Recommended):
- Each position has separate margin
- Loss limited to position margin
- Safer for beginners

**Cross Margin**:
- All positions share account balance
- Higher risk, more flexibility

### 4. Trading Pairs

Common CoinDCX pairs:
```
B-BTC_USDT   # Bitcoin Futures
B-ETH_USDT   # Ethereum Futures
B-SOL_USDT   # Solana Futures
B-MATIC_USDT # Polygon Futures
B-DOGE_USDT  # Dogecoin Futures
```

**Format**: `B-{COIN}_USDT` (B = Binance-style futures)

---

## API Authentication

### Signature Generation

CoinDCX uses **HMAC SHA256** authentication:

```python
import hmac
import hashlib
import json
import time

# Build request body
body = {
    "order": {...},
    "timestamp": int(round(time.time() * 1000))
}

# Generate signature
secret_bytes = bytes(secret_key, encoding='utf-8')
json_body = json.dumps(body, separators=(',', ':'))
signature = hmac.new(secret_bytes, json_body.encode(), hashlib.sha256).hexdigest()

# Headers
headers = {
    'Content-Type': 'application/json',
    'X-AUTH-APIKEY': api_key,
    'X-AUTH-SIGNATURE': signature
}
```

**The library handles this automatically** - you don't need to implement it.

---

## Common Operations

### 1. Initialize Client

```python
from coindcx_futures import CoinDCXFutures

# Credentials loaded from .env automatically
client = CoinDCXFutures()

# Or pass credentials explicitly (not recommended)
client = CoinDCXFutures(api_key="...", secret_key="...")
```

### 2. Get Market Data (Public - No Auth)

```python
# Get active instruments
instruments = client.get_active_instruments()
print(f"Total instruments: {len(instruments)}")

# Get instrument details
details = client.get_instrument_details("B-ETH_USDT")
print(f"Min trade size: {details['instrument']['min_trade_size']}")
print(f"Max leverage: {details['instrument']['max_leverage_long']}")

# Get orderbook
orderbook = client.get_orderbook("B-ETH_USDT", depth=10)

# Get recent trades (for current price)
trades = client.get_trades("B-ETH_USDT")
current_price = float(trades[0]['price'])
print(f"Current ETH price: ₹{current_price:,.2f}")

# Get candlestick data
import time
to_time = int(time.time())
from_time = to_time - 86400  # Last 24 hours
candles = client.get_candlesticks(
    pair="B-ETH_USDT",
    resolution="60",  # 1 hour candles
    from_time=from_time,
    to_time=to_time
)
```

### 3. Place Orders (Requires Auth)

```python
from coindcx_futures import OrderSide, OrderType, TimeInForce

# LIMIT BUY ORDER
order = client.place_order(
    pair="B-ETH_USDT",
    side=OrderSide.BUY,
    order_type=OrderType.LIMIT_ORDER,
    quantity=0.1,                    # 0.1 ETH
    price=3800,                      # Buy at ₹3800
    leverage=3,                      # 3x leverage
    time_in_force=TimeInForce.GOOD_TILL_CANCEL,
    margin_currency="INR",           # Use INR as collateral
    position_margin_type="isolated"  # Isolated margin
)

order_id = order[0]['id']
print(f"Order placed: {order_id}")

# MARKET BUY ORDER (No price needed)
order = client.place_order(
    pair="B-ETH_USDT",
    side=OrderSide.BUY,
    order_type=OrderType.MARKET_ORDER,
    quantity=0.1,
    leverage=3,
    margin_currency="INR",
    position_margin_type="isolated"
)

# LIMIT SELL ORDER
order = client.place_order(
    pair="B-ETH_USDT",
    side=OrderSide.SELL,
    order_type=OrderType.LIMIT_ORDER,
    quantity=0.1,
    price=4200,  # Sell at ₹4200
    leverage=3,
    margin_currency="INR",
    position_margin_type="isolated"
)
```

### 4. Manage Orders

```python
# Get open orders
open_orders = client.get_orders(status="open", page=1, size=20)
for order in open_orders:
    print(f"{order['pair']}: {order['side']} {order['total_quantity']} @ ₹{order['price']}")

# Get filled orders
filled_orders = client.get_orders(status="filled", page=1, size=20)

# Cancel specific order
client.cancel_order(order_id="order-id-here")

# Cancel all orders
client.cancel_all_orders()

# Cancel orders for specific position
client.cancel_all_orders_for_position(position_id="position-id")
```

### 5. Manage Positions

```python
# Get all positions
positions = client.get_positions(page=1, size=20)

for pos in positions:
    if pos.active_pos != 0:  # Active position
        print(f"Pair: {pos.pair}")
        print(f"Size: {pos.active_pos}")
        print(f"Avg Price: ₹{pos.avg_price}")
        print(f"Liquidation: ₹{pos.liquidation_price}")
        print(f"Margin: ₹{pos.locked_margin}")

# Close a position
client.exit_position(position_id="position-id")

# Add margin to position (prevent liquidation)
client.add_margin(position_id="position-id", amount=500)

# Remove margin from position
client.remove_margin(position_id="position-id", amount=200)

# Set Take Profit & Stop Loss
client.set_position_tpsl(
    position_id="position-id",
    take_profit_price=4500,  # Close at profit
    stop_loss_price=3500     # Close at loss
)
```

### 6. Get Account Information

```python
# Get trade history
trades = client.get_trade_history(
    pair="B-ETH_USDT",
    from_date="2024-01-01",
    to_date="2024-12-31",
    page=1,
    size=50
)

# Get transactions
transactions = client.get_transactions(
    stage="all",  # "all", "default", or "funding"
    page=1,
    size=50
)
```

### 7. WebSocket (Real-time Updates)

```python
import asyncio

async def main():
    client = CoinDCXFutures()

    # Connect WebSocket
    await client.connect_websocket()

    # Define callback for order updates
    async def on_order_update(data):
        print(f"Order update: {data}")

    # Register callbacks
    client.on_order_update(on_order_update)
    client.on_position_update(lambda data: print(f"Position: {data}"))
    client.on_balance_update(lambda data: print(f"Balance: {data}"))

    # Subscribe to price updates
    await client.subscribe_prices("B-ETH_USDT")
    await client.subscribe_trades("B-ETH_USDT")

    # Keep running
    while True:
        await asyncio.sleep(1)

# Run
asyncio.run(main())
```

---

## Important Constraints

### 1. ⚠️ CRITICAL: Leverage Lock

**Problem**: "Order leverage must be equal to position leverage"

**Cause**: When you have/had a position for a pair, the leverage is LOCKED.

**Solution**:
```python
# Method 1: Find correct leverage by testing
leverage_values = [1, 2, 3, 5, 10, 20]
for lev in leverage_values:
    try:
        order = client.place_order(
            pair="B-ETH_USDT",
            side=OrderSide.BUY,
            order_type=OrderType.LIMIT_ORDER,
            quantity=0.001,  # Minimum
            price=1000,      # Won't fill
            leverage=lev,
            margin_currency="INR",
            position_margin_type="isolated"
        )
        print(f"✓ Correct leverage: {lev}x")
        client.cancel_order(order[0]['id'])
        break
    except Exception as e:
        if "leverage" in str(e).lower():
            continue

# Method 2: Close all positions to reset leverage
positions = client.get_positions()
for pos in positions:
    if pos.pair == "B-ETH_USDT" and pos.active_pos != 0:
        client.exit_position(pos.id)
```

### 2. Empty Orderbooks

**Problem**: Orderbook returns empty `bids` and `asks`

**Solution**: Use recent trades for price data
```python
def get_current_price(client, pair):
    # Try orderbook first
    orderbook = client.get_orderbook(pair, depth=5)
    if orderbook and orderbook.get('bids') and orderbook.get('asks'):
        best_bid = float(list(orderbook['bids'].keys())[0])
        best_ask = float(list(orderbook['asks'].keys())[0])
        return (best_bid + best_ask) / 2

    # Fallback to recent trades
    trades = client.get_trades(pair)
    if trades and len(trades) > 0:
        return float(trades[0]['price'])

    raise ValueError("Cannot fetch price")
```

### 3. Minimum Trade Sizes

Each instrument has minimum requirements:

```python
details = client.get_instrument_details("B-ETH_USDT")
inst = details['instrument']

min_trade_size = inst['min_trade_size']     # e.g., 0.001 ETH
min_notional = inst['min_notional']         # e.g., ₹6
max_leverage = inst['max_leverage_long']    # e.g., 20x
```

### 4. INR Balance Requirements

**Important**: Funds must be in **Futures Wallet**, not Spot Wallet

```
Total Position Value = Quantity × Price
Required Margin = Total Position Value / Leverage

Example:
- Buy 1 ETH at ₹4000
- With 3x leverage
- Margin needed = ₹4000 / 3 = ₹1,333
```

---

## Error Handling

### Common Errors

| Error Code | Message | Solution |
|------------|---------|----------|
| **422** | "Order leverage must be equal to position leverage" | Use correct leverage (see Constraints) |
| **422** | "Insufficient balance" | Add funds to Futures wallet |
| **401** | "Unauthorized" | Check API credentials in .env |
| **403** | "Forbidden" | Enable Trading permission on API key |
| **429** | "Rate limit exceeded" | Slow down requests, add delays |
| **500** | "Internal server error" | Retry after delay, exchange issue |

### Error Handling Pattern

```python
import time

def place_order_with_retry(client, max_retries=3, **order_params):
    """Place order with automatic retry"""
    for attempt in range(max_retries):
        try:
            order = client.place_order(**order_params)
            return order

        except Exception as e:
            error_msg = str(e)

            # Handle specific errors
            if "leverage" in error_msg.lower():
                print("Error: Wrong leverage. Find correct leverage first.")
                raise

            elif "422" in error_msg:
                print("Error: Check balance or parameters")
                raise

            elif "429" in error_msg:
                wait_time = 2 ** attempt  # Exponential backoff
                print(f"Rate limited. Waiting {wait_time}s...")
                time.sleep(wait_time)
                continue

            elif "500" in error_msg:
                print(f"Server error. Retry {attempt+1}/{max_retries}")
                time.sleep(5)
                continue

            else:
                raise

    raise Exception("Max retries exceeded")
```

---

## Best Practices

### 1. Always Validate Before Trading

```python
def validate_order(client, pair, quantity, price, leverage):
    """Validate order parameters before placing"""

    # Check instrument details
    details = client.get_instrument_details(pair)
    inst = details['instrument']

    # Validate quantity
    if quantity < inst['min_trade_size']:
        raise ValueError(f"Quantity below minimum: {inst['min_trade_size']}")

    if quantity > inst['max_quantity']:
        raise ValueError(f"Quantity above maximum: {inst['max_quantity']}")

    # Validate leverage
    if leverage > inst['max_leverage_long']:
        raise ValueError(f"Leverage above maximum: {inst['max_leverage_long']}")

    # Validate price range (for limit orders)
    if price and price < inst['min_price']:
        raise ValueError(f"Price below minimum: {inst['min_price']}")

    if price and price > inst['max_price']:
        raise ValueError(f"Price above maximum: {inst['max_price']}")

    # Calculate margin required
    position_value = quantity * (price or get_current_price(client, pair))
    margin_required = position_value / leverage

    return {
        'valid': True,
        'margin_required': margin_required,
        'position_value': position_value
    }
```

### 2. Use Test Orders First

```python
# Place test order with:
# - Very low price (won't fill)
# - Minimum quantity
# - Cancel immediately after success

test_order = client.place_order(
    pair="B-ETH_USDT",
    side=OrderSide.BUY,
    order_type=OrderType.LIMIT_ORDER,
    quantity=0.001,  # Minimum
    price=1000,      # Far below market
    leverage=3,
    margin_currency="INR",
    position_margin_type="isolated"
)

# Verify it worked
order_id = test_order[0]['id']
print(f"✓ Test order placed: {order_id}")

# Cancel immediately
client.cancel_order(order_id)
print(f"✓ Test order cancelled")
```

### 3. Always Set Stop Loss

```python
# After opening position, immediately set stop loss
positions = client.get_positions()
for pos in positions:
    if pos.pair == "B-ETH_USDT" and pos.active_pos != 0:
        # Set stop loss 5% below entry
        stop_loss_price = pos.avg_price * 0.95

        client.set_position_tpsl(
            position_id=pos.id,
            stop_loss_price=stop_loss_price
        )
        print(f"✓ Stop loss set at ₹{stop_loss_price}")
```

### 4. Monitor Positions Regularly

```python
def check_liquidation_risk(client):
    """Check if any position is near liquidation"""
    positions = client.get_positions()

    for pos in positions:
        if pos.active_pos != 0:
            # Get current price
            trades = client.get_trades(pos.pair)
            current_price = float(trades[0]['price'])

            # Calculate distance to liquidation
            if pos.active_pos > 0:  # Long position
                distance = (current_price - pos.liquidation_price) / current_price
            else:  # Short position
                distance = (pos.liquidation_price - current_price) / current_price

            risk_pct = distance * 100

            if risk_pct < 10:  # Less than 10% away
                print(f"⚠️  HIGH RISK: {pos.pair}")
                print(f"   Current: ₹{current_price}")
                print(f"   Liquidation: ₹{pos.liquidation_price}")
                print(f"   Distance: {risk_pct:.2f}%")

                # Consider adding margin or closing position
```

### 5. Use Logging

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('trading.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger(__name__)

# Log all trades
def place_order_with_logging(client, **params):
    logger.info(f"Placing order: {params}")
    try:
        order = client.place_order(**params)
        logger.info(f"Order placed: {order[0]['id']}")
        return order
    except Exception as e:
        logger.error(f"Order failed: {e}")
        raise
```

---

## Example Workflows

### Workflow 1: Simple Buy and Hold

```python
from coindcx_futures import CoinDCXFutures, OrderSide, OrderType

def buy_eth_simple(quantity=0.1, leverage=3):
    """Buy ETH with market order"""
    client = CoinDCXFutures()

    # Get current price
    trades = client.get_trades("B-ETH_USDT")
    current_price = float(trades[0]['price'])

    print(f"Current ETH: ₹{current_price:,.2f}")
    print(f"Buying {quantity} ETH with {leverage}x leverage")

    # Calculate costs
    position_value = quantity * current_price
    margin_required = position_value / leverage

    print(f"Position value: ₹{position_value:,.2f}")
    print(f"Margin required: ₹{margin_required:,.2f}")

    confirm = input("Proceed? (yes/no): ")
    if confirm.lower() != 'yes':
        return

    # Place market order
    order = client.place_order(
        pair="B-ETH_USDT",
        side=OrderSide.BUY,
        order_type=OrderType.MARKET_ORDER,
        quantity=quantity,
        leverage=leverage,
        margin_currency="INR",
        position_margin_type="isolated"
    )

    order_id = order[0]['id']
    print(f"✓ Order placed: {order_id}")

    # Set stop loss (5% below entry)
    import time
    time.sleep(2)  # Wait for position to open

    positions = client.get_positions()
    for pos in positions:
        if pos.pair == "B-ETH_USDT" and pos.active_pos != 0:
            stop_loss = pos.avg_price * 0.95
            client.set_position_tpsl(
                position_id=pos.id,
                stop_loss_price=stop_loss
            )
            print(f"✓ Stop loss set at ₹{stop_loss:,.2f}")
            break

# Run
buy_eth_simple(quantity=0.1, leverage=3)
```

### Workflow 2: Limit Order with Price Alert

```python
def place_limit_order_with_alert(pair, quantity, target_price, leverage=3):
    """Place limit order and monitor until filled"""
    client = CoinDCXFutures()

    # Get current price
    trades = client.get_trades(pair)
    current_price = float(trades[0]['price'])

    print(f"Current {pair}: ₹{current_price:,.2f}")
    print(f"Target price: ₹{target_price:,.2f}")

    # Place limit order
    order = client.place_order(
        pair=pair,
        side=OrderSide.BUY,
        order_type=OrderType.LIMIT_ORDER,
        quantity=quantity,
        price=target_price,
        leverage=leverage,
        margin_currency="INR",
        position_margin_type="isolated"
    )

    order_id = order[0]['id']
    print(f"✓ Limit order placed: {order_id}")

    # Monitor order status
    import time
    while True:
        orders = client.get_orders(status="open")
        is_open = any(o.get('id') == order_id for o in orders)

        if not is_open:
            print(f"✅ Order filled!")
            break

        # Check current price
        trades = client.get_trades(pair)
        current_price = float(trades[0]['price'])
        distance = ((target_price - current_price) / current_price) * 100

        print(f"Waiting... Current: ₹{current_price:,.2f} (Target {distance:+.2f}% away)")
        time.sleep(10)

# Run
place_limit_order_with_alert("B-ETH_USDT", 0.1, 3800, leverage=3)
```

### Workflow 3: DCA (Dollar Cost Averaging)

```python
def dca_strategy(pair, total_inr, num_orders, leverage=1):
    """Split investment into multiple limit orders"""
    client = CoinDCXFutures()

    # Get current price
    trades = client.get_trades(pair)
    current_price = float(trades[0]['price'])

    # Calculate order sizes
    inr_per_order = total_inr / num_orders

    print(f"DCA Strategy for {pair}")
    print(f"Total: ₹{total_inr:,.2f}")
    print(f"Orders: {num_orders}")
    print(f"Per order: ₹{inr_per_order:,.2f}")
    print(f"Current price: ₹{current_price:,.2f}")

    # Place orders at different price levels
    price_levels = [0.98, 0.96, 0.94, 0.92, 0.90]  # 2%, 4%, 6%, 8%, 10% below

    orders_placed = []

    for i, level in enumerate(price_levels[:num_orders]):
        target_price = current_price * level
        quantity = inr_per_order / target_price

        print(f"\nOrder {i+1}:")
        print(f"  Price: ₹{target_price:,.2f} ({(1-level)*100:.0f}% below)")
        print(f"  Quantity: {quantity:.4f}")

        try:
            order = client.place_order(
                pair=pair,
                side=OrderSide.BUY,
                order_type=OrderType.LIMIT_ORDER,
                quantity=quantity,
                price=target_price,
                leverage=leverage,
                margin_currency="INR",
                position_margin_type="isolated"
            )

            order_id = order[0]['id']
            orders_placed.append(order_id)
            print(f"  ✓ Placed: {order_id}")

        except Exception as e:
            print(f"  ✗ Failed: {e}")

    return orders_placed

# Run
orders = dca_strategy("B-ETH_USDT", total_inr=5000, num_orders=5, leverage=2)
```

---

## Troubleshooting

### Issue 1: "API credentials not provided"

**Symptoms**: Error on client initialization

**Solutions**:
1. Check `.env` file exists in project root
2. Verify variable names: `COINDCX_API_KEY` and `COINDCX_API_SECRET` (not `COINDCX_SECRET`)
3. No spaces around `=` in .env file
4. Restart Python session to reload environment

### Issue 2: "Order leverage must be equal to position leverage"

**Symptoms**: 422 error when placing orders

**Solutions**:
```python
# Find correct leverage
for lev in [1, 2, 3, 5, 10, 20]:
    try:
        order = client.place_order(
            pair="B-ETH_USDT",
            side=OrderSide.BUY,
            order_type=OrderType.LIMIT_ORDER,
            quantity=0.001,
            price=1000,
            leverage=lev,
            margin_currency="INR",
            position_margin_type="isolated"
        )
        print(f"✓ Use leverage: {lev}x")
        client.cancel_order(order[0]['id'])
        break
    except Exception as e:
        if "leverage" in str(e).lower():
            continue
        else:
            raise
```

### Issue 3: Empty orderbook

**Symptoms**: Orderbook returns `{"bids": {}, "asks": {}}`

**Solutions**:
```python
# Use recent trades instead
trades = client.get_trades("B-ETH_USDT")
current_price = float(trades[0]['price'])
```

### Issue 4: Insufficient balance

**Symptoms**: 422 error "Insufficient balance"

**Solutions**:
1. Check funds are in **Futures Wallet** (not Spot)
2. Transfer from Spot to Futures on CoinDCX web
3. Calculate required margin correctly:
   ```python
   margin_needed = (quantity * price) / leverage
   ```

### Issue 5: Order not filling

**Symptoms**: Limit order stays open

**Solutions**:
1. Check if price is too far from market
2. Use tighter limit prices
3. Consider market order for immediate execution
4. Check order status:
   ```python
   orders = client.get_orders(status="open")
   for order in orders:
       if order['id'] == order_id:
           print(f"Status: {order['status']}")
           print(f"Remaining: {order['remaining_quantity']}")
   ```

---

## Advanced Usage

### Creating Custom Trading Bot

```python
class CoinDCXTradingBot:
    def __init__(self, pair, leverage=3):
        self.client = CoinDCXFutures()
        self.pair = pair
        self.leverage = leverage

    def get_current_price(self):
        trades = self.client.get_trades(self.pair)
        return float(trades[0]['price'])

    def buy(self, quantity, price=None):
        """Buy with market or limit order"""
        if price:
            order_type = OrderType.LIMIT_ORDER
        else:
            order_type = OrderType.MARKET_ORDER

        order = self.client.place_order(
            pair=self.pair,
            side=OrderSide.BUY,
            order_type=order_type,
            quantity=quantity,
            price=price,
            leverage=self.leverage,
            margin_currency="INR",
            position_margin_type="isolated"
        )

        return order[0]['id']

    def sell(self, quantity, price=None):
        """Sell with market or limit order"""
        if price:
            order_type = OrderType.LIMIT_ORDER
        else:
            order_type = OrderType.MARKET_ORDER

        order = self.client.place_order(
            pair=self.pair,
            side=OrderSide.SELL,
            order_type=order_type,
            quantity=quantity,
            price=price,
            leverage=self.leverage,
            margin_currency="INR",
            position_margin_type="isolated"
        )

        return order[0]['id']

    def close_all_positions(self):
        """Close all open positions for this pair"""
        positions = self.client.get_positions()
        for pos in positions:
            if pos.pair == self.pair and pos.active_pos != 0:
                self.client.exit_position(pos.id)
                print(f"✓ Closed position: {pos.id}")

    def cancel_all_orders(self):
        """Cancel all open orders for this pair"""
        orders = self.client.get_orders(status="open")
        for order in orders:
            if order.get('pair') == self.pair:
                self.client.cancel_order(order['id'])
                print(f"✓ Cancelled order: {order['id']}")

# Usage
bot = CoinDCXTradingBot("B-ETH_USDT", leverage=3)
current_price = bot.get_current_price()
print(f"Current: ₹{current_price:,.2f}")

# Buy 0.1 ETH at market
order_id = bot.buy(0.1)
print(f"Bought: {order_id}")

# Or buy at limit price
order_id = bot.buy(0.1, price=3800)
print(f"Limit order: {order_id}")
```

---

## Quick Reference Commands

```python
from coindcx_futures import CoinDCXFutures, OrderSide, OrderType

client = CoinDCXFutures()

# Market data
instruments = client.get_active_instruments()
details = client.get_instrument_details("B-ETH_USDT")
orderbook = client.get_orderbook("B-ETH_USDT", depth=10)
trades = client.get_trades("B-ETH_USDT")

# Orders
order = client.place_order(pair="B-ETH_USDT", side=OrderSide.BUY,
                           order_type=OrderType.LIMIT_ORDER, quantity=0.1,
                           price=3800, leverage=3, margin_currency="INR")
client.cancel_order(order_id="...")
client.cancel_all_orders()

# Positions
positions = client.get_positions()
client.exit_position(position_id="...")
client.add_margin(position_id="...", amount=500)
client.set_position_tpsl(position_id="...", take_profit_price=4500, stop_loss_price=3500)

# Account
trades = client.get_trade_history(pair="B-ETH_USDT")
transactions = client.get_transactions()
```

---

## Safety Checklist

Before running any trading script:

- [ ] Credentials in `.env` are correct
- [ ] API key has trading permissions
- [ ] Sufficient INR balance in Futures wallet
- [ ] Tested with minimum quantity first
- [ ] Stop loss strategy in place
- [ ] Position size appropriate for risk tolerance
- [ ] Leverage is correct for existing positions
- [ ] Understand liquidation price
- [ ] Monitoring plan in place

---

## Resources

- **CoinDCX Website**: https://coindcx.com
- **API Documentation**: CoinDCX-Futures-API.pdf (in project)
- **Support**: https://support.coindcx.com
- **Status Page**: https://status.coindcx.com

---

## License & Disclaimer

⚠️ **Trading Disclaimer**: Cryptocurrency trading carries substantial risk. This tool is for educational purposes. Always trade responsibly and never risk more than you can afford to lose.

**Repository**: https://github.com/vivek10051/coindcx-futures.git

---

*Last Updated: 2025-10-19*
*Version: 1.0*
*For AI Assistants: This guide provides comprehensive instructions for using the CoinDCX Futures Python library*
