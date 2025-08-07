![PyTechnicalIndicators Banner](https://raw.githubusercontent.com/chironmind/PyTechnicalIndicators/main/assets/pytechnicalindicators_banner.png)

[![PyPI Version](https://img.shields.io/pypi/v/pytechnicalindicators.svg)](https://pypi.org/project/pytechnicalindicators/)
[![Docs](https://img.shields.io/badge/docs-available-brightgreen.svg)](https://github.com/chironmind/PyTechnicalIndicators/wiki)
[![CI](https://github.com/chironmind/PyTechnicalIndicators/actions/workflows/python-package.yml/badge.svg)](https://github.com/chironmind/PyTechnicalIndicators/actions)
[![License](https://img.shields.io/github/license/chironmind/PyTechnicalIndicators)](LICENSE-MIT)
[![PyPI Downloads](https://img.shields.io/pypi/dm/pytechnicalindicators.svg)](https://pypi.org/project/pytechnicalindicators/)

# 🐍 Welcome to PyTechnicalIndicators Wiki

**The comprehensive documentation for PyTechnicalIndicators** — your Python gateway to fast technical analysis powered by Rust! 🦀🐍📈

## What is PyTechnicalIndicators?

PyTechnicalIndicators is a high-performance Python package that brings the battle-tested speed of RustTI to Python developers. Whether you're a quantitative analyst, trader, or financial data scientist, this library provides robust, fast technical indicators perfect for:

- **Algorithmic Trading** - Build trading strategies with microsecond-level performance
- **Financial Analysis** - Analyze market trends and patterns with precision
- **Research & Backtesting** - Test hypotheses on historical data efficiently
- **Real-time Applications** - Process live market data without performance bottlenecks

## Quick Navigation

### Getting Started
- **[Installation Guide](Installation)** - Set up PyTechnicalIndicators
- **[Quick Start Tutorial](Quick-Start)** - Your first indicators

### Core Documentation
- **[Complete Indicators List](Indicators-List)** - Browse all 60+ available indicators
- **[API Reference](API-Reference)** - Detailed function documentation

### Advanced Topics
- **[Tutorials](https://github.com/chironmind/PyTechnicalIndicators_Tutorials)** - Details of wha's here
- **[How-To Guides](https://github.com/chironmind/PyTechnicalIndicators-How-To-guides)** - Details of what's here
- **[Benchmarks](https://github.com/chironmind/PyTechnicalIndicators-Benchmarks)** - See how fast PyTechnicalIndicators can run

### Community & Development
- **[Contributing Guide](https://github.com/chironmind/PyTechnicalIndicators/blob/main/CONTRIBUTING.md)** - Help improve the project
- **[Release Notes](https://github.com/chironmind/PyTechnicalIndicators/blob/main/CHANGELOG.md)** - What's new in each version

## Why Choose PyTechnicalIndicators?

| Feature | Benefit |
|---------|---------|
| **🚀 Rust-Powered Performance** | Microsecond-level execution times |
| **🔧 Highly Configurable** | Customize calculation methods, periods, and models |
| **📊 Comprehensive Coverage** | 60+ indicators across all analysis areas |
| **🐍 Python-Friendly** | Clean, intuitive API designed for Python workflows |
| **🔒 Battle-Tested** | Built on proven RustTI foundation |
| **📈 Production-Ready** | Ready to be Used in live trading systems |

## Quick Example

Get started in seconds with this simple moving average calculation:

```python
from pytechnicalindicators import moving_average as ma

# Sample price data
prices = [100.2, 100.46, 100.53, 100.38, 100.19]

# Calculate simple moving average
ma = ma.single.moving_average(prices, "simple")
print(f"Simple Moving Average: {ma}")
# Output: Simple Moving Average: 100.352

# Want a rolling window? Use bulk functions
rolling_ma = ma.bulk.moving_average(prices, "simple", period=3)
print(f"Rolling MA: {rolling_ma}")
# Output: Rolling MA: [100.396, 100.456, 100.366]
```

## Indicator Categories

PyTechnicalIndicators organizes indicators into logical modules:

### **Trend Analysis**
- Moving Averages (Simple, EMA, Smoothed)
- Aroon Oscillator, Parabolic SAR, TSI
- **[View All Trend Indicators →](Trend-Indicators)**

### **Momentum Indicators**  
- RSI, MACD, Stochastic Oscillator
- Williams %R, ROC, Money Flow Index
- **[View All Momentum Indicators →](Momentum-Indicators)**

### **Volatility Measures**
- Bollinger Bands, ATR, True Range
- Ulcer Index, Volatility System
- **[View All Volatility Indicators →](Volatility-Indicators)**

### **Candle Pattern Analysis**
- Ichimoku Cloud, Donchian Channels
- Keltner Channels, Supertrend
- **[View All Candle Indicators →](Candle-Indicators)**

### **Strength & Volume**
- Accumulation/Distribution, OBV
- PVI, NVI, RVI, Chaikin Oscillator
- **[View All Strength Indicators →](Strength-Indicators)**

## Function Design Patterns

PyTechnicalIndicators uses a consistent, intuitive design:

```python
import pytechnicalindicators as pti

# Single value calculation (entire dataset)
result = pti.indicator_category.single.indicator_name(data, parameters)

# Bulk calculation (rolling windows)
results = pti.indicator_category.bulk.indicator_name(data, parameters, period=N)
```

**Example:**
```python
# RSI for entire period
rsi_single = pti.momentum_indicators.single.relative_strength_index(prices, "simple")  # Returns: 50.0

# RSI rolling over time
rsi_bulk = pti.momentum_indicators.bulk.relative_strength_index(prices, "simple", period=14)  # Returns: [30.0, 28.0, ... 86.0]
```

## Performance Highlights

- **Microsecond Execution**: Most indicators complete in under TBD
- **Memory Efficient**: Rust backend minimizes Python overhead
- **Scalable**: Handles datasets from hundreds to millions of data points
- **Zero Dependencies**: Core calculations require no external libraries

*Detailed benchmarks available in [PyTechnicalIndicators-Benchmarks](https://github.com/chironmind/PyTechnicalIndicators-Benchmarks)*

## Learning Resources

## Community & Support

### Get Help
- 💬 [GitHub Discussions](https://github.com/chironmind/PyTechnicalIndicators/discussions) - Ask questions, share ideas
- 🐛 [Report Issues](https://github.com/chironmind/PyTechnicalIndicators/issues) - Bug reports and feature requests
- 📖 **[FAQ](FAQ)** - Common questions answered

### Contribute
- 🔧 [Contributing Guidelines](https://github.com/chironmind/PyTechnicalIndicators/blob/main/CONTRIBUTING.md) - Help improve the project
- 🎯 [Good First Issues](https://github.com/chironmind/PyTechnicalIndicators/labels/good%20first%20issue) - Start contributing
- 🌟 [Showcase](https://github.com/chironmind/PyTechnicalIndicators/discussions/categories/show-and-tell) - Share your projects

## 🚀 Ready to Get Started?

1. **[Install PyTechnicalIndicators →](Installation)**
2. **[Follow the Quick Start Guide →](Quick-Start)**

---

## More Documentation

This repository is part of a structured documentation suite:

- 📕 **Tutorials:** — [See here](https://github.com/ChironMind/PyTechnicalIndicators_Tutorials)
- 📘 **How-To Guides:** — [See here](https://github.com/ChironMind/PyTechnicalIndicators-How-To-guides)
- ⏱️ **Benchmarks:** — [See here](https://github.com/ChironMind/PyTechnicalIndicators-Benchmarks)
- 📙 **Explanations:** — Coming soon
- 📗 **Reference:** — Here!

---

*Welcome to PyTechnicalIndicators — where Python meets Rust-powered performance for professional technical analysis.*
