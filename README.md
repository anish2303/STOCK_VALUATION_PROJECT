# 📊 Stock Valuation: CCA + Monte Carlo Simulation

> A professional-grade equity valuation notebook for Indian capital markets — built for analysts, by an analyst.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)](https://jupyter.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## 🔍 What This Project Does

This notebook implements a **two-pillar equity valuation framework** with full interactivity:

| Method | Approach | Output |
|--------|----------|--------|
| **Comparable Company Analysis (CCA)** | EV/EBITDA & P/E peer benchmarking | Implied price range |
| **Monte Carlo Simulation (MCS)** | 10,000 probabilistic scenarios | Price distribution |
| **Football Field Chart** | Aggregated valuation summary | Visual range comparison |
| **Driver Analysis** | Pearson correlation heatmap | Key uncertainty sources |

**Default example:** BSE Ltd. (BSE.NS) — the exchange operator — benchmarked against Indian capital-market infrastructure peers (CDSL, MCX, Angel One, 5paisa).

---

## 🧠 Methodology

### Comparable Company Analysis
1. Fetch live EV, EBITDA, Net Income, Revenue for target + peers via `yfinance`
2. Compute EV/EBITDA and P/E multiples per peer
3. Apply peer IQR (Q25–Median–Q75) to target financials → implied equity value → price per share

### Monte Carlo Simulation (EV/EBITDA Exit Multiple)

$$P_0 = \frac{\text{EBITDA}_{Y5} \times M_{\text{exit}}}{(1 + WACC)^5 \times \text{Shares}} - \frac{\text{Net Debt}}{\text{Shares}}$$

Inputs sampled from:

| Variable | Distribution | Why |
|----------|-------------|-----|
| Revenue CAGR (5Y) | Triangular(min, mode, max) | Bounded, analyst-friendly |
| EBITDA Margin (Y5) | Triangular | Models margin mean-reversion |
| Exit EV/EBITDA | Triangular — **calibrated to CCA IQR** | Links methods together |
| WACC | Normal(μ, σ) | Symmetric rate uncertainty |

---

## 🚀 Quick Start

```bash
# 1. Clone
git clone https://github.com/yourusername/stock-valuation-montecarlo.git
cd stock-valuation-montecarlo

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch
jupyter lab stock_valuation.ipynb
```

Then, in the notebook:
1. **Run Cell 3** — set your target ticker and peer group using the interactive widgets
2. **Run Cell 6** — fetch live data
3. **Run remaining cells sequentially** — CCA → Monte Carlo → Football Field → Summary

---

## 📁 Output Files

After running, the notebook saves:

| File | Contents |
|------|----------|
| `cca_multiples.png` | Peer EV/EBITDA and P/E bar charts |
| `monte_carlo_analysis.png` | 4-panel MC dashboard |
| `football_field_valuation.png` | Aggregated range chart |
| `driver_analysis.png` | Correlation heatmap + driver ranking |

---

## ⚙️ Configuration

All parameters are controlled via `ipywidgets` sliders in **Cell 3**:

| Parameter | Default | Description |
|-----------|---------|-------------|
| Target Ticker | `BSE.NS` | Yahoo Finance ticker (NSE: `.NS`, BSE: `.BO`) |
| Peer Group | 4 peers | Comma-separated Yahoo Finance tickers |
| # Simulations | 10,000 | Monte Carlo iterations (up to 50,000) |
| Revenue CAGR (mode) | 15% | Central case for 5-year revenue CAGR |
| WACC (mean) | 12% | Mean discount rate |

---

## 📚 Data Source

All financial data is fetched live from **Yahoo Finance** via the `yfinance` library. Figures represent trailing twelve months (TTM) as available.

> ⚠️ **Disclaimer:** This project is for educational and research purposes only. It does not constitute investment advice. Always verify data against official company filings.

---

## 🛠 Tech Stack

```
Python 3.10    NumPy    SciPy    pandas    matplotlib
seaborn        yfinance ipywidgets         JupyterLab
```

---

## 🔮 Roadmap / Enhancements

- [ ] FCFF two-stage DCF as a third valuation pillar
- [ ] Streamlit web app for browser-based access
- [ ] Automated peer discovery via sector/industry filters
- [ ] Macro stress scenarios (rate shock, earnings contraction)
- [ ] NSE bulk data integration for higher-quality fundamentals

---

## 👤 Author

**[Your Name]**  
MBA (Finance & Analytics) | SEBI-Registered Research Analyst  
[LinkedIn](https://linkedin.com/in/yourprofile) · [GitHub](https://github.com/yourusername) · [Portfolio](https://yoursite.com)
