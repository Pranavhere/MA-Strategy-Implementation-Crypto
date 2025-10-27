# MA Strategy Implementation - Cryptocurrency Trading

A robust implementation of the Moving Average (15/45 SMA) Pullback Strategy for cryptocurrency trading, specifically designed for the Bitcoin/USDT pair. This project leverages the Binance API for real-time data and includes a comprehensive backtesting framework.

## Features

- **Real-time Data Integration**
  - Direct connection with Binance API
  - Historical data retrieval for backtesting
  - Real-time price and volume data handling

- **Strategy Implementation**
  - 15 & 45 period Moving Averages for trend identification
  - Dynamic pullback detection to MA15
  - Automated entry/exit signal generation
  - Risk management with fixed dollar risk per trade

- **Backtesting Framework**
  - Complete historical data analysis
  - Performance metrics calculation
  - Risk-adjusted returns analysis
  - Win rate and P&L tracking

- **Visualization & Analytics**
  - Interactive charts using Plotly
  - Price action visualization with MA overlays
  - Equity curve analysis
  - Performance metrics dashboard

## Strategy Overview

The strategy combines trend following with pullback trading:

1. **Trend Identification**
   - Uses 15 & 45 period Moving Averages
   - MA15 > MA45 indicates bullish trend
   - MA15 < MA45 indicates bearish trend

2. **Entry Conditions**
   - Long: Bullish trend + pullback to MA15 + closing above MA15
   - Short: Bearish trend + pullback to MA15 + closing below MA15

3. **Risk Management**
   - Fixed dollar risk per trade
   - Dynamic position sizing
   - Predefined risk/reward ratio of 2.5:1

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Pranavhere/MA-Strategy-Implementation-Crypto.git
   cd MA-Strategy-Implementation-Crypto
   ```

2. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```

3. Configure Binance API:
   - Create a `.env` file in the root directory
   - Add your Binance API credentials:
     ```
     BINANCE_API_KEY=your_api_key
     BINANCE_API_SECRET=your_api_secret
     ```

## Usage

1. Open the Jupyter notebook:
   ```bash
   jupyter notebook Crypto_Strategy.ipynb
   ```

2. Update the configuration variables if needed:
   - Timeframe
   - Trading pair
   - Risk parameters

3. Run the cells sequentially to:
   - Fetch historical data
   - Calculate indicators
   - Execute backtesting
   - View performance metrics

## Performance Metrics

The strategy evaluates performance using:
- Win Rate
- Total P&L
- Sharpe Ratio
- Maximum Drawdown
- Risk-adjusted Returns
- Equity Curve Analysis

## Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Disclaimer

This trading strategy is for educational purposes only. Always perform your own research and risk assessment before trading cryptocurrencies.