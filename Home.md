# wspr-ha-bridge Wiki

Welcome to the wspr-ha-bridge documentation. This bridge connects WSPRnet.org propagation data to Home Assistant via MQTT.

## What is WSPR?

**WSPR** (Weak Signal Propagation Reporter, pronounced "whisper") is a digital radio protocol designed to probe radio propagation paths using low-power transmissions. Unlike other amateur radio modes, WSPR:

- Uses extremely low power (typically 0.5W to 5W)
- Transmits for exactly 110.6 seconds every 2 minutes
- Can be decoded at signal-to-noise ratios as low as -28 dB
- Uses 4-FSK modulation within a ~6 Hz bandwidth

WSPR is ideal for understanding propagation conditions, antenna performance, and ionospheric behavior.

## Architecture Overview

```
                    ┌──────────────────┐
                    │   WSPR.live      │
                    │ (ClickHouse DB)  │
                    │  2.7B+ spots     │
                    └────────┬─────────┘
                             │ HTTP Poll (150s)
                             ▼
                    ┌──────────────────┐
                    │ wspr-ha-bridge   │
                    │  • Polling       │
                    │  • Deduplication │
                    │  • Enrichment    │
                    └────────┬─────────┘
                             │ MQTT
                             ▼
                    ┌──────────────────┐
                    │  Home Assistant  │
                    │  • Sensors       │
                    │  • Dashboards    │
                    │  • Automations   │
                    └──────────────────┘
```

### Key Difference from pskr-ha-bridge

| Aspect | pskr-ha-bridge | wspr-ha-bridge |
|--------|----------------|----------------|
| Data Source | mqtt.pskreporter.info | db1.wspr.live |
| Model | Push (MQTT subscription) | Pull (HTTP polling) |
| Latency | Sub-second | 2-3 minutes |
| Update Cycle | Event-driven | Timer-driven (150s) |
| Deduplication | Not needed | Required |
| Modes | FT8, FT4, CW, etc. | WSPR only |
| Extra Data | — | Power (dBm), drift |

## Quick Links

- **[WSPR Data Guide](WSPR-Data.md)** - Understanding WSPR spot data fields
- **[Dashboard Examples](Dashboard-Examples.md)** - Home Assistant dashboard YAML
- **[Troubleshooting](Troubleshooting.md)** - Common issues and solutions

## External Resources

### Data Sources
- **[wspr.live](https://wspr.live)** - Primary data source, Grafana visualizations
- **[wsprnet.org](https://wsprnet.org)** - Official WSPR network, spot uploads
- **[pskreporter.info](https://pskreporter.info)** - Multi-mode reporting (compare with WSPR)

### Analysis Tools
- **[WSPR Watch](https://apps.apple.com/us/app/wspr-watch/id532487317)** - iOS app with Head2Head comparison
- **[wspr.rocks](https://wspr.rocks)** - Enhanced web visualization
- **[DXplorer](https://dxplorer.net)** - Propagation analysis

### Software
- **[WSPRdaemon](https://www.wsprdaemon.org)** - Multi-channel WSPR decoder
- **[WSJT-X](https://wsjt.sourceforge.io/)** - Original WSPR software by K1JT

## Getting Started

1. Clone the repository
2. Copy `.env.example` to `.env`
3. Configure your callsign and MQTT broker
4. Run with Docker or Python directly

See the main [README](../../README.md) for detailed setup instructions.
