# AIxTech Crypto Trading System v179-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class (incl. refined TSI & Coppock proxies, **OBV proxy**, **Williams %R**, **MFI proxy**, **EMA multi-horizon crossover**, **Stochastic RSI proxy**, **ATR proxy**, **ADX proxy**, enhanced volume confirmation, multi-horizon elements, improved entropy anomaly), advanced anomaly detection, and strengthened zero-trust cyber and data security architecture. Research and educational purposes only. Builds on v178 and prior + agent harness patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over v178:

- Refined asset-class strategies with improved adaptive weighting based on regime, volume confirmation, and new volatility/trend strength proxies
- Added Stochastic RSI proxy, ATR proxy, and ADX proxy for better momentum, volatility, and trend strength confluence alongside enhanced TSI/Coppock/OBV/Williams/MFI/EMA
- Stronger volume confirmation, multi-horizon elements, and regime-adaptive thresholds in scoring and anomaly gates
- Enhanced multi-horizon elements and regime detection with ADX influence
- Advanced risk gates with expanded anomaly vetoes (StochRSI extremes, ATR spikes, ADX weakness, MFI extremes, EMA divergence-like, OBV divergence-like, Williams extremes, entropy, TSI/Coppock)
- Strengthened zero-trust security: further expanded secret redaction (additional wallet seeds, exchange APIs, cloud, and token patterns including Cosmos/Polkadot style), improved HMAC-signed Merkle audit logs with export stub and sequence integrity, basic circuit breaker, and OHLC input validation
- Support for asset classes: major, mid_alt, small_alt, large_alt, defi, stable, high_vol, perp, yield, options_proxy, meme, layer1, layer2
- Synthetic data mode by default for CI and safe development (with optional funding proxy for perps)

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
PYTHONPATH=src python -m crypto_trading demo --asset-class defi
PYTHONPATH=src python -m crypto_trading demo --asset-class perp
PYTHONPATH=src python -m crypto_trading demo --asset-class layer2
PYTHONPATH=src python -m crypto_trading demo --asset-class meme
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
