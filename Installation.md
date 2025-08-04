# 📦 Installation Guide

Welcome to the PyTechnicalIndicators installation guide! This page will walk you through everything you need to get PyTechnicalIndicators up and running on your system.

## 🚀 Quick Installation

### Using pip (Recommended)

The easiest way to install PyTechnicalIndicators is via pip:

```bash
pip install pytechnicalindicators
```

### Using pip with specific version

```bash
# Install latest stable version
pip install pytechnicalindicators

# Install specific version
pip install pytechnicalindicators==3.0.0

```

### Verify Installation

```python
import pytechnicalindicators as pti
print(pti.__version__)
```

## 🔧 System Requirements

### Minimum Requirements
- **Python**: 3.10+ or higher
- **Operating System**: Windows, macOS, or Linux
- **Architecture**: x86_64 (64-bit)
- **Memory**: 512MB RAM minimum

### Recommended Requirements
- **Python**: 3.10+ for best performance
- **Memory**: 2GB+ RAM for large datasets
- **CPU**: Multi-core processor for bulk operations

### Supported Platforms

| Platform | Architecture | Status |
|----------|--------------|--------|
| Windows  | x86_64       | ✅ Fully Supported |
| macOS    | x86_64       | ✅ Fully Supported |
| macOS    | ARM64 (M1/M2)| ✅ Fully Supported |
| Linux    | x86_64       | ✅ Fully Supported |
| Linux    | ARM64        | ⚠️ Limited Support |

## 🐍 Installation Methods

### Method 1: Standard pip Installation

```bash
# Update pip first (recommended)
python -m pip install --upgrade pip

# Install PyTechnicalIndicators
pip install pytechnicalindicators
```

### Method 2: Virtual Environment (Recommended)

Create an isolated environment for your project:

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install PyTechnicalIndicators
pip install pytechnicalindicators
```

### Method 3: Conda Installation

If you're using Anaconda or Miniconda:

```bash
# Create new conda environment
conda create -n trading-env python=3.9
conda activate trading-env

# Install via pip (PyPI has latest version)
pip install pytechnicalindicators
```

### Method 4: Development Installation

For contributors or those who want the latest development version:

```bash
# Clone the repository
git clone https://github.com/chironmind/PyTechnicalIndicators.git
cd PyTechnicalIndicators

# Install in development mode
pip install -e .

# Or install with development dependencies
pip install -e ".[dev]"
```

## 🔍 Installation Verification

### Basic Verification

```python
import pytechnicalindicators as pti

# Check version
print(f"PyTechnicalIndicators version: {pti.__version__}")

# Test basic functionality
prices = [10, 12, 13, 15, 14]
ma = pti.moving_average.single.moving_average(prices, "simple")
print(f"Moving Average: {ma}")
```

### Comprehensive Test

```python
import pytechnicalindicators as pti

def test_installation():
    """Comprehensive installation test."""
    
    # Sample data
    high = [15, 16, 17, 16, 15]
    low = [10, 11, 12, 11, 10]
    close = [12, 14, 15, 13, 12]
    volume = [1000, 1200, 1100, 1300, 1150]
    
    try:
        # Test on indicator from each category

        # Test candle indicators
        mce = pti.candle_indicators.single.moving_constant_envelopes(close, "simple", 3.0)
        print(f"✅ Moving Constant Envelopes: {mce}")

        # Test chart trends
        overall_trend = pti.chart_trends.overall_trend(close)
        print(f"✅ Overall Trend: {overall_trend}")        
        
        # Test momentum indicators
        rsi = pti.single.relative_strength_index(close, "simple")
        print(f"✅ RSI: {rsi}")

        # Test moving average
        ma = pti.moving_average.single.moving_average(close, "simple")
        print(f"✅ Moving Average: {ma}")
        
        # Test other indicators
        roi = pti.other_indicators.single.return_on_investment(close[0], close[-1], 1000)
        print(f"✅ Return on Investment: {roi}")

        # Test strength indicators
        ad = pti.strength_indicators.single.accumulation_distribution(high[-1], low[-1], close[-1], volume[-1], 0.0)
        print(f"✅ Accumulation Distribution: {ad})

        # Test trend indicators
        tsi = pti.trend_indicators.single.true_strength_index(close, 3 "simple", "simple")
        print(f"✅ True Strength Index: {tsi}")

        # Test volatility indicators
        ulcer = pti.volatility_indicators.single.ulcer_index(close)
        print(f"✅ Ulcer Index: {ulcer}")
        
        print("🎉 All tests passed! Installation successful.")
        return True
        
    except Exception as e:
        print(f"❌ Installation test failed: {e}")
        return False

# Run test
test_installation()
```

## 🛠️ Troubleshooting

### Common Issues

#### Issue 1: ImportError
```
ImportError: No module named 'pytechnicalindicators'
```

**Solutions:**
- Ensure you've activated the correct virtual environment
- Verify installation: `pip list | grep pytechnicalindicators`
- Reinstall: `pip uninstall pytechnicalindicators && pip install pytechnicalindicators`

#### Issue 2: Version Conflicts
```
ERROR: pip's dependency resolver does not currently consider...
```

**Solutions:**
```bash
# Clear pip cache
pip cache purge

# Force reinstall
pip install --force-reinstall pytechnicalindicators

# Use --no-deps if necessary (advanced users)
pip install --no-deps pytechnicalindicators
```

#### Issue 3: Architecture Mismatch
```
ERROR: Could not find a version that satisfies the requirement...
```

**Solutions:**
- Check your Python architecture: `python -c "import platform; print(platform.architecture())"`
- Ensure you're using 64-bit Python
- Try installing from source (see Development Installation)

#### Issue 4: Permission Errors (Linux/macOS)
```
PermissionError: [Errno 13] Permission denied
```

**Solutions:**
```bash
# Install for current user only
pip install --user pytechnicalindicators

# Or use virtual environment (recommended)
python -m venv venv
source venv/bin/activate
pip install pytechnicalindicators
```

## 🔄 Updating PyTechnicalIndicators

### Check Current Version
```python
import pytechnicalindicators as pti
print(f"Current version: {pti.__version__}")
```

### Update to Latest Version
```bash
# Update to latest stable version
pip install --upgrade pytechnicalindicators

# Update to specific version
pip install --upgrade pytechnicalindicators==x.y.z
```

### Check for Updates
```bash
# Show outdated packages
pip list --outdated

# Show package information
pip show pytechnicalindicators
```

## ✅ Next Steps

Now that you have PyTechnicalIndicators installed:

1. **[Follow the Quick Start Guide →](Quick-Start)** - Learn basic usage patterns
2. **[Explore Basic Examples →](Basic-Examples)** - See real-world applications
3. **[Browse the API Reference →](API-Reference)** - Detailed function documentation

## 🆘 Need Help?

If you're still having installation issues:

- 💬 [Ask in GitHub Discussions](https://github.com/chironmind/PyTechnicalIndicators/discussions)
- 🐛 [Report Installation Issues](https://github.com/chironmind/PyTechnicalIndicators/issues)
- 📧 Check our **[FAQ](FAQ)** for common solutions

---

*Installation successful? Ready to dive into technical analysis! 🚀*
