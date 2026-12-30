# 🧠 Alpha Brain — AI-Powered Stock & Crypto Intelligence

\<p align="center">   \<strong>The Intelligence Layer for Financial Markets.\</strong>\<br/>   Analyze. Compare. Detect. Understand. Track. \</p>

\<p align="center">   \<a href="[https://alphabrain.lovable.app](https://alphabrain.lovable.app)">🌐 Live Application\</a> \</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/AI-Market_Intelligence-blueviolet](https://img.shields.io/badge/AI-Market_Intelligence-blueviolet)" alt="AI Market Intelligence"/>
&#x20; \<img src="[https://img.shields.io/badge/Markets-Stocks%20%26%20Crypto-blue](https://img.shields.io/badge/Markets-Stocks%20%26%20Crypto-blue)" alt="Stocks and Crypto"/>
&#x20; \<img src="[https://img.shields.io/badge/Data-Live%20%26%20Validated-success](https://img.shields.io/badge/Data-Live%20%26%20Validated-success)" alt="Market Data"/>
&#x20; \<img src="[https://img.shields.io/badge/License-MIT-green](https://img.shields.io/badge/License-MIT-green)" alt="MIT License"/>
\</p>

---



## 🚀 Overview

**Alpha Brain** is an AI-powered financial intelligence platform designed to analyze stocks and cryptocurrencies using market data, technical indicators, historical behavior, market momentum, and intelligent risk analysis.

It combines the capabilities of a professional trading terminal, market scanner, technical analysis engine, and AI research analyst into one unified application.

Instead of simply displaying prices or generating generic chatbot responses, Alpha Brain evaluates multiple market signals and explains the evidence behind its conclusions.

The platform is designed to help users understand:

- What is happening in the market right now?
- Which assets are showing the strongest momentum?
- Which stocks or cryptocurrencies are approaching breakouts?
- Why is a particular asset moving?
- What are the possible bullish, neutral, and bearish scenarios?
- How did previous AI signals perform?

**Alpha Brain turns market information into structured financial intelligence.**

## ✨ Core Features

### 📊 1. Live Market Intelligence

Monitor financial markets using integrated market-data providers.

- Stock, ETF, and market index quotes.
- Cryptocurrency prices and trading activity.
- Historical market data and price movement.
- OHLC and candlestick information where supported.
- Volume and volatility monitoring.
- Company and asset information.
- Market news and relevant developments.
- Data-source and timestamp transparency.
- Intelligent caching and request deduplication.
- Provider fallback support where available.

Market data is classified by availability:

- LIVE
- DELAYED
- HISTORICAL
- UNAVAILABLE

Alpha Brain must never represent unavailable or delayed information as verified live data.

### ₿ 2. Cryptocurrency Intelligence

Analyze cryptocurrency markets and discover supported trading pairs dynamically.

Supported data integrations include:

- Crypto.com Exchange public market endpoints.
- DexScreener.
- GeckoTerminal.

Analyze available information including:

- Current price.
- 24-hour performance.
- Trading volume.
- Historical movement.
- Volatility.
- Market momentum.
- Liquidity indicators.
- Trading-pair information.
- Token discovery and verification.

Crypto discovery evaluates available market information and classifies tokens as:

- Verified
- Community
- Unverified
- High-Risk

Missing or conflicting evidence reduces confidence rather than automatically promoting an asset.

### 🧠 3. Alpha Brain AI Engine

The intelligence engine is the central component of the platform.

It evaluates multiple signals instead of relying on a single indicator or generic AI-generated opinion.

Technical analysis includes:

- RSI
- MACD
- EMA
- SMA
- Bollinger Bands
- Moving averages
- Price momentum
- Volume momentum
- Support and resistance
- Short-, medium-, and long-term trends
- Relative strength
- Volatility
- Breakouts and breakdowns
- Pullbacks and reversals
- Historical price behavior
- Market correlation
- News sentiment where available

The AI explains why it reaches a particular conclusion and identifies the signals supporting its analysis.

### 📈 4. Market Direction Detection

Classify market conditions using multiple indicators.

| Classification | Meaning |
|---|---|
| Strong Bullish | Multiple strong positive signals |
| Bullish | Positive overall market structure |
| Neutral | Mixed or insufficient directional evidence |
| Bearish | Negative overall market structure |
| Strong Bearish | Multiple strong negative signals |

Each analysis can include an explainable confidence score from 0–100.

The confidence score represents the strength of available evidence, not a guaranteed probability of future price movement.

### 🎯 5. AI Price Path Analysis

Explore multiple possible market scenarios instead of treating predictions as certainties.

**Bullish Scenario**
- Potential upside conditions.
- Resistance breakout triggers.
- Supporting momentum and volume.
- Target zones.

**Neutral Scenario**
- Consolidation conditions.
- Important trading ranges.
- Key levels to monitor.

**Bearish Scenario**
- Support breakdown triggers.
- Negative momentum.
- Potential downside zones.

Each scenario includes:

- Trigger.
- Supporting evidence.
- Important price levels.
- Invalidating conditions.
- Confidence.
- Risk factors.

### 🛡️ 6. Support & Resistance Detection

Identify important technical price levels using available historical data.

- Historical support.
- Historical resistance.
- Recent highs and lows.
- Breakout and breakdown levels.
- High-volume price areas.
- Moving-average support and resistance.

Display detected levels directly on supported charts and provide explanations when sufficient historical evidence exists.

### ⚡ 7. Breakout Scanner

Identify potential market breakouts using combinations of:

- Price movement through resistance.
- Volume expansion.
- Momentum acceleration.
- Volatility expansion.
- Moving-average confirmation.
- Consolidation patterns.
- Relative strength.

Distinguish between **Potential Breakout** and **Confirmed Breakout**.

Price movement alone is not sufficient to confirm a breakout.

### 🔎 8. AI Opportunity Scanner

Scan supported market assets for unusual market activity.

Detect:

- Increasing momentum.
- Volume expansion.
- Breakout preparation.
- Strong relative strength.
- Trend acceleration.
- Oversold recovery.
- Moving-average crossovers.
- Bearish reversals.
- Unusual volatility.
- Relevant news catalysts.

Rank opportunities using explainable scores derived from available market data.

### 🔄 9. Asset Comparison

Compare multiple stocks and cryptocurrencies through a unified analysis engine.

Examples:

- AAPL vs MSFT vs NVDA.
- BTC vs ETH vs SOL.
- NVDA vs BTC vs ETH.

Comparison metrics include:

- Current price.
- Daily, weekly, and monthly performance.
- Volume.
- Volatility.
- RSI and MACD.
- Momentum.
- Trend strength.
- Relative strength.
- Correlation.
- Valuation metrics where available.
- News sentiment where available.
- AI confidence.

Stock and cryptocurrency market structures are clearly distinguished.

### 📉 10. Professional Chart Intelligence

The platform uses TradingView Lightweight Charts as its primary charting library.

Chart capabilities include:

- Candlestick charts.
- Line charts.
- Area charts.
- Volume.
- EMA and SMA.
- Bollinger Bands.
- RSI and MACD.
- Support and resistance.
- Breakout markers.
- AI-generated levels.

Supported timeframe options depend on the asset and data provider.

Available timeframe targets include:

`1m` · `5m` · `15m` · `1h` · `4h` · `1D` · `1W`

### 📰 11. News Intelligence

Connect market developments with relevant asset information.

Analyze available news for:

- Positive sentiment.
- Negative sentiment.
- Neutral sentiment.
- Potential market impact.
- Related companies and assets.
- Material developments.

News and price movement should be correlated carefully. The system must not claim causation without sufficient evidence.

### 👁️ 12. Global Market Scanner

Explore supported markets using filters such as:

- Biggest gainers.
- Biggest losers.
- Highest volume.
- Unusual volume.
- Strong momentum.
- Weak momentum.
- Breakout candidates.
- Breakdown candidates.
- RSI oversold.
- RSI overbought.
- Bullish trends.
- Bearish trends.
- High volatility.
- Low volatility.

### ⭐ 13. Watchlists & Smart Alerts

Create personalized watchlists and monitor selected assets.

Watchlist information can include:

- Current price.
- Market change.
- Trend classification.
- AI score.
- Volume.
- Alert status.

Smart alerts support conditions such as:

- Price thresholds.
- Breakout detection.
- Momentum changes.
- Trend reversals.
- Volatility changes.

Alert evaluation uses crossing detection and cooldowns to reduce duplicate notifications.

Browser notifications are optional and controlled by the user.

### 🧾 14. AI Market Briefing

Generate a market overview using currently available data.

The briefing is organized into:

- Market Direction.
- Strongest Assets.
- Weakest Assets.
- Breakout Watch.
- Risk Watch.
- News Watch.

Market summaries must include their data timestamps and reflect the actual information available.

### 🧠 15. AI Brain & Historical Context

Maintain structured market intelligence rather than depending exclusively on conversation history.

The intelligence layer can work with:

- Asset history.
- Previous analyses.
- Previous scenarios.
- Indicator states.
- Historical signals.
- Signal outcomes.
- Watchlists.
- Alert history.
- Market regimes.

Historical comparisons must be supported by actual available data. If there is insufficient evidence, the platform should say so.

### 📋 16. Prediction Tracking

Track AI-generated scenarios and evaluate their outcomes.

Record information such as:

- Asset.
- Scenario direction.
- Trigger level.
- Target zone.
- Invalidation level.
- Creation timestamp.
- Subsequent market outcome.

The objective is to measure signal quality through historical results rather than making unaccountable predictions.

### 🧪 17. Backtesting

Provide a foundation for testing strategies against historical market data.

Potential performance measurements include:

- Total trades.
- Winning trades.
- Losing trades.
- Win rate.
- Average return.
- Maximum drawdown.
- Profit factor.
- Sharpe ratio where appropriate.
- Best and worst periods.

Historical backtesting must remain clearly separated from live market activity.

### ⚖️ 18. Risk Intelligence

Market analysis should include risk information, not just directional opinions.

Each supported analysis can present:

- Market direction.
- Confidence score.
- Risk classification.
- Key resistance.
- Key support.
- Invalidation level.
- Supporting evidence.
- Important limitations.

---

## 🏗️ Architecture

Alpha Brain follows a modular architecture that separates market-data collection, validation, analysis, and presentation.

```text
                 MARKET DATA PROVIDERS
                          |
             +------------+------------+
             |            |            |
          Finnhub    Crypto.com    On-chain Data
             |            |        DexScreener
             |            |        GeckoTerminal
             +------------+------------+
                          |
                  DATA COLLECTION
                          |
                  NORMALIZATION
                          |
                  DATA VALIDATION
                          |
                  MARKET INDICATORS
                          |
                 ALPHA BRAIN AI ENGINE
                          |
             +------------+------------+
             |            |            |
          Scoring      Risk Engine   Pattern Detection
             |            |            |
             +------------+------------+
                          |
                 MARKET INTELLIGENCE
                          |
             +------------+------------+
             |            |            |
          Dashboard    Charts       Alerts
             |            |            |
             +------------+------------+
                          |
                    USER EXPERIENCE
```

### Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript |
| Styling | Tailwind CSS |
| Charts | TradingView Lightweight Charts |
| Market Data | Finnhub |
| Crypto Data | Crypto.com Exchange |
| On-chain Discovery | DexScreener, GeckoTerminal |
| AI Integration | Lovable AI Gateway |
| Data Management | In-memory caching |
| User Preferences | Browser local storage |
| Development | Node.js, npm, Vite |
| Platform | Lovable |

## 🔌 Market Data Integrations

### Finnhub

Used for supported stock, ETF, and market index quotes.

Website: https://finnhub.io

Configure the API key server-side using:

`FINNHUB_API_KEY`

### Crypto.com Exchange

Provides public cryptocurrency market tickers and candle data where supported.

Website: https://exchange-docs.crypto.com/

Authenticated endpoints can optionally use API credentials.

### DexScreener

Supports on-chain token discovery and market information.

Website: https://dexscreener.com

### GeckoTerminal

Supports on-chain market and token exploration.

Website: https://www.geckoterminal.com

### Lovable AI Gateway

Powers supported AI Analyst, scanner, and on-chain analysis functionality.

AI functionality depends on the configured integration and its availability.

---

## ⚙️ Installation & Development

### Requirements

- Node.js
- npm
- Git

### Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <REPOSITORY_NAME>
```

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create your local environment file:

```bash
cp .env.example .env.local
```

Configure the required variables:

| Variable | Required | Description |
|---|---|---|
| `FINNHUB_API_KEY` | Yes | Stock, ETF, and index market data |
| `CRYPTO_COM_API_KEY` | Optional | Authenticated Crypto.com access |
| `CRYPTO_COM_API_SECRET` | Optional | Crypto.com API authentication |
| `LOVABLE_API_KEY` | For AI features | Lovable AI Gateway integration |
| `AI_DAILY_BUDGET` | Optional | Global daily AI request limit |
| `AI_PER_IP_HOURLY` | Optional | Per-IP hourly AI request limit |

**Security:** Private credentials must remain server-side. Never expose API keys in frontend code or commit private credentials to GitHub.

### Start Development Server

```bash
npm run dev
```

### Production Build

```bash
npm run build
```

---

## 🚀 Deployment

Alpha Brain can be developed through Lovable and deployed using a supported hosting configuration.

Live application:

https://alphabrain.lovable.app

Lovable editor:

https://lovable.dev/projects/9c0cc3b0-5955-48eb-a0a4-236da4ae23af

For production deployment:

1. Configure the required server-side market-data credentials.
2. Configure the AI integration.
3. Verify market-data provider connectivity.
4. Validate API responses and timestamps.
5. Verify that private credentials are not exposed.
6. Run the production build.
7. Test the application using real market data.

---

## 🔐 Security & Data Reliability

Security and data integrity are essential to financial intelligence.

Alpha Brain is designed to account for:

- Missing market prices.
- Stale data.
- API failures.
- Duplicate candles.
- Invalid timestamps.
- Out-of-order market data.
- Unexpected price movements.
- Missing volume.
- Rate-limit errors.

Unreliable market information must not silently enter the analysis engine.

When data quality is insufficient, the application should communicate:

> Analysis temporarily limited — insufficient reliable market data.

Additional security principles:

- Keep private API credentials server-side.
- Respect provider rate limits and terms.
- Use intelligent caching.
- Deduplicate repeated requests.
- Avoid unnecessary API calls.
- Validate market data before analysis.
- Never fabricate market activity or AI results.

For security reports, see `SECURITY.md`.

---

## 🗺️ Roadmap

The broader product vision includes continued development of:

- [ ] Expanded market-data provider coverage.
- [ ] More comprehensive stock and crypto discovery.
- [ ] Advanced AI pattern recognition.
- [ ] Enhanced market correlation analysis.
- [ ] Advanced support and resistance detection.
- [ ] Expanded news intelligence.
- [ ] Historical prediction tracking.
- [ ] Strategy backtesting.
- [ ] Advanced risk analysis.
- [ ] More comprehensive historical market intelligence.
- [ ] Expanded smart alerts and monitoring.

Roadmap items are development goals and should not be interpreted as confirmation that every feature is currently implemented.

---

## 🤝 Contributing

Contributions are welcome.

If you would like to improve Alpha Brain:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test your implementation.
5. Submit a pull request.

Please read:

- `CONTRIBUTING.md`
- `CODE_OF_CONDUCT.md`

Preserve existing project branding and avoid rewriting published Lovable Git history.

---

## ⚖️ Disclaimer

Alpha Brain is a financial market research and intelligence platform.

Its technical analysis, AI-generated scenarios, scores, and market observations are informational and do not guarantee future performance.

Market data may be delayed, incomplete, or unavailable depending on the provider.

Nothing presented by the platform should be treated as guaranteed investment results or personalized financial advice.

Always independently evaluate financial decisions and associated risks.

---

## 📄 License

Released under the **MIT License**.

See the [`LICENSE`](LICENSE) file for details.

---

<p align="center">
  **ALPHA BRAIN**
  
  *See the signals. Understand the market. Think beyond the price.*
  
  <a href="https://alphabrain.lovable.app">Explore Alpha Brain</a>
</p>
