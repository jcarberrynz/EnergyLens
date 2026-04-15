# ⚡ EnergyLens — Site Energy Analytics

A single-file web application for analysing 12 months of half-hourly electricity consumption data for a business site. No server required — runs entirely in the browser.

![EnergyLens Screenshot](https://img.shields.io/badge/EnergyLens-v1.0-39e07a?style=flat-square&logo=lightning)

---

## 🚀 Live Demo (GitHub Pages)

Host it yourself in 2 minutes — see [Deployment](#deployment) below.

---

## ✨ Features

- **CSV import** — drag-and-drop half-hourly consumption data (auto-detects datetime & kWh columns)
- **Operating hours config** — select operating days and hours; all other periods treated as out-of-hours
- **Site parameters** — floor area (m²) for energy intensity benchmarking
- **Energy cost input** — $/kWh for cost calculations
- **Optional production data** — monthly volumes for energy intensity (kWh/unit) benchmarking
- **Dashboard with:**
  - Monthly consumption & cost bar/line chart (highlights highest/lowest months)
  - Peak & minimum half-hourly demand per month
  - Average daily load profile (operating vs out-of-hours colour coded)
  - In-hours vs out-of-hours consumption split (stacked bar + ratio bar)
  - Anomaly detection (demand spikes, high out-of-hours, unusual months)
  - Energy intensity benchmark grid (if production data provided)
  - AI-powered energy intelligence report (requires Anthropic API key, or uses built-in rule-based commentary)

---

## 📁 CSV Format

The app auto-detects columns. Supported formats:

```
Datetime,kWh
2024-01-01 00:00,1.234
2024-01-01 00:30,1.156
...
```

Or with a date column named: `Date`, `Time`, `Period`, `Timestamp` — and a consumption column named: `kWh`, `Consumption`, `Energy`, `Usage`, `Demand`, `Reading`.

**DD/MM/YYYY HH:MM** format is also supported:
```
Date,kWh
01/01/2024 00:00,1.234
01/01/2024 00:30,1.156
```

A sample CSV is included: `sample_data.csv`  
Or click **"Load sample data"** in the app to generate synthetic data instantly.

---

## 🤖 AI Commentary

For the full AI-powered energy intelligence report, enter your [Anthropic API key](https://console.anthropic.com/) in the setup panel. The key is used client-side only and never stored.

Without an API key, the app generates rule-based commentary from the data.

---

## 🌐 Deployment

### GitHub Pages (recommended)

1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, root `/`
4. Your app will be live at `https://yourusername.github.io/energylens/`

### Local

Just open `index.html` in any modern browser. No build step, no dependencies to install.

---

## 📦 Files

```
energylens/
├── index.html        # Entire application (self-contained)
├── sample_data.csv   # Example half-hourly data
└── README.md
```

---

## 🔧 Tech Stack

- **Vanilla HTML/CSS/JS** — zero build tooling
- **Chart.js 4** — charting
- **PapaParse 5** — CSV parsing
- **Anthropic API** — AI commentary (optional)
- Both Chart.js and PapaParse loaded from cdnjs CDN

---

## 📋 Usage Guide

1. Upload your CSV (or click "Load sample data")
2. Configure operating days and hours
3. Enter floor area and energy cost
4. Optionally enter monthly production volumes and unit label
5. Optionally paste your Anthropic API key for AI analysis
6. Click **Analyse Site**
7. Press `Esc` to return to setup and re-run with different parameters

---

## 📄 License

MIT — free to use, modify, and distribute.
