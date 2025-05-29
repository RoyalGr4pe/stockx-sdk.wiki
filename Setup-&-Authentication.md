# 🔑 Setup & Authentication

This page covers how to set up the StockX Python SDK and authenticate your requests using your API Key and JWT token.

---

## 📦 Installation

Install the SDK via pip:

```bash
pip install stockx-sdk
```

---

## ⚙️ Initialization

Before making any requests, you need to initialize the SDK with your **API Key** and **JWT Token**.

### Example:

```python
from stockx.connection import setup

# Replace with your actual API Key and JWT Token
setup(
    api_key="your-stockx-api-key",
    jwt="your-jwt-token"
)
```

This sets the required headers for all future API calls:

```python
HEADERS = {
    "Content-Type": "application/json",
    "x-api-key": "your-stockx-api-key",
    "Authorization": "Bearer your-jwt-token"
}
```

---

## 🧪 Test Your Setup

You can test your setup by calling a simple endpoint, like fetching a single listing or order.

```python
import asyncio
from stockx.listings import get_single_listing

async def test():
    result = await get_single_listing("your-listing-id")
    print(result)

asyncio.run(test())
```

If configured correctly, you’ll receive a JSON response from the StockX API.

---

## 📄 Where to Get API Keys

- To access the StockX API, you'll need to apply for access via the [StockX Developer Portal](https://developer.stockx.com/)
- Once approved, you'll be issued an API Key and can generate JWT tokens

---

## 🔁 Regenerating JWTs

JWTs typically expire after a certain period. If you encounter 401 Unauthorized errors, try regenerating your JWT via the StockX developer console and re-run the `setup()` function with the new token.

---

## ✅ You're Ready!

Once authenticated, you can explore other parts of the SDK:
- [Listings API](./Listings-API)
- [Orders API](./Orders-API)
- [Historical Data](./Historical-Orders)

For any issues or questions, feel free to [open an issue](https://github.com/RoyalGr4pe/stockx-sdk/issues).

---
```
