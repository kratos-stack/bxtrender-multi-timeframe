# B-Xtrender Multi-Timeframe

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Pine Script](https://img.shields.io/badge/Pine%20Script-v5-blue.svg)](https://www.tradingview.com/pine-script-docs/)
[![GitHub Issues](https://img.shields.io/github/issues/kratos-stack/b-xtrender-multi-timeframe)](https://github.com/kratos-stack/b-xtrender-multi-timeframe/issues)

An enhanced B-Xtrender indicator with multi-timeframe analysis capabilities for TradingView. Based on the original algorithm by Bharat Jhunjhunwala (IFTA Journal) and TradingView implementation by @Puppytherapy, enhanced with multi-timeframe functionality.

> **Attribution**: Original B-Xtrender algorithm by Bharat Jhunjhunwala, published in IFTA Journal. TradingView implementation by @Puppytherapy: https://www.tradingview.com/script/YHZimEz8-B-Xtrender-Puppytherapy/

## 🚀 Features

- **Multi-Timeframe Analysis**: Analyze B-Xtrender from any timeframe on your current chart
- **Dual Oscillator System**: Short-term and long-term trend analysis
- **T3 Smoothed Signals**: Advanced smoothing for clearer trend identification
- **Visual Reversal Signals**: Automatic detection of trend reversal points
- **Customizable Parameters**: Full control over all calculation periods
- **Pine Script v5**: Latest version with improved performance

## 📊 What is B-Xtrender?

B-Xtrender is a momentum oscillator that combines:
- **Short-term Oscillator**: RSI of EMA difference for quick signals
- **Long-term Trend**: RSI of single EMA for overall direction
- **T3 Smoothing**: Advanced moving average for noise reduction

## 🔧 Installation

1. Copy the code from [`src/b-xtrender-multi-timeframe.pine`](src/b-xtrender-multi-timeframe.pine)
2. Open TradingView Pine Editor
3. Paste the code and click "Add to Chart"
4. Configure timeframe and parameters in settings

## 📖 Documentation

- [📚 User Guide](docs/user-guide.md) - Complete setup and usage instructions
- [�� Trading Strategies](docs/trading-strategies.md) - Proven trading approaches
- [🔬 Technical Details](docs/technical-details.md) - Mathematical formulas and theory

## 🎯 Quick Start

### Basic Setup
1. **Chart Timeframe**: 1H
2. **B-Xtrender Timeframe**: 4H (for trend analysis)
3. **Parameters**: Use defaults initially
4. **Look for**: Divergence between short and long-term signals

### Key Signals
- **Bullish**: Green histogram + upward trending line
- **Bearish**: Red histogram + downward trending line
- **Reversal**: Circle markers on trend line changes
- **Confluence**: Alignment between timeframes

## 📈 Trading Applications

### Trend Following
- Use long-term B-Xtrender for overall direction
- Enter on short-term pullbacks in trend direction

### Reversal Trading  
- Look for divergence between price and B-Xtrender
- Wait for reversal signals (circle markers)

### Multi-Timeframe Confluence
- Higher timeframe for trend bias
- Lower timeframe for precise entries

## ⚙️ Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| Timeframe | Chart | Calculation timeframe |
| Short L1 | 5 | Short EMA period |
| Short L2 | 20 | Long EMA period |
| Short L3 | 15 | RSI period for short oscillator |
| Long L1 | 20 | EMA period for long trend |
| Long L2 | 15 | RSI period for long trend |

## 🔄 Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history.

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## 🙏 Credits

- **Original Algorithm**: Bharat Jhunjhunwala - B-Xtrender algorithm (IFTA Journal)
- **TradingView Implementation**: @Puppytherapy - [Original B-Xtrender script](https://www.tradingview.com/script/YHZimEz8-B-Xtrender-Puppytherapy/)
- **Multi-Timeframe Enhancement**: Enhanced with multi-timeframe analysis capabilities
- **Pine Script Community**: For continuous inspiration and support

## 📞 Support

- 🐛 [Report Issues](https://github.com/kratos-stack/b-xtrender-multi-timeframe/issues)
- 💡 [Request Features](https://github.com/kratos-stack/b-xtrender-multi-timeframe/issues/new?template=feature_request.md)
- 📧 Contact: [Open an issue for support]

## ⭐ Show Your Support

If this indicator helps your trading, please give it a star! ⭐
