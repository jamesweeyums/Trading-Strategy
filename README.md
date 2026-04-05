# Trading Strategy

A systematic trading strategy machine built on J Bravo's swing trading methodology.

## Overview

This project aims to automate and systematize swing trading strategies based on proven technical analysis principles, including:

- **Moving Average System**: SMA 9, EMA 20, SMA 180 alignment for trend detection
- **GoGo Juice (VWAP)**: VWAP/EMA 20 crossover for momentum confirmation
- **Bravo Kit Integration**: Bravo 9 Count, Bravo Bands, and Purple Nurple reversal signals
- **Risk Management**: 2% rule, trailing stops, and position sizing
- **AI-Assisted Trading**: Automation bots and AI-driven analysis

## Project Structure

```
Trading-Strategy/
  J_Bravo_Complete_Strategy_Playbook.md   # Full strategy playbook
  README.md                                # This file
```

## Key Indicators

| Indicator | Type | Period | Purpose |
|-----------|------|--------|--------|
| SMA 9     | Simple MA | 9 | Primary entry/exit trigger |
| EMA 20    | Exponential MA | 20 | Secondary exit & GoGo Juice |
| SMA 180   | Simple MA | 180 | Long-term trend direction |
| VWAP      | Volume Weighted | Intraday | Momentum confirmation |
| MACD      | Oscillator | - | Trend momentum |
| RSI       | Oscillator | - | Overbought/oversold |

## Entry Rules (Quick Reference)

- Full body candle close above SMA 9 = BUY
- MAs aligned 9 > 20 > 180 (all sloping up) = STRONG BUY
- VWAP crosses above EMA 20 = GoGo LONG

## Exit Rules (Quick Reference)

- Candle closes below SMA 9 = Warning
- Candle closes below EMA 20 = EXIT
- MAs aligned 180 > 20 > 9 (all sloping down) = STRONG SELL

## Coming Soon

- TradingView Pine Script indicators
- Automated trade signals
- Backtesting framework
- AI-powered stock screener
- Risk management calculator

## License

Private - For personal use only.
