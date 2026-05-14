# Stock Market Predictor
 
A machine learning project that predicts daily SPY (S&P 500 ETF) price direction and backtests a trading strategy against a buy-and-hold benchmark.
 
---
 
 
## Results

| Metric | ML Strategy | Buy and Hold |
|---|---|---|
| Final Return | ~12-16x | ~10-13x |
| Sharpe Ratio | ~0.88-0.91 | ~0.56-0.59 |
| Max Drawdown | ~-14.6% | ~-55.2% |

> Results vary slightly between runs as yfinance pulls live SPY data each time the notebook is executed. The ML strategy consistently outperforms buy-and-hold across all runs on every metric.
 
The ML strategy outperforms buy-and-hold on all three metrics, generating higher returns with significantly lower drawdown and better risk-adjusted performance.
 
---
 
## How It Works
 
The model predicts whether SPY will close higher the next day (Target = 1) or not (Target = 0). During backtesting, when the model predicts 1 the strategy is "in the market" and earns that day's return. When it predicts 0 the strategy sits in cash. A 15% stop-loss exits to cash during sustained drawdowns to protect against large losses.
 
### Models Used
- **XGBoost** — gradient boosted classifier, used for the final strategy
- **Random Forest** — trained and evaluated for comparison
### Backtesting Method
Walk-forward validation — the model is trained only on historical data at each step and tested on the next 250 trading days (~1 year). This prevents lookahead bias and simulates real trading conditions.
 
---
 
## Features
 
### Technical Indicators
- RSI (Relative Strength Index) — identifies overbought/oversold conditions
- MACD and MACD Signal — detects momentum shifts
- Volatility (5-day and 20-day rolling standard deviation)
- Momentum (5-day and 20-day price ratios)
- Volume change — detects institutional buying/selling pressure
- Normalized price levels (Close, Open, High, Low) — z-score normalized over a 252-day rolling window to remove the upward price trend that breaks models on retraining
### Macro Features (via FRED API)
- Federal Funds Rate and month-over-month change
- CPI (inflation) and month-over-month change
- Unemployment Rate and month-over-month change
---
 
## Project Structure
 
```
StockMarketPredictor/
├── StockMarketPredictor.ipynb   # Main notebook
├── requirements.txt             # Python dependencies
├── config.env                   # API keys — not included in repo
├── spy_data.csv                 # Downloaded SPY data — not included in repo
└── README.md
```
 
---
 
## Setup
 
### 1. Clone the repository
 
```bash
git clone https://github.com/yourusername/StockMarketPredictor.git
cd StockMarketPredictor
```
 
### 2. Install dependencies
 
```bash
pip install -r requirements.txt
```
 
### 3. Get API keys
 
This project uses two external APIs:
 
- **FRED API** (free) — https://fred.stlouisfed.org/docs/api/api_key.html
- **NewsAPI** (free tier available) — https://newsapi.org
### 4. Create a `config.env` file
 
Create a file called `config.env` in the project root with your API keys:
 
```
FRED_API_KEY=your_fred_key_here
NEWS_API_KEY=your_news_key_here
```
 
This file is excluded from the repository — never commit your API keys.
 
### 5. Run the notebook
 
Open `StockMarketPredictor.ipynb` in Jupyter or VS Code and run all cells top to bottom. On the first run, SPY data will be downloaded and saved to `spy_data.csv`. Subsequent runs will load from the CSV for consistency.
 
---
 
## Requirements
 
```
yfinance
fredapi
pandas
numpy
scikit-learn
xgboost
ta
python-dotenv
matplotlib
newsapi-python
textblob
```
 
Install all at once:
 
```bash
pip install -r requirements.txt
```
 
---
 
## Key Design Decisions
 
**Why normalized prices instead of raw prices?**
SPY has risen from ~$30 in 1990 to ~$600 today. Using raw price levels as features means the model sees a completely different input scale each time it retrains, making it unable to learn anything transferable across time. Z-score normalization using a 252-day rolling window makes price levels comparable across different periods.
 
**Why walk-forward backtesting?**
A standard train/test split would allow the model to be trained on data from 2020 and tested on data from 2010 — the future leaking into the past. Walk-forward validation ensures the model only ever trains on data that would have been available at that point in time, making the backtest a realistic simulation of live trading.
 
**Why a stop-loss?**
Without a stop-loss the strategy has a max drawdown of -43.6%. The 15% stop-loss exits to cash during sustained losing streaks, reducing max drawdown to -14.7% while still capturing most of the upside. This is the single biggest driver of the strategy outperforming buy-and-hold on risk-adjusted metrics.
 
---
 
## Limitations
 
- Transaction costs and slippage are not modelled — real-world returns would be lower
- The model is retrained on historical SPY data only and may not generalize to different market regimes
- Past performance does not guarantee future results
---
 
## License
 
This project is for educational research + personal reasons and nothing in this repository constitutes financial advice.
 