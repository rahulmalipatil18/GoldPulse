# GoldPulse

> **Track the Market. Understand the Moment.**  
> *MCX Gold Commodity Derivatives Analytics Platform*

[![Live Demo](https://img.shields.io/badge/Live%20Demo-goldpulse--opal.vercel.app-gold?style=for-the-badge&logo=vercel&logoColor=white)](https://goldpulse-opal.vercel.app/)
[![Technology](https://img.shields.io/badge/Frontend-HTML5%20%7C%20CSS3%20%7C%20Vanilla%20JS-blue?style=for-the-badge)](https://goldpulse-opal.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/rahulmalipatil18/GoldPulse)

🔗 **Live Application Demo:** [https://goldpulse-opal.vercel.app/](https://goldpulse-opal.vercel.app/)

---

## 📌 Overview

**GoldPulse** is an institutional-grade commodity derivatives analytics web platform engineered for real-time tracking, relative-value basis analysis, and statistical mean-reversion arbitrage across Multi Commodity Exchange of India (MCX) gold futures contracts.

Built specifically as a **Web Technology** application using **HTML5, CSS3, and Vanilla JavaScript** on the frontend and an asynchronous **FastAPI** backend, GoldPulse enables commodity analysts, physical bullion dealers, and quantitative traders to monitor price dislocations between standard bullion benchmarks and fractional micro-lot contracts.

---

## 🎯 Domain & Market Problem

On the MCX exchange, gold futures trade across contracts with varying quotation units, lot sizes, and fineness grades:
- **GOLDM (Gold Mini):** Quoted per 10g, 100g lot, 995 fineness *(Institutional Benchmark Reference)*
- **GOLDTEN (Gold 10):** Quoted per 10g, 10g lot, 995 fineness
- **GOLDGUINEA (Gold Guinea):** Quoted per 8g, 8g lot (1 coin), 995 fineness
- **GOLDPETAL (Gold Petal):** Quoted per 1g, 1g lot, 999 fine bullion

Because quotation units and physical deliverables differ, direct raw price comparison creates an optical distortion. **GoldPulse** resolves this by mathematically normalizing all contracts to a standard **₹/10g 995-grade equivalent basis**, tracking rolling basis spreads, and evaluating statistical dislocations via $Z$-score thresholds.

---

## 📸 Visual Previews

### 1. Overview Dashboard & Contract Comparison
![Overview Dashboard](assets/screenshots/screenshot_verified_desktop.png)

### 2. Walk-Forward Mean-Reversion Backtesting Engine
![Backtesting Panel](assets/screenshots/screenshot_backtest_verified.png)

### 3. Single-Day Genuine MCX Snapshot Alert
![Single-Day Snapshot Alert](assets/screenshots/screenshot_snapshot_alert_verified.png)

### 4. Full-Stack Live FastAPI Integration
![Fullstack Live Mode](assets/screenshots/screenshot_fastapi_verified.png)

---

## 🚀 Key Features

1. **Pure Web Technology Frontend:**
   - Semantic **HTML5** structure.
   - Obsidian dark glassmorphism design using pure **CSS3** with gold accents, CSS variables, and fluid responsive grid layouts.
   - Dynamic, reactive state management using pure **Vanilla JavaScript** (Zero React, Vue, Angular, TypeScript, or Tailwind).

2. **Cross-Contract Normalization Calculator:**
   - Real-time conversion of any contract quotation into standardized 10g and 1g benchmarks.
   - Purity fineness adjustment toggle ($995/999$).

3. **Walk-Forward Mean-Reversion Backtesting Engine:**
   - Seamless dual-mode execution: queries the FastAPI `/api/backtest` endpoint when available; falls back automatically to an in-browser walk-forward simulation engine when offline.
   - Models realistic execution with strictly non-lookahead next-bar Open fills, exit reversion thresholds ($|Z| \le 0.5\sigma$), max holding stops, and 4-leg transaction friction ($5.0$ bps).
   - Complete 5-metric scorecard (Total Trades, Win Rate %, Net Return %, Profit Factor, Max Drawdown %) and granular trade log.

4. **Multi-Source CSV Ingestion & Quality Assessment:**
   - Full support for authentic MCX Bhavcopy archives with 14 fuzzy column aliases.
   - Client-side offline fallback parsing with automatic filtering of option contracts (`CE`, `PE`, `OPTFUT`) and deduplication scorecard.

5. **Single-Trading-Day Snapshot Alert:**
   - Detects when insufficient historical sessions exist ($N < 5$) for rolling 20-day SMA statistics.
   - Gracefully suppresses empty Bollinger Band charts and displays an amber alert banner alongside a 4-card static spread breakdown.

6. **Unified FastAPI Backend:**
   - High-performance asynchronous Python REST API serving statistical analysis, Bhavcopy ingestion, and backtest simulations.
   - Configured static mounting to serve the Vanilla HTML5 frontend directly from `/`.

---

## 📁 Repository Structure

```
GoldPulse/
├── index.html              # Core semantic HTML5 application layout
├── css/
│   └── style.css           # Premium obsidian & gold glassmorphism styles
├── js/
│   └── script.js          # Reactive Vanilla JS logic, router, and math engine
├── assets/
│   ├── sample_bhavcopy.csv # Sample authentic MCX Bhavcopy file
│   └── screenshots/        # Verified application screenshots
├── backend/
│   ├── main.py             # FastAPI backend app & static file mounting
│   ├── analytics.py        # Statistical math, Z-scores, and Bollinger bands
│   ├── backtesting.py      # Quantitative walk-forward backtest engine
│   ├── ingestion.py        # CSV parser, fuzzy matching, and validation
│   ├── test_api.py         # Pytest API integration tests
│   └── test_ingestion.py   # Pytest ingestion & schema tests
├── data/                   # Historical and reference commodity datasets
└── README.md               # Project documentation
```

---

## 🛠️ Getting Started

### Prerequisites
- Python 3.10+ (with `fastapi`, `uvicorn`, `pandas`, `pytest`)
- Any modern web browser (Chrome, Edge, Firefox, Safari)

---

### 🌐 Live Online Demo (No Installation Required)

Experience the live application hosted directly on Vercel:  
👉 **[https://goldpulse-opal.vercel.app/](https://goldpulse-opal.vercel.app/)**

---

### Local Execution Method 1: Full-Stack Mode (FastAPI + Vanilla Frontend)

Run the FastAPI backend server, which hosts both the API endpoints and the static Vanilla frontend:

```powershell
cd GoldPulse
python -m uvicorn main:app --app-dir backend --host 127.0.0.1 --port 8000 --reload
```

Open your browser at:
👉 **`http://127.0.0.1:8000/`**

---

### Method 2: Standalone Static Mode (Client Simulation)

Run completely offline using Python's built-in HTTP server:

```powershell
cd GoldPulse
python -m http.server 8085
```

Open your browser at:
👉 **`http://localhost:8085/`**

*GoldPulse automatically detects when the backend is offline and seamlessly switches to the high-fidelity in-browser simulation engine.*

---

### Method 3: Running Backend Unit Tests

Execute the comprehensive Pytest verification suite:

```powershell
cd GoldPulse
pytest backend/test_api.py backend/test_ingestion.py -v
```

All 15 test suites cover API routes, payload validation, Bhavcopy normalization, and backtest analytics.

---

## ⚖️ License & Academic Disclosure

Developed for Web Technology project submission. Commodity market simulation metrics and backtested results model realistic exchange execution friction but do not constitute investment advice.
