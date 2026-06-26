# crypto-backtracker-overview
# Kinka — BTC Backtesting Platform

Personal project. Collects second-by-second BTC/ETH market data from OKX and runs grid-based leveraged trading simulations against it. The code is private but here's how it's built.

---

## What it does

- Ingests live and historical OHLC candle data (1s intervals) from the OKX API into PostgreSQL
- Runs a configurable grid algorithm that simulates leveraged order placement, take-profit, and liquidation events cycle by cycle
- Lets you save and compare bot strategy presets via a Vue dashboard
- Keeps the database up to date automatically with an hourly Go service
- Telegram bot for remote monitoring and triggering data fetches

---

## Architecture

```
┌──────────────────────────────────────┐
│           KinkaFront                 │
│     Vue 3 + Vite + Tailwind          │
│  Configure bots, launch sims, view   │
└──────────────┬───────────────────────┘
               │ REST API
               ▼
┌──────────────────────────────────────┐
│      KinkaBack / dataExp             │
│      Go + Gin (port 3001)            │
│  Grid algo engine + config CRUD      │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│           PostgreSQL 16              │
│  BTC spot · ETH spot · BTC perpetual │
│  ~1 year of second-level OHLC data   │
└──────────┬──────────────┬────────────┘
           │              │
    ┌──────┴──────┐  ┌────┴──────────┐
    │  dataUpd    │  │ dailyCollector │
    │  Historical │  │ Hourly cron,  │
    │  bulk fetch │  │ gap detection │
    └─────────────┘  └───────────────┘
```

---

## Stack

**Backend:** Go, Gin, PostgreSQL 16, Docker  
**Frontend:** Vue 3, Vite, Tailwind CSS  
**Data source:** OKX public market API  
**Infra:** Docker Compose, Telegram Bot API

---

## Services

**dataExp** — core algorithm engine. Reads second-level price data, places a configurable grid of orders at calculated price levels, and simulates execution cycle by cycle (order hit → position open → take-profit or liquidation). Returns profit, cycle count, liquidation risk, and daily breakdown.

**dataUpd** — historical fetcher. Pulls batches of 60 candles at a time from OKX with rate limiting, deduplicates on insert, and validates coverage before finishing.

**dailyDataCollector** — scheduled service that runs every hour, fetches the last 12 hours for all instruments in parallel, detects gaps, and fills them with up to 3 retry attempts.

**btcTGbot** — Telegram bot for remote control: check system status, trigger a data fetch, cancel a running operation.

---

## Algorithm parameters

The grid bot is configured per simulation run:

| Parameter   | Description                                      |
|-------------|--------------------------------------------------|
| Symbol      | BTC, ETH, or BTC perpetual swap                  |
| Pos         | LONG or SHORT                                    |
| Lever       | Leverage multiplier                              |
| PriceStep   | Distance between grid orders (% of entry price) |
| TpLevel     | Take-profit target (%)                           |
| MargeI/S    | Initial and safety margin per order              |
| OrderAmount | Number of orders in the grid                     |
| MultStep    | Spacing progression multiplier                   |
| MultAmount  | Margin scaling multiplier across orders          |

Presets are saved and reloaded from the dashboard — 50+ strategy configs accumulated over testing.

<img width="3718" height="1732" alt="image" src="https://github.com/user-attachments/assets/16ec98c0-5446-4145-814c-597e9c9e4d9d" />


