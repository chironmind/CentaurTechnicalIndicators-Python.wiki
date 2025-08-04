# 🚀 Quick Start Guide

Welcome to PyTechnicalIndicators! This guide will get you calculating technical indicators in just 5 minutes. Let's dive right in!

## 🎯 Your First Indicator

After [installing PyTechnicalIndicators](Installation), let's calculate your first technical indicator:

```python
import pytechnicalindicators as pti

# Sample price data (closing prices)
prices = [100.2, 100.46, 100.53, 100.38, 100.19]

# Calculate Simple Moving Average
ma = pti.moving_average.single.moving_average(prices, "simple")
print(f"Simple Moving Average: {ma}")
```

**Output:**
```
Simple Moving Average: 100.352
```

🎉 **Congratulations!** You've just calculated your first technical indicator with PyTechnicalIndicators!

## 📊 Understanding Function Patterns

PyTechnicalIndicators uses two main function patterns:

### Single vs Bulk Functions

| Function Type | Purpose | Returns | Use Case |
|---------------|---------|---------|----------|
| **Single** | Calculate for entire dataset | Single value | Final result, summary statistics |
| **Bulk** | Calculate rolling windows | List of values | Time series, plotting, analysis |

### Example: RSI (Relative Strength Index)

```python
from pytechnicalindicators import momentum_indicators as mom

# Sample closing prices
close = [44, 44.34, 44.09, 44.15, 43.61, 44.33, 44.83, 45.85, 47.37, 47.20]

# Single RSI calculation (entire period)
rsi_single = mom.single.relative_strength_index(close, "simple")
print(f"RSI (single): {rsi_single}")

# Bulk RSI calculation (rolling 5-period windows)
rsi_bulk = mom.bulk.relative_strength_index(close, "simple", period=5)
print(f"RSI (bulk): {rsi_bulk}")
```

**Output:**
```
RSI (single): 68.42105263157907
RSI (bulk): [33.6134453781512, 49.68152866242022, 44.13793103448269, 58.03108808290162, 100.0, 85.63380281690179]
```

## 🎨 Customizing Indicators

Many indicators offer customization options:

```python
import pytechnicalindicators as pti

close = [44, 44.34, 44.09, 44.15, 43.61, 44.33, 44.83, 45.85, 47.37, 47.20]

# RSI with different constant model types
const_types = ["simple", "exponential", "smoothed", "median", "mode"]
for const_type in const_types:
    rsi = pti.momentum_indicators.single.relative_strength_index(close, const_type)
    print(f"{const_type.title()} RSI: {rsi}")

# Moving Constant Bands with custom constant and deviation models
deviations = ["standard", "mean", "median", "mode", "ulcer"]
for deviation in deviations:
    for const_type in const_types:
        lower_band, cnst_model, upper_band = pti.candle_indicators.single.moving_constant_bands(
            close, constant_model_type=const_type, deviation_model=deviation, deviation_multiplier=2
        )
        print(f"Moving Constant Bands({const_type}, {deviation}): {lower_band, cnst_model, upper_band}")
```

## 🔍 Working with Real Data

Here's how to integrate with common data sources:

### With Pandas DataFrames

```python
import pandas as pd
import pytechnicalindicators as pti

# Load your data (example with CSV)
df = pd.read_csv('stock_data.csv')

# Calculate indicators and add to DataFrame
df['SMA_20'] = pti.moving_average.bulk.moving_average((df['close'].tolist(), "simple", period=20)
df['RSI_14'] = pti.momentum_indicators.bulk.relative_strength_index(df['close'].tolist(), "simple", period=14)

print(df[['close', 'SMA_20', 'RSI_14']].tail())
```

See the [pandas tutorial]() for a full run thourgh in a Jupyter notebook

## ⚡ Performance Tips

### 1. Use Bulk Functions for Time Series
```python
# ✅ Good: Use bulk functions for rolling calculations
rsi_series = pti.momentum_indicators.bulk.relative_strength_index(prices, period=14)

# ❌ Avoid: Multiple single calculations in a loop
# rsi_series = [pti.momentum_indicators.single.relative_strength_index(prices[i:i+window]) for i in range(len(prices))]
```

## 🚀 Next Steps

Now that you've mastered the basics:

1. **[Explore All Indicators →](Indicators-List)** - Browse the complete catalog
!!! Link to tutorials and how to guides repo !!!
2. **[Tutorials →]()** - Walkthrough of common use cases
3. **[How To Guides →]()** - How to tackle the most used features in PyTechnicalIndicators 
4. **[Check API Reference →](API-Reference)** - Detailed function documentation
5. **[Learn Performance Optimization →](Performance-Guide)** - Speed up your analysis

## 💡 Pro Tips

- **Start Simple**: Begin with basic indicators like SMA and RSI
- **Understand Your Data**: Know the difference between OHLC, OHLCV data requirements
- **Test with Sample Data**: Validate your logic with known datasets
- **Use Bulk Functions**: More efficient for time series analysis

## 🆘 Need Help?

- **[FAQ](FAQ)** - Common questions answered
- **[Troubleshooting](Troubleshooting)** - Solutions to common issues
- **[GitHub Discussions](https://github.com/chironmind/PyTechnicalIndicators/discussions)** - Ask the community

---

**Ready to dive deeper? Let's explore specific indicators and advanced techniques!** 📊🚀
