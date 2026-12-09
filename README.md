# 🛍️ Digital Product Store Bot (`digital-product-store-bot`)

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Telegram: aiogram 3](https://img.shields.io/badge/Telegram-aiogram%203-0088cc.svg)](https://docs.aiogram.dev/)
[![Storage: SQLite](https://img.shields.io/badge/Storage-SQLite-003B57.svg)](https://www.sqlite.org/)
[![License: Proprietary Commercial](https://img.shields.io/badge/License-Proprietary%20Commercial-blue.svg)](#-commercial-licensing--deployment)

> **Public Architecture & Showcase Repository:** This repository presents the architecture, capabilities, and UI/CLI previews of the commercial `digital-product-store-bot` package. Source code is maintained privately and provided under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

A fail-closed **Telegram digital storefront and atomic license-key fulfillment engine** built with **aiogram 3**, **aiohttp**, **SQLite**, and **Streamlit**. Customers browse real-time inventory and create orders in Telegram; license keys or access tokens are dispensed from a pre-loaded SQLite pool **only after an HMAC-SHA256 signed payment webhook confirmation** and are never allocated twice.

---

## 🎯 Who It Is For

Designed for **independent software vendors, digital creators, micro-SaaS operators, and community store owners** who need automated 24/7 delivery of unique digital secrets in Telegram without double-selling keys or exposing inventory to unsigned requests:
- **Software developers:** selling activation codes and annual license keys from a pre-generated pool.
- **Course & e-book creators:** delivering private download tokens or lab access URLs upon confirmed checkout.
- **Gaming & community operators:** distributing gift vouchers, subscription passes, and single-use redeem codes.
- **Micro-SaaS teams:** issuing API tokens or seat keys directly in Telegram with an operator audit console.

---

## ✨ Key Features

- **Telegram Storefront Bot (`bot.py` — `aiogram 3`)**:
  - `/start` — welcome prompt with command usage instructions.
  - `/catalog` — lists catalog SKUs, USD prices, product descriptions, and real-time unclaimed key counts (`available_stock`).
  - `/buy <SKU> [PROMO_CODE]` — validates stock and optional promo code, creates a `PENDING_PAYMENT` order (`TG-<UTC_TIMESTAMP>-<HEX>`), records `buyer_chat_id`, and returns the exact amount due.
- **HMAC-SHA256 Payment Confirmation Webhook (`webhook.py` — `aiohttp`)**:
  - Exposes `POST /webhooks/payment` expecting JSON `{"order_id": "..."}` and header `X-Payment-Signature`.
  - Verifies constant-time (`hmac.compare_digest`) `HMAC-SHA256` signatures over `<order_id>:<amount_usd:.2f>:PAID` keyed with `PAYMENT_WEBHOOK_SECRET`, binding every confirmation to both the specific order ID and exact discounted amount.
  - Pushes the claimed secret directly to the buyer's Telegram chat (`deliver_key`); webhook HTTP responses never contain the license secret.
  - Explicit HTTP semantics: `200` (`fulfilled` or idempotent `already_fulfilled` on provider retries), `400` (malformed JSON or missing `order_id`), `401` (missing or invalid HMAC signature), `404` (unknown order), and `409` (`out of stock`, after persisting `OrderState.OUT_OF_STOCK`).
- **Fail-Closed Security & Explicit Sandbox Mode (`config.py`, `store.py`)**:
  - `PAYMENT_SANDBOX` defaults to `false`. In live mode, `run_bot()` refuses to start without `TELEGRAM_BOT_TOKEN` and `PAYMENT_WEBHOOK_SECRET`, and `SandboxPaymentGateway` rejects all verifications if the secret is empty.
  - Setting `PAYMENT_SANDBOX=true` enables self-signed local demo checkouts (`sandbox_confirm`) with prominent sandbox warnings across Telegram messages, CLI output, and the Streamlit dashboard.
- **Atomic SQLite Key Allocation & Promo Code Engine (`store.py`, `models.py`)**:
  - Manages `products`, `license_pool`, `promo_codes`, and `orders` (`OrderState`: `PENDING_PAYMENT`, `PAID_FULFILLED`, `OUT_OF_STOCK`, `CANCELLED`).
  - `confirm_payment_and_fulfill()` executes inside a `BEGIN IMMEDIATE` SQLite write transaction so concurrent webhook calls can never claim the same `LicenseKeyItem` or double-fulfill an order.
  - Percentage `PromoCode` vouchers enforce `active` status and `max_uses` redemption caps, incrementing `used_count` atomically upon payment confirmation.
- **Streamlit Operator Admin Console (`dashboard.py`)**:
  - Real-time KPI cards (`Fulfilled Orders`, `Net Revenue ($)`, `Promo Discounts Given ($)`, `Unclaimed License Keys`).
  - Live `Catalog & License Pool Stock` table (`available_stock` and `sold_count` per SKU) and `Customer Fulfillment Audit Log`.
  - Sidebar controls to seed/reload demo data, replenish single license keys (`Replenish License Key`), and—when `PAYMENT_SANDBOX=true`—simulate instant purchases (`Simulate Instant Purchase` stays locked in live mode).
- **CLI Seeder & CSV/JSON Exporter (`cli.py`)**:
  - Seeds a synthetic 3-SKU catalog (`PRO-VPN-1Y`, `SQL-MASTERY-PDF`, `UI-KIT-FIGMA`), 7 license keys, and 2 promo codes (`LAUNCH20`, `VIP50`), and exports order records to CSV plus store revenue/inventory metrics to JSON.

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Clients["External Actors"]
        USER["Telegram Customer"]
        PSP["Payment Provider"]
    end

    subgraph Runtime["Application Interfaces (src/digital_product_store_bot)"]
        BOT["bot.py (aiogram 3)\n/start · /catalog · /buy"]
        HOOK["webhook.py (aiohttp)\nPOST /webhooks/payment"]
        CLI["cli.py\nDemo Seeder & CSV/JSON Exporter"]
        DASH["dashboard.py\nStreamlit Admin Console"]
    end

    subgraph Core["Fulfillment & Persistence"]
        ENG["store.py (StoreFulfillmentEngine)\nHMAC Verifier · Promo Engine · BEGIN IMMEDIATE Lock"]
        DB[("SQLite DB\nproducts · license_pool\npromo_codes · orders")]
    end

    USER --> BOT
    BOT --> ENG
    PSP --> HOOK
    HOOK --> ENG
    ENG --> DB
    HOOK -- "deliver_key() via Bot" --> USER
    CLI --> ENG
    DASH --> ENG
```

---

## 🔄 Checkout & Atomic Key Delivery Flow

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Customer (Telegram)
    participant Bot as bot.py (aiogram 3)
    participant Hook as webhook.py (aiohttp)
    participant Engine as StoreFulfillmentEngine
    participant DB as SQLite (BEGIN IMMEDIATE)
    participant PSP as Payment Provider

    Customer->>Bot: /catalog
    Bot->>Engine: list_products_with_stock()
    Engine->>DB: Count unclaimed keys per SKU
    Bot-->>Customer: Catalog SKUs, USD prices, available_stock
    Customer->>Bot: /buy PRO-VPN-1Y LAUNCH20
    Bot->>Engine: create_checkout_order(sku, promo_code, buyer_chat_id)
    Engine->>DB: Validate stock & promo, insert PENDING_PAYMENT order
    Bot-->>Customer: Order ID & discounted amount due
    PSP->>Hook: POST /webhooks/payment + X-Payment-Signature
    Hook->>Engine: confirm_payment_and_fulfill(order_id, signature)
    Engine->>Engine: Verify HMAC-SHA256("{order_id}:{amount}:PAID")
    Engine->>DB: BEGIN IMMEDIATE -> claim 1 key -> increment promo -> PAID_FULFILLED
    Engine-->>Hook: Fulfilled DigitalOrder
    Hook->>Bot: deliver_key(buyer_chat_id, delivered_secret)
    Bot-->>Customer: License key / access token message
    Hook-->>PSP: HTTP 200 {"status": "fulfilled", "order_id": "...", "delivered": true}
```

---

## 🚀 Quick Start (Licensed Package Deployment)

> The commands below apply after receiving access to the licensed source package or private repository. This public repository contains documentation and visual previews only.

### 1. Set Up Environment & Install Dependencies

From the root directory of the delivered source package:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .   # installs `src/` package so `digital_product_store_bot` modules are importable
cp .env.example .env
```

### 2. Seed Demo Catalog & Export CSV/JSON Reports via CLI

```bash
python -m digital_product_store_bot.cli --demo --out-csv data/fulfilled_orders.csv --out-json data/store_summary.json
```

All CLI options supported by `digital_product_store_bot.cli`:
- `--db DB` — SQLite database path (default: `data/digital_store.db`).
- `--demo` — seed synthetic digital products, license keys, promo codes, and (only when `PAYMENT_SANDBOX=true`) self-signed sample orders.
- `--out-csv OUT_CSV` — output CSV path for digital orders (default: `data/fulfilled_orders.csv`).
- `--out-json OUT_JSON` — output JSON path for catalog stock and revenue summary (default: `data/store_summary.json`).

### 3. Launch the Streamlit Admin Console

```bash
streamlit run src/digital_product_store_bot/dashboard.py
```

### 4. Run the Live Telegram Bot & Payment Webhook Server

Set `TELEGRAM_BOT_TOKEN` and `PAYMENT_WEBHOOK_SECRET` in `.env` (or set `PAYMENT_SANDBOX=true` for an offline self-signed demo), then run:

```bash
python -m digital_product_store_bot.bot
```

---

## ⚙️ Configuration (`.env`)

| Variable | Default | Description |
|----------|---------|-------------|
| `TELEGRAM_BOT_TOKEN` | `""` (`your_bot_token_here` in `.env.example`) | Telegram Bot token from `@BotFather` (required to run `bot.py`; optional for CLI and dashboard). |
| `STORE_DB_PATH` | `data/digital_store.db` | SQLite database file path for products, license pool, promo codes, and orders. |
| `PAYMENT_SANDBOX` | `false` | Demo-only flag (`1`/`true`/`yes`/`on`). Keeps live checkouts fail-closed when `false`; enables self-signed demo fulfillments when `true`. |
| `PAYMENT_WEBHOOK_SECRET` | `""` | Shared HMAC-SHA256 secret used to verify `X-Payment-Signature` on `POST /webhooks/payment` (required when `PAYMENT_SANDBOX=false`). |
| `WEBHOOK_HOST` | `127.0.0.1` | Bind address for the embedded `aiohttp` payment webhook listener in live mode. |
| `WEBHOOK_PORT` | `8080` | Bind port for `POST /webhooks/payment` in live mode. |

---

## 🖥 Sample CLI Output

```text
$ python -m digital_product_store_bot.cli --demo
[INFO] Sample orders skipped: set PAYMENT_SANDBOX=true to self-sign them.
[OK] Exported digital orders CSV -> data/fulfilled_orders.csv
[OK] Exported store summary JSON -> data/store_summary.json
 - PRO-VPN-1Y (ShieldWire VPN Pro — 1 Year License): Price=$39.00 | Available=3 | Sold=0
 - SQL-MASTERY-PDF (Production SQL & Query Tuning Handbook (PDF + Labs)): Price=$24.00 | Available=2 | Sold=0
 - UI-KIT-FIGMA (SaaS Dashboard Component Library (Figma + React)): Price=$59.00 | Available=2 | Sold=0
```

---

## 🧪 Running Tests & Linter

The automated test suite (`22` passing checks across `test_fulfillment_guards.py`, `test_payment_modes.py`, and `test_store_and_cli.py`) verifies fail-closed startup guards, HMAC amount/order binding, idempotent webhook retries, concurrent `BEGIN IMMEDIATE` key-claim serialization, `OUT_OF_STOCK` persistence, promo exhaustion, and CLI report exports:

```bash
pytest -v
ruff check src tests
```

---

## 📌 Known Limitations & Custom Extensions

The core package intentionally focuses on deterministic SQLite key-pool locking and generic HMAC webhook verification. The following capabilities are delivered as custom per-project extensions:
- **Payment Provider Adapters**: Native translators for Stripe, Telegram Stars, Monobank Acquiring, or crypto invoice gateways into the store's signed `POST /webhooks/payment` contract.
- **Expiring File Delivery**: Pre-signed S3/R2 download URLs with TTL and download-count limits.
- **Rich Bot Navigation & Bulk Admin Tools**: Multi-category inline Telegram keyboards and bulk CSV/TXT license-key uploads in the Streamlit admin console.

---

## 🖼️ User Interface & System Preview

*Captured directly from the working Streamlit admin console, CLI runner, and automated pytest suite.*

![Streamlit admin console: KPI metrics, catalog stock levels, and live-mode sidebar controls](screenshots/02_dash1_overview.png)

![CLI help output listing --db, --demo, --out-csv, and --out-json options](screenshots/04_cli_1.png)

![Automated test suite output: 22 pytest checks passing](screenshots/01_tests.png)

All screenshots (4): [screenshots/](screenshots/README.md)

---

## 💼 Commercial Licensing & Deployment

This production module is developed and maintained by **Nataliia Zyma**.

The core engine is closed-source proprietary software available for **commercial licensing**, **custom enterprise integration**, or **turnkey business deployment**:
- **Direct Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)
- **Turnkey Integration:** Full setup with your payment provider, catalog, custom business rules, and SLA monitoring within 48–72 hours.
- **SLA & Response:** Enterprise inquiries are reviewed and answered within 2–4 business hours.

---

## 🔗 Related Solutions

- [**CRM Webhook Sync Bridge**](https://github.com/zymaneta-eng/crm-webhook-sync-bridge): standalone webhook ingestion middleware with HMAC verification, idempotency deduplication, audit logging, and a retry / Dead-Letter Queue.
