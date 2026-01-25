# Troubleshooting Guide

Common issues and solutions for wspr-ha-bridge.

## Connection Issues

### No Data from WSPR.live

**Symptoms:**
- Log shows "Failed to fetch from WSPR.live"
- No spots appearing in Home Assistant
- Timeout errors

**Solutions:**

1. **Check WSPR.live availability:**
   ```bash
   curl "http://db1.wspr.live/?query=SELECT%20count()%20FROM%20rx%20LIMIT%201%20FORMAT%20JSON"
   ```
   Expected: JSON response with count

2. **Check your callsign has activity:**
   ```bash
   curl "http://db1.wspr.live/?query=SELECT%20count()%20FROM%20rx%20WHERE%20tx_sign='YOUR_CALL'%20AND%20time%20%3E%20now()%20-%20INTERVAL%2024%20HOUR%20FORMAT%20JSON"
   ```
   If count is 0, your station hasn't been heard recently.

3. **Verify network connectivity:**
   ```bash
   # From inside container
   docker exec wspr-ha-bridge ping db1.wspr.live
   ```

4. **Check for rate limiting:**
   WSPR.live allows 20 requests/minute. The bridge uses ~0.4/min, so this shouldn't trigger. If it does, increase `POLL_INTERVAL_SECONDS`.

### MQTT Connection Failed

**Symptoms:**
- "Connection refused" errors
- "Authentication failed" messages
- Sensors not appearing in Home Assistant

**Solutions:**

1. **Verify broker is accessible:**
   ```bash
   mosquitto_pub -h YOUR_BROKER -p 1883 -u USER -P PASS -t test -m "hello"
   ```

2. **Check credentials:**
   - Ensure `HA_MQTT_USER` and `HA_MQTT_PASS` match your broker config
   - Try without authentication if broker allows anonymous

3. **Check port:**
   - Default: 1883 (unencrypted)
   - TLS: 8883 (if configured)

4. **Container networking:**
   ```bash
   # If broker is on host
   docker run --network host ...
   # Or use host.docker.internal
   HA_MQTT_BROKER=host.docker.internal
   ```

## No Spots Appearing

### Check Your Activity

WSPR spots only appear if your station is actively transmitting or receiving.

**RX mode (default):** You must be transmitting WSPR for others to hear you.
- Verify WSJT-X is in WSPR mode and transmitting
- Check your power output
- Confirm antenna is connected

**TX mode:** You must be receiving WSPR and uploading to WSPRnet.
- Verify WSJT-X is decoding and uploading spots
- Check audio levels from receiver
- Confirm internet upload is enabled

### Callsign Format

Ensure `MY_CALLSIGN` matches exactly what you use on air:
- Case insensitive (N6IMY = n6imy)
- Include portable indicators if used (/P, /M)
- Check for typos

### Time Window

The bridge queries the last 5 minutes by default. New spots take 2-3 minutes to appear in WSPR.live after transmission.

## Sensors Not Appearing in Home Assistant

### MQTT Discovery

1. **Check discovery prefix:**
   ```bash
   mosquitto_sub -h BROKER -u USER -P PASS -t "homeassistant/sensor/#" -v
   ```
   You should see config messages for wspr sensors.

2. **Verify Home Assistant MQTT integration:**
   - Settings > Devices & Services > MQTT
   - Check "Enable discovery" is on
   - Discovery prefix matches `HA_DISCOVERY_PREFIX` (default: "homeassistant")

3. **Restart discovery:**
   ```bash
   # Restart the bridge to republish discovery
   docker compose restart wspr-ha-bridge
   ```

### Entity Naming

Default sensor pattern: `sensor.wspr_stats_rx_[metric]_[callsign]`

Check Developer Tools > States and search for "wspr" to find actual entity IDs.

## Duplicate Spots

### Expected Behavior

HTTP polling may return the same spots multiple times. The bridge deduplicates based on:
- Timestamp
- TX callsign
- RX callsign

Default dedup window: 10 minutes (`DEDUP_WINDOW_SECONDS`)

### If Duplicates Persist

1. Check for clock skew between container and host
2. Increase `DEDUP_WINDOW_SECONDS` to 900 (15 min)
3. Enable `DEBUG_MODE` to see dedup decisions

## Performance Issues

### High CPU Usage

1. **Reduce poll frequency:**
   ```yaml
   POLL_INTERVAL_SECONDS: 300  # 5 minutes instead of 2.5
   ```

2. **Limit spot history:**
   ```yaml
   MAX_SPOT_HISTORY: 1000  # Reduce from 5000
   ```

### High Memory Usage

The bridge maintains:
- Spot history (configurable, default 5000)
- Deduplication cache (auto-expires)
- Statistics accumulators

To reduce memory:
1. Lower `MAX_SPOT_HISTORY`
2. Reduce `DEDUP_WINDOW_SECONDS`
3. Reduce `STATS_INTERVAL_WINDOW_SECONDS`

## Debug Mode

Enable detailed logging:

```yaml
# docker-compose.yaml or .env
DEBUG_MODE: "true"
```

Debug output includes:
- Query details
- Spot processing steps
- MQTT publish confirmations
- Deduplication decisions

## Log Analysis

### Docker Logs

```bash
# Follow live logs
docker compose logs -f wspr-ha-bridge

# Last 100 lines
docker compose logs --tail 100 wspr-ha-bridge

# Since timestamp
docker compose logs --since "2024-01-01T12:00:00" wspr-ha-bridge
```

### Common Log Messages

| Message | Meaning | Action |
|---------|---------|--------|
| `INFO: Fetched X spots` | Normal operation | None |
| `WARNING: WSPR.live timeout` | Network issue | Check connectivity |
| `WARNING: Duplicate spot` | Dedup working | None, expected |
| `ERROR: Failed to fetch` | Query failed | Check WSPR.live status |
| `ERROR: MQTT publish failed` | Broker issue | Check MQTT config |

## Getting Help

1. **Check existing issues:** [GitHub Issues](https://github.com/pentafive/wspr-ha-bridge/issues)

2. **Provide details:**
   - Bridge version (`SCRIPT_VERSION` in logs)
   - Docker/Python environment
   - Relevant log excerpts
   - Configuration (redact credentials)

3. **WSPR.live status:** Check [wspr.rocks](https://wkr2.wspr.rocks) for server monitoring

4. **Community:**
   - WSPR groups on groups.io
   - Amateur radio subreddits
   - Home Assistant forums
