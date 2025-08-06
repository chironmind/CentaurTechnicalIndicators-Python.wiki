# 📝 API Reference Index

Browse the PyTechnicalIndicators API by category:

- [Candle Indicators](API-Candle-Indicators.md)
- [Chart Trends](API-Chart-Trends.md)
- [Correlation Indicators](API-Correlation-Indicators.md)
- [Momentum Indicators](API-Momentum-Indicators.md)
- [Moving Average](API-Moving-Average.md)
- [Other Indicators](API-Other-Indicators.md)
- [Standard Indicators](API-Standard-Indicators.md)
- [Strength & Volume Indicators](API-Strength-Volume-Indicators.md)
- [Trend Indicators](API-Trend-Indicators.md)
- [Volatility Indicators](API-Volatility-Indicators.md)

---

## 🧩 Shared Types & Conventions

Many indicator functions use shared model types and enums as string arguments.

### Constant Model Types

Accepted strings:
- `"simple"`, `"ma"`, `"simple_moving_average"`
- `"smoothed"`, `"sma"`, `"smoothed_moving_average"`
- `"exponential"`, `"ema"`, `"exponential_moving_average"`
- `"median"`, `"smm"`, `"simple_moving_median"`
- `"mode"`, `"simple_moving_mode"`

### Deviation Models

Accepted strings:
- `"standard"`, `"std"`, `"standard_deviation"`
- `"mean"`, `"mean_absolute_deviation"`
- `"median"`, `"median_absolute_deviation"`
- `"mode"`, `"mode_absolute_deviation"`
- `"ulcer"`, `"ulcer_index"`

### Moving Average Types

Accepted strings:
- `"simple"`
- `"smoothed"`
- `"exponential"`

### Position Types

Accepted strings:
- `"long"`
- `"short"`

**Error Handling:**  
If you pass an invalid string, the API raises a Python `ValueError` with a list of valid options.

---

## 📦 Package Structure

PyTechnicalIndicators is organized into indicator categories and modules:

```python
import pytechnicalindicators

pytechnicalindicators.candle_indicators
pytechnicalindicators.chart_trends
pytechnicalindicators.correlation_indicators
pytechnicalindicators.momentum_indicators
pytechnicalindicators.moving_average
pytechnicalindicators.other_indicators
pytechnicalindicators.standard_indicators
pytechnicalindicators.strength_indicators
pytechnicalindicators.trend_indicators
pytechnicalindicators.volatility_indicators
```

Each submodule contains indicator functions, often organized into:
- `single` (single value for latest data slice)
- `bulk` (vectorized/moving window results)

**Example usage:**
```python
from pytechnicalindicators.candle_indicators.bulk import supertrend
result = supertrend(high, low, close, "simple_moving_average", 3.0, 14)
```

---

Quick links:
- [Indicators List](Indicators-List.md)
- [Quick Start Guide](Quick-Start.md)
