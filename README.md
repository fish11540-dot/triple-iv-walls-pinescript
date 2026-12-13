# Triple IV Walls (CBOE + MOOMOO + YAS) — Pine Script v6

A multi-model Implied Volatility (IV) expected move and intraday pivot indicator built in **Pine Script v6** for futures and equity index traders (ES, NQ, GC, CL, RTY, YM, SI, NG, HG, BTC, ZN).

![Chart Preview](assets/chart_preview.png)

## Overview

Most intraday volatility indicators rely on a single static IV source. **Triple IV Walls** unifies three distinct volatility pricing models onto a single chart with a real-time comparison dashboard, closed-session preview projection, and a built-in historical IV parser:

1. **CBOE Model:** Automatically maps futures/ETF roots to corresponding CBOE volatility indices (`VIX1D`, `VIX`, `VXN`, `GVZ`, `OVX`, `RVX`, `VXD`, `VXSLV`) with configurable $\sqrt{252}$ or $\sqrt{365}$ annualization.
2. **External / 1DTE IV Model (Hybrid Engine):** Supports manual daily IV input, bulk historical CSV pasting (`YYYYMMDD,SYMBOL,IV` or multi-column legacy format), or hybrid overrides via an in-memory `map<int, float>` lookup table.
3. **YAS Pivots Model:** Captures exact 1-minute opening volatility index closes (e.g., 09:30–09:32 ET) paired with a locked RTH or Globex opening anchor to project intraday standard deviation bands ($\pm 0.25\sigma$ to $\pm 2.0\sigma$).

## Key Technical Features

- **Explicit Settlement vs. Last Price Engine:** Uses `ticker.modify(..., settlement_as_close)` to isolate official exchange settlement prices from last traded prices without altering chart settings.
- **1-Minute Snapshot Engine:** Fetches exact New York session closing prices (default `16:35 ET`) via lower-timeframe `request.security()` calls with strict trading-day boundary validation to prevent stale carry-forward.
- **Closed-Session Next-Day Preview:** Automatically detects session completion (`timenow >= sessionEndTs`) and projects next-session expected move walls using dashed lines.
- **Dual Real-Time Comparison Tables:** Displays side-by-side 1$\sigma$ move percentages, point distances, width ratios, anchor origins, and data pipeline health statuses.

## Installation & Usage

1. Open **TradingView** and navigate to the **Pine Editor**.
2. Copy the code from [`src/Triple_IV_Walls.pine`](src/Triple_IV_Walls.pine) and click **Add to chart**.
3. *(Optional)* Paste historical IV records into **③ MOOMOO Historical Data** using either format:
   - Long format: `20261130,NQ,26.634`
   - Wide format: `20261130,17.226,26.634,23.747`

## Roadmap (Planned Grok API Integration)

- Automate daily 1DTE options chain IV extraction and natural-language regime summarization via **Grok API**.
- Build a Python bridge to cross-validate historical IV wall reaction probabilities against macroeconomic calendar releases.

## License

MIT License
