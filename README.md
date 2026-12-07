# 🛍️ Digital Product Store Bot

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](#)
[![aiogram 3](https://img.shields.io/badge/Telegram-aiogram%203-0088cc.svg)](#)
[![Storage: SQLite](https://img.shields.io/badge/Storage-SQLite-003B57.svg)](#)
[![License](https://img.shields.io/badge/License-Proprietary%20Commercial-orange.svg)](#-commercial-licensing--deployment)

A Telegram storefront for digital goods built with **aiogram 3** and **SQLite**. Customers browse the catalog and place orders in Telegram; a license key or access token is issued **only after a signed payment confirmation** and is never issued twice. Store operators manage stock and audit orders in a **Streamlit** admin console.

> This repository is a public showcase. The source code is closed and available under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

---

## 🎯 Use Cases

- **Software developers:** selling license keys and activation codes from a pre-loaded pool.
- **Course and content creators:** delivering access tokens or personal download links for e-books and courses.
- **Gaming and niche communities:** distributing vouchers, gift codes, and access passes.
- **Micro-SaaS vendors:** handing out activation keys to paying customers directly in Telegram.

---

## ✨ What the Core Engine Includes

- **Telegram bot (aiogram 3)**
  - `/start`: welcome message.
  - `/catalog`: products with prices and the live number of available keys.
  - `/buy <SKU> [PROMO_CODE]`: creates an order and shows the amount due.
- **Payment confirmation webhook**
  - An aiohttp endpoint (`POST /webhooks/payment`) accepts payment confirmations signed with HMAC-SHA256 (`X-Payment-Signature` header).
  - The signature is bound to the order ID and the exact order amount, so a confirmation cannot be reused for another order or a different price.
  - After a valid confirmation the bot sends the key to the buyer's Telegram chat. The webhook response never contains the key itself.
  - Repeated confirmations from the provider are idempotent: the order is fulfilled and the key is delivered once.
- **Fails closed by default**
  - Without `PAYMENT_WEBHOOK_SECRET` the live bot refuses to start, and every signature check fails.
  - `PAYMENT_SANDBOX=true` enables self-signed test payments for local demos only; sandbox mode is clearly flagged in the bot, CLI, and dashboard.
- **Atomic key allocation**
  - Key claiming runs inside a SQLite `BEGIN IMMEDIATE` transaction, so concurrent confirmations cannot receive the same key or fulfill one order twice. This is covered by concurrency tests.
  - When a product runs out of keys, the order is stored as `OUT_OF_STOCK` and the webhook returns HTTP 409.
- **Promo codes**
  - Percentage discounts with a usage limit and an active flag. Exhausted or inactive codes are rejected at checkout.
- **Streamlit admin console**
  - Fulfilled orders, net revenue, promo discounts given, and unclaimed keys at a glance.
  - Catalog table with available and sold keys per SKU.
  - Form to add a license key or access token to a product's pool.
  - Customer fulfillment audit log.
- **CLI and reports**
  - Seeds a synthetic demo catalog and exports orders to CSV and a stock and revenue summary to JSON.

---

## 🏗 System Architecture

```mermaid
flowchart TD
    USER["Customer (Telegram)"]
    BOT["aiogram 3 bot<br/>/start · /catalog · /buy"]
    PSP["Payment provider"]
    HOOK["POST /webhooks/payment<br/>(aiohttp, HMAC-SHA256)"]
    ENGINE["Fulfillment engine<br/>orders · promo codes · key pool"]
    DB[("SQLite")]
    DASH["Streamlit admin console"]
    CLI["CLI: demo seed, CSV/JSON export"]

    USER --> BOT --> ENGINE
    PSP --> HOOK --> ENGINE
    ENGINE --> DB
    ENGINE -- "key delivered" --> BOT --> USER
    DASH --> DB
    CLI --> DB
```

## 🔄 Checkout and Key Delivery

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Customer (Telegram)
    participant Bot as Store Bot
    participant Engine as Fulfillment Engine
    participant DB as SQLite
    participant PSP as Payment Provider

    Customer->>Bot: /catalog
    Bot->>Engine: List products with stock
    Engine->>DB: Count unclaimed keys per SKU
    Bot-->>Customer: Catalog with prices and stock
    Customer->>Bot: /buy PRO-VPN-1Y LAUNCH20
    Bot->>Engine: Create order (check stock, apply promo)
    Engine->>DB: Insert order (PENDING_PAYMENT)
    Bot-->>Customer: Order created, amount due
    PSP->>Engine: POST /webhooks/payment (signed)
    Engine->>Engine: Verify HMAC for order ID and amount
    Engine->>DB: BEGIN IMMEDIATE, claim one key, mark order PAID_FULFILLED
    Engine->>Bot: Fulfilled order
    Bot-->>Customer: License key / access token
```

---

## 🔌 Customization (Available on Request)

The following are **not part of the core engine** and are built per project:

- Adapters for specific payment providers (Telegram Stars, Monobank acquiring, Stripe, crypto invoices) that translate the provider's confirmation into the store's signed webhook.
- Expiring or download-limited file links.
- Inline keyboard catalog navigation and product categories in the bot.
- Bulk key import (CSV/TXT) in the admin console.

---

## 🧰 Technology Stack

- Python 3.10+, aiogram 3, aiohttp
- SQLite for the catalog, key pool, promo codes, and orders
- Streamlit and pandas for the admin console
- Pytest (including async and concurrency tests) and Ruff linting, run in GitHub Actions CI

---

## 🚀 Running the Core (Licensed Customers)

The source code is delivered under a commercial license. With the source in place:

```bash
# Install
pip install -r requirements.txt
pip install -e .
cp .env.example .env   # set TELEGRAM_BOT_TOKEN and PAYMENT_WEBHOOK_SECRET

# Run the Telegram bot (also starts the payment webhook in live mode)
python -m digital_product_store_bot.bot

# Launch the admin console
streamlit run src/digital_product_store_bot/dashboard.py

# Seed the demo catalog and export CSV/JSON reports
python -m digital_product_store_bot.cli --demo

# Tests and lint
pytest -v
ruff check src tests
```

### Configuration

| Variable | Purpose | Default |
| :--- | :--- | :--- |
| `TELEGRAM_BOT_TOKEN` | Bot token from @BotFather | required to run the bot |
| `STORE_DB_PATH` | SQLite database path | `data/digital_store.db` |
| `PAYMENT_WEBHOOK_SECRET` | HMAC secret shared with the payment provider | required in live mode |
| `PAYMENT_SANDBOX` | Self-signed test payments, for local demos only | `false` |
| `WEBHOOK_HOST` / `WEBHOOK_PORT` | Payment webhook listen address | `127.0.0.1` / `8080` |

---

## 🖼️ Screenshots

![Admin console: store metrics and license pool stock](screenshots/02_dash1_overview.png)

![CLI help](screenshots/04_cli_1.png)

![Test suite run](screenshots/01_tests.png)

All screenshots (4): [screenshots/](screenshots/README.md)

---

## 💼 Commercial Licensing & Deployment

This module is developed and maintained by **Nataliia Zyma**.

The source code is proprietary and available for **commercial licensing** or as a **turnkey deployment** with your payment provider and catalog:

- **Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)

---

## 🔗 Related Solutions

- [**CRM Webhook Sync Bridge**](https://github.com/zymaneta-eng/crm-webhook-sync-bridge): webhook ingestion middleware with HMAC verification, deduplication, an audit log, and a retry/Dead-Letter Queue. It is a separate product; connecting it to this store is a custom integration.
