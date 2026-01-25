# Home Assistant Dashboard Examples

This guide provides YAML examples for creating WSPR monitoring dashboards in Home Assistant.

## Prerequisites

- wspr-ha-bridge running and connected to your MQTT broker
- Home Assistant with MQTT integration configured
- Sensors auto-discovered (check Developer Tools > States for `sensor.wspr_*`)

## Basic Statistics Card

Display key propagation metrics:

```yaml
type: entities
title: WSPR Statistics
entities:
  - entity: sensor.wspr_stats_rx_total_spots
    name: Total Spots (RX)
  - entity: sensor.wspr_stats_rx_unique_stations
    name: Unique Stations
  - entity: sensor.wspr_stats_rx_unique_countries
    name: Countries Heard
  - entity: sensor.wspr_stats_rx_max_distance_km
    name: Max Distance
  - entity: sensor.wspr_stats_rx_avg_snr
    name: Average SNR
```

## Band Activity Overview

Show spots per band using a glance card:

```yaml
type: glance
title: Band Activity
show_state: true
columns: 4
entities:
  - entity: sensor.wspr_stats_rx_band_40m_spots
    name: 40m
  - entity: sensor.wspr_stats_rx_band_30m_spots
    name: 30m
  - entity: sensor.wspr_stats_rx_band_20m_spots
    name: 20m
  - entity: sensor.wspr_stats_rx_band_17m_spots
    name: 17m
  - entity: sensor.wspr_stats_rx_band_15m_spots
    name: 15m
  - entity: sensor.wspr_stats_rx_band_12m_spots
    name: 12m
  - entity: sensor.wspr_stats_rx_band_10m_spots
    name: 10m
  - entity: sensor.wspr_stats_rx_band_6m_spots
    name: 6m
```

## Latest Spot Card

Display the most recent spot details:

```yaml
type: markdown
title: Latest WSPR Spot
content: |
  **Station:** {{ state_attr('sensor.wspr_latest_spot', 'callsign') }}
  **Country:** {{ state_attr('sensor.wspr_latest_spot', 'country') }}
  **Band:** {{ state_attr('sensor.wspr_latest_spot', 'band') }}
  **SNR:** {{ state_attr('sensor.wspr_latest_spot', 'snr') }} dB
  **Distance:** {{ state_attr('sensor.wspr_latest_spot', 'distance') }} km
  **Power:** {{ state_attr('sensor.wspr_latest_spot', 'power') }} dBm
  **Time:** {{ state_attr('sensor.wspr_latest_spot', 'timestamp') }}
```

## SNR History Graph

Track signal quality over time:

```yaml
type: history-graph
title: SNR Trends (24h)
hours_to_show: 24
entities:
  - entity: sensor.wspr_stats_rx_avg_snr
    name: Average SNR
  - entity: sensor.wspr_stats_rx_max_snr
    name: Max SNR
  - entity: sensor.wspr_stats_rx_min_snr
    name: Min SNR
```

## Distance Statistics

Monitor propagation distance metrics:

```yaml
type: statistics-graph
title: Distance Statistics
period: day
entities:
  - entity: sensor.wspr_stats_rx_max_distance_km
  - entity: sensor.wspr_stats_rx_avg_distance_km
stat_types:
  - max
  - mean
  - min
```

## Spot Rate Gauge

Visual indicator of activity level:

```yaml
type: gauge
entity: sensor.wspr_stats_rx_spots_per_hour
name: Spots per Hour
min: 0
max: 60
severity:
  green: 20
  yellow: 10
  red: 0
```

## Continental Breakdown

Spots by continent (if tracking globally):

```yaml
type: entity-filter
entities:
  - sensor.wspr_stats_rx_continent_eu
  - sensor.wspr_stats_rx_continent_na
  - sensor.wspr_stats_rx_continent_sa
  - sensor.wspr_stats_rx_continent_as
  - sensor.wspr_stats_rx_continent_oc
  - sensor.wspr_stats_rx_continent_af
state_filter:
  - operator: ">"
    value: 0
```

## Complete Dashboard View

Full dashboard combining multiple elements:

```yaml
title: WSPR Monitor
views:
  - title: Overview
    path: wspr-overview
    cards:
      - type: vertical-stack
        cards:
          - type: markdown
            content: |
              # WSPR Propagation Monitor
              Monitoring **{{ states('sensor.wspr_stats_rx_total_spots') }}** spots
              from **{{ states('sensor.wspr_stats_rx_unique_stations') }}** stations

          - type: horizontal-stack
            cards:
              - type: gauge
                entity: sensor.wspr_stats_rx_max_distance_km
                name: Max Distance
                min: 0
                max: 20000
                unit: km
              - type: gauge
                entity: sensor.wspr_stats_rx_avg_snr
                name: Avg SNR
                min: -30
                max: 10
                unit: dB

          - type: entities
            title: Latest Activity
            entities:
              - entity: sensor.wspr_latest_spot
                name: Last Spot
              - entity: sensor.wspr_stats_rx_last_update
                name: Last Update

      - type: history-graph
        title: 24-Hour Trends
        hours_to_show: 24
        entities:
          - sensor.wspr_stats_rx_total_spots
          - sensor.wspr_stats_rx_unique_stations

  - title: Band Analysis
    path: wspr-bands
    cards:
      - type: glance
        title: Current Band Activity
        columns: 4
        entities:
          - sensor.wspr_stats_rx_band_160m_spots
          - sensor.wspr_stats_rx_band_80m_spots
          - sensor.wspr_stats_rx_band_40m_spots
          - sensor.wspr_stats_rx_band_30m_spots
          - sensor.wspr_stats_rx_band_20m_spots
          - sensor.wspr_stats_rx_band_17m_spots
          - sensor.wspr_stats_rx_band_15m_spots
          - sensor.wspr_stats_rx_band_10m_spots

      - type: history-graph
        title: Band Activity Over Time
        hours_to_show: 24
        entities:
          - sensor.wspr_stats_rx_band_40m_spots
          - sensor.wspr_stats_rx_band_20m_spots
          - sensor.wspr_stats_rx_band_15m_spots
```

## Automation Examples

### Notify on DX Spot

```yaml
alias: WSPR DX Alert
trigger:
  - platform: numeric_state
    entity_id: sensor.wspr_stats_rx_max_distance_km
    above: 15000
action:
  - service: notify.mobile_app
    data:
      title: "WSPR DX Alert!"
      message: >
        New DX: {{ state_attr('sensor.wspr_latest_spot', 'callsign') }}
        at {{ states('sensor.wspr_stats_rx_max_distance_km') }} km
```

### Band Opening Alert

```yaml
alias: WSPR Band Opening
trigger:
  - platform: numeric_state
    entity_id: sensor.wspr_stats_rx_band_10m_spots
    above: 5
    for:
      minutes: 10
action:
  - service: notify.mobile_app
    data:
      title: "10m Band Opening!"
      message: "{{ states('sensor.wspr_stats_rx_band_10m_spots') }} spots on 10m"
```

## Tips

1. **Sensor naming:** Actual sensor names depend on your `HA_ENTITY_BASE` and `MY_CALLSIGN` configuration
2. **Check entities:** Use Developer Tools > States to find exact entity IDs
3. **Customize thresholds:** Adjust gauge ranges based on your typical activity levels
4. **Graph periods:** Use shorter periods during contests, longer for trend analysis
