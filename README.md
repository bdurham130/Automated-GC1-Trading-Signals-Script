# GC/SI Multi-Timeframe Strategy v1.4

> A professional-grade, two-tier algorithmic trading strategy for Gold (GC) and Silver (SI) futures, built in Pine Script v5 for TradingView. Combines Donchian Channel breakouts, EMA cross signals, VWAP validation, and RSI momentum filtering across multiple timeframes — with independent position management for swing trades and high-frequency scalps.

---

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Setup & Installation](#setup--installation)
- [Configuration](#configuration)
- [Signal Logic & Entry Rules](#signal-logic--entry-rules)
- [Risk Management](#risk-management)
- [Visual Features](#visual-features)
- [Alerts](#alerts)
- [Recommended Settings](#recommended-settings)
- [Disclaimer](#disclaimer)

---

## Overview

This strategy runs a **two-tier execution system** on a single chart:

| Tier | Purpose | Stop Width | Typical Hold |
|------|---------|------------|--------------|
| **Full (Swing)** | Trend-following position trades | Wider (2× Daily ATR) | Hours to days |
| **Scalp (Intraday)** | High-frequency momentum entries | Tight (1× 15m ATR, capped) | Minutes to hours |

Both tiers can run **simultaneously** on the same chart using TradingView's pyramiding feature. Each tier has its own entry logic, position sizing, trailing stop, and visual overlay — they operate fully independently.

---

## How It Works

### Signal Detection (Priority Cascade)

The strategy resolves a single directional bias using a top-down priority waterfall. The highest-priority source that triggers wins:

```
Daily Donchian Breakout  →  4H Donchian Breakout  →  1H Donchian Breakout
  →  1H EMA Cross  →  15m EMA Cross  →  5m EMA Cross
```

Once a direction is established (`LONG` or `SHORT`), each tier checks its own set of alignment and momentum gates before entering.

### Full Tier Gates (all must pass)
- Price is above/below the **4H SMA(20)**, **1H SMA(20)**, and **15m SMA(20)** in the signal direction
- **15m RSI** is within the configured band (default: 40–80 for longs, 20–60 for shorts)

### Scalp Tier Gates (any one path qualifies)
- **Path A** — Price above/below the **5m SMA(5)**
- **Path B** — Price above/below **5m SMA(10)** AND VWAP confirmed over the last N bars
- **Path C** — VWAP alone (price has respected VWAP for N consecutive bars)
- 15m RSI must also be within the scalp band

---

## Setup & Installation

### Requirements
- [TradingView](https://www.tradingview.com) account (free or paid)
- A GC or SI futures chart (or any symbol — inputs are configurable)
- Pine Script v5 support (available on all account tiers)

### Steps

1. **Open TradingView** and navigate to your chart (recommended: `MGC1!` or `GC1!` on a 5-minute timeframe).

2. **Open the Pine Script Editor** by clicking **"Pine Editor"** at the bottom of the screen.

3. **Paste the full strategy code** into the editor, replacing any existing content.

4. **Click "Add to chart"** (the button in the top-right of the editor panel).

5. The strategy will compile and attach to your chart. A settings dialog will appear — see [Configuration](#configuration) below.

6. *(Optional)* To set up alerts, see the [Alerts](#alerts) section.

---

## Configuration

All inputs are organized into labeled groups in the strategy settings panel (`Settings → Inputs`).

### 💰 Risk Management

| Input | Default | Description |
|-------|---------|-------------|
| Risk Per Trade (%) | 0.5% | Percentage of equity risked per trade |
| $ Per Point | $10.00 | Dollar value per point (MGC micro = $10, GC full = $100) |
| Max Contracts — Full | 5 | Hard cap on full-tier position size |
| Max Contracts — Scalp | 10 | Hard cap on scalp-tier position size |
| ATR Stop Mult (Full) | 2.0× | Multiplier applied to Daily ATR for full-tier stop |
| 15m ATR Mult (Scalp) | 1.0× | Multiplier applied to 15m ATR for scalp stops |
| Daily ATR Length | 14 | Period for ATR calculation |
| Min Stop $/oz (Full) | $15.00 | Floor for full-tier stop distance |
| Min Stop $/oz (Scalp) | $3.00 | Floor for scalp stop distance |
| Max Stop $/oz (Scalp) | $10.00 | Ceiling for scalp stop (hard cap) |
| Full Tier R:R | 2.0 | Risk-to-reward ratio for take profit on full trades |
| Scalp Tier R:R | 1.5 | Risk-to-reward ratio for scalp take profits |
| Trail to BE at % of TP | 50% | Moves stop to breakeven when this % of TP is reached |

### 📊 Donchian Channels

| Input | Default | Description |
|-------|---------|-------------|
| Daily Donchian Period | 20 | Lookback for daily channel breakout |
| 4H Donchian Period | 48 | Lookback for 4H channel breakout |
| 1H Donchian Period | 72 | Lookback for 1H channel breakout |

### 📈 EMA Cross

| Input | Default | Description |
|-------|---------|-------------|
| EMA Fast | 9 | Fast EMA period (used on 1H, 15m, 5m) |
| EMA Slow | 21 | Slow EMA period (used on 1H, 15m, 5m) |

### 🔋 RSI Filter

| Input | Default | Description |
|-------|---------|-------------|
| RSI Period (15m) | 14 | RSI calculation period on the 15m timeframe |
| RSI Long Min / Max (Full) | 40 / 80 | Acceptable RSI range for full-tier longs |
| RSI Short Min / Max (Full) | 20 / 60 | Acceptable RSI range for full-tier shorts |
| RSI Long Min / Max (Scalp) | 30 / 80 | Acceptable RSI range for scalp longs |
| RSI Short Min / Max (Scalp) | 20 / 70 | Acceptable RSI range for scalp shorts |

### 🎯 Alignment

| Input | Default | Description |
|-------|---------|-------------|
| SMA Standard Period (Full) | 20 | SMA used for 4H/1H/15m alignment gates |
| SMA VWAP-Assisted Period | 10 | SMA used in scalp Path B |
| SMA Scalp Period (5m only) | 5 | Ultra-fast SMA used in scalp Path A |
| VWAP Respect Bars | 2 | Number of consecutive bars price must hold above/below VWAP |

### 🕐 Session

| Input | Default | Description |
|-------|---------|-------------|
| Restrict to Session Window? | Off | Toggle to limit entries to a specific time window |
| Entry Window (ET) | 18:00–00:00 | Active trading hours (only applies when restriction is ON) |
| Max Trades Per Day | 8 | Daily trade cap across both tiers combined |

### 🎨 Visuals

| Input | Default | Description |
|-------|---------|-------------|
| Show TP / SL / Entry Lines | On | Draws persistent trade zone lines on chart |
| Show VWAP | On | Plots session VWAP |
| Show 5m EMAs | Off | Optionally display fast/slow EMAs on the 5m chart |
| Shade Session Window | On | Blue background shading during active session |
| Show Entry Labels | On | Labels with tier, direction, qty, SL, TP at each entry |

---

## Signal Logic & Entry Rules

### Full Tier Entry
```
Signal direction established (any Donchian or EMA source)
  AND price > 4H SMA(20) [for longs] / price < 4H SMA(20) [for shorts]
  AND price > 1H SMA(20) [for longs] / price < 1H SMA(20) [for shorts]
  AND price > 15m SMA(20) [for longs] / price < 15m SMA(20) [for shorts]
  AND 15m RSI within full-tier band
  AND no active full position
  AND daily trade cap not reached
  AND session window (if enabled)
```

### Scalp Tier Entry
```
Signal direction established
  AND (Path A OR Path B OR Path C) passes
  AND 15m RSI within scalp-tier band
  AND no active scalp position
  AND scalp direction matches signal OR no full position
  AND daily trade cap not reached
```

Scalps can **layer on top of** an active full position if they're in the same direction. They will not open against the full-tier direction.

### Breakeven Trail
Once price reaches **[Trail to BE %] × distance to TP**, the stop is automatically migrated to the entry price. This locks in a risk-free trade while the position continues toward its target.

### EOD Exit
Scalp positions are **force-closed at midnight ET** each day. Full positions are allowed to ride overnight.

---

## Risk Management

Position size is calculated dynamically each entry:

```
Risk Dollars  = Account Equity × Risk Per Trade %
Stop Distance = max(ATR × Multiplier, Min Stop Floor)
Stop Per Con  = Stop Distance × $ Per Point
Contracts     = floor(Risk Dollars / Stop Per Con), capped at Max Contracts
```

This means fewer contracts when stops are wider, and more contracts when stops are tight (scalps) — keeping dollar risk consistent across both tiers.

---

## Visual Features

- **Full Tier** — White entry line, green TP line, red SL line with color-filled zones
- **Scalp Tier** — Silver entry, aqua TP, orange SL with separate filled zones
- Lines extend forward in real time as the trade progresses
- On close, lines fade to gray (dotted) as historical markers
- **🧠 Thinking Panel** (top-right table) shows live evaluation of every gate: signal source, alignment checks, RSI values, sizing math, open positions, and running P&L

---

## Alerts

Four alert conditions are built in. To set them up:

1. Click the **Alerts** clock icon on TradingView
2. Click **"New Alert"**
3. Under **Condition**, select this strategy and choose from:
   - `⬆ FULL Long` — Full tier long entry
   - `⬇ FULL Short` — Full tier short entry
   - `⬆ SCALP Long` — Scalp tier long entry
   - `⬇ SCALP Short` — Scalp tier short entry
   - `⚡ Any Entry` — Fires on any entry across either tier

Alert messages include: tier, signal source, quantity, entry price, SL, TP, and dollar risk.

---

## Recommended Settings

| Setting | Recommended Value |
|---------|------------------|
| Chart Timeframe | 5 minutes |
| Symbol | `MGC1!` (Micro Gold) or `GC1!` (Full Gold) |
| $ Per Point | $10 for MGC, $100 for GC |
| Risk Per Trade | 0.5%–1.0% |
| Max Trades Per Day | 6–10 |
| Session Restriction | Enable during volatile sessions (NY open) |
| Scalp Max Stop | $8–$12/oz |

---

## Disclaimer

> **This strategy is provided for educational and informational purposes only. It does not constitute financial advice. Futures trading involves substantial risk of loss and is not suitable for all investors. Past performance is not indicative of future results. Always paper trade and backtest thoroughly before using real capital. The author assumes no liability for any trading losses.**

---

*Built with Pine Script v5 · Designed for TradingView · Gold & Silver Futures*
