# JUSDC Metrics Tracker

Automated multi-chain metrics tracking for JUSDC token.

## Features

- **Multi-chain support**: Ethereum, Polygon, Base
- **Real-time data**: Fetches from DexScreener APIs
- **Smart validation**: Rejects unreasonable stablecoin prices
- **Automatic fallback**: Uses known values when API data is bad
- **Scheduled updates**: GitHub Actions updates metrics every 4 hours

## Metrics Tracked

- Price USD
- Market Cap
- 24h Volume
- Circulating Supply
- Deviation from $1
- Volume/MCap Ratio
- Holders Count

## Usage

```bash
./scripts/fetch_metrics.sh
