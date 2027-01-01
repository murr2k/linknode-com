# Linknode Energy Monitor - Theory of Operation

> **Document Version:** 2.1
> **Last Updated:** 2026-10-03
> **Author:** Murray Kopit

## Executive Summary

The Linknode Energy Monitor tracks real-time household power consumption from an Eagle-200 smart meter gateway. A Raspberry Pi on the home network reads the meter over the Eagle's local API and posts each reading to a small Flask ingest service on Fly.io, which stores it in SQLite on a Fly volume. The public site is a static page served by a Cloudflare Worker; it shows a live gauge, a power trend chart and cost estimates, calling the ingest service's API directly.

The stack was consolidated on 2026-09-27. SQLite inside the ingest service replaced InfluxDB, a native uPlot chart on the site replaced the Grafana dashboard, and a Cloudflare Worker replaced the nginx site on Fly. Three of the four Fly apps (`linknode-web`, `linknode-grafana`, `linknode-influxdb`) were destroyed; InfluxDB history before 2026-08-27 was intentionally discarded.

**Live Endpoints:**
| Service | URL |
|---------|-----|
| Main Website | https://linknode.com |
| Energy Dashboard | https://linknode.com/#energy-dashboard (`energy.linknode.com` redirects here) |
| Eagle Monitor API | https://linknode-eagle-monitor.fly.dev/api/stats |
| Dashboard API | https://linknode-eagle-monitor.fly.dev/api/dashboard?range=24h |
| Health Check | https://linknode-eagle-monitor.fly.dev/health |
| Site Preview | https://linknode-web.murr2k.workers.dev |

---

## System Architecture Overview

```mermaid
graph TB
    subgraph "Home Network"
        SM["Smart Meter<br/>Utility Grid"] -->|ZigBee| E200["Eagle-200<br/>Gateway"]
        E200 -->|"Local API (LAN)"| PI["Raspberry Pi<br/>eagle-bypass.service"]
    end

    subgraph "Fly.io (iad)"
        EM["Eagle Monitor<br/>Python/Flask"] -->|"read and write"| DB[("SQLite<br/>eagle_data volume")]
    end

    subgraph "Cloudflare Edge"
        WEB["Worker linknode-web<br/>static assets"]
        RR["Redirect rule<br/>energy.linknode.com"]
    end

    subgraph "Client Layer"
        USER["User Browser"]
    end

    PI -->|"XML POST<br/>Basic Auth"| EM
    USER -->|HTTPS| WEB
    USER -->|"stats, dashboard, SSE"| EM
    RR -.->|301| WEB
```

---

## Component Details

### 1. Eagle-200 Smart Meter Gateway

The Rainforest Eagle-200 is a ZigBee-to-IP gateway paired with the utility smart meter. Rainforest removed the Eagle's own cloud uploader (at our request, to cut load on the failing device), so it no longer pushes data anywhere. The Raspberry Pi reads it over the local API instead. See `docs/eagle-200-hardware-notes.md` for the hardware fault.

**Specifications:**
- Communication: ZigBee (to meter) + WiFi/Ethernet (to network)
- Interface used: local API (`/cgi-bin/post_manager`), HTTP Basic auth with the Cloud ID and Install Code
- Native report rate: ~8-10 seconds; the Pi reads it about every 33 seconds
- Data Format: XML

**Message Types Supported** (by the ingest service):
| Message Type | Data Provided |
|--------------|---------------|
| `InstantaneousDemand` | Current power draw (watts) |
| `CurrentSummationDelivered` | Cumulative energy (kWh), plus export (kWh) |
| `PriceCluster` | Utility pricing per kWh |
| `NetworkInfo` | ZigBee link strength |
| `MessageCluster` | Utility text messages |
| `TimeCluster`, `BlockPriceDetail`, `DeviceInfo` | Metadata, acknowledged but not stored |
| `BypassStatus` | Pi uploader reliability heartbeat (not Eagle telemetry) |

The Pi sends the first three every cycle and `BypassStatus` every 15 minutes. `NetworkInfo` and `MessageCluster` arrived only through the old Rainforest cloud path.

---

### 2. Raspberry Pi Bypass Uploader

**Location:** `scripts/eagle_bypass.py` (install and operation: `deploy/README.md`)
**Technology:** Python 3, standard library only
**Deployment:** systemd `eagle-bypass.service` on a Raspberry Pi on the home LAN, the only host that can reach the Eagle (Fly cannot)

Each cycle (a 30 s wait plus the per-cycle work, about 33 s in total) the Pi:

1. Queries the Eagle's local API (`device_list`, `device_query`).
2. Builds three Rainforest-style XML messages (`InstantaneousDemand`, `CurrentSummationDelivered`, `PriceCluster`) tagged with the Control radio MAC (`...ef69`).
3. POSTs them to `https://linknode-eagle-monitor.fly.dev/eagle` with HTTP Basic auth.

Each demand and summation reading is timestamped with the meter's `LastContact` time, not the Pi's clock. (The price message always carries the Pi's clock, and so does a reading whose `LastContact` is missing or not a number. A reading whose `LastContact` is more than a year from the ingest service's clock, a zero one included, is stored at its arrival time: see [ALERTING.md](ALERTING.md).) A reading re-sent with an unchanged `LastContact` lands on an existing (field, timestamp) key and overwrites it instead of adding a row, so `reads_24h` counts only reads with a new timestamp. That the Eagle leaves `LastContact` unchanged whenever its data is stale is assumed, not captured on the device.

Always-on is the default mode: the Pi is the sole uploader and ships every cycle. `--failover` restores the older hot-standby behaviour if the Eagle ever uploads on its own again. Live counters are in `/run/eagle-bypass/stats.json` and `--report` prints an uptime and outage report.

**Thermostat uploader** (`scripts/t5_upload.py`, systemd `t5-upload.service`). The same Pi logs the Honeywell T5 thermostat over HomeKit with the `t5-runtime` logger, which belongs to the `1344-network` repo: one CSV row per change of state (`start`, `change`, `heartbeat`, `lost`, `resume`, `stop`, with the call for heat or cooling, the mode, the room temperature and the setpoint) and the time of its last good read. The uploader reads those two files every 20 s and POSTs new rows as JSON to `/thermostat` with the same Basic auth; with nothing new it still posts the last-read time once a minute. It keeps no state on the Pi: each reply names the newest row the service holds, and rows after that are the ones to send. The logger reaches the thermostat over the Pi's Wi-Fi link to the Deco network (NetworkManager profile `deco-iot`, never the default route). NetworkManager can give up on that link for good after a failed reconnect, as it did on 2026-12-13 (12 days unlogged), so `deco-iot-reconnect.timer`, also from `1344-network`, re-activates it every 5 minutes while it is down.

---

### 3. Eagle Monitor Service (Backend API)

**Location:** `fly/eagle-monitor/app.py` (with `store.py`, `dashboard.py`, `monitor_data_staleness.py`)
**Technology:** Python 3.11, Flask, APScheduler, SQLite (`sqlite3` standard library)
**Deployment:** Fly.io app `linknode-eagle-monitor` (linknode-eagle-monitor.fly.dev), one shared-cpu-1x 256 MB machine in `iad`

```mermaid
flowchart LR
    subgraph Eagle Monitor Service
        direction TB
        A["POST /eagle"] --> B{Parse XML}
        B -->|Valid| C[Extract Fields]
        C --> D[Upsert into SQLite]
        D --> S[Broadcast to SSE clients]
        B -->|Invalid| E[Return 400]

        F["GET /api/stats"] --> G[Query SQLite]
        G --> H["Min/Max/Avg, reads, billing"]
        H --> I[Return JSON]

        P["GET /api/dashboard"] --> Q["Series and panel math<br/>15 s cache"]

        J["GET /health"] --> K["SELECT 1"]
        K --> L["200 or 503"]
    end
```

**API Endpoints:**

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/eagle` | POST | Basic Auth | Receive XML from the Pi (readings and the `BypassStatus` heartbeat) |
| `/thermostat` | POST | Basic Auth | Receive thermostat rows from the Pi as JSON; rows already held are ignored |
| `/api/stats` | GET | API Key (optional, unset) | Current power, 24h min/max/avg and cost, `reads_24h`, `bypass_status`, `monitor_stats`, billing period with BC Hydro tiered cost (`?hours=1` to `720`) |
| `/api/dashboard` | GET | API Key (optional, unset) | Chart series and panel values for `?range=` `1h`, `6h`, `24h`, `7d` or `30d` (15 s cache) |
| `/api/heating` | GET | API Key (optional, unset) | Thermostat state, 31 days of run time and temperatures, gas bill so far and its forecast (30 s cache) |
| `/api/stream` | GET | None | Server-Sent Events: each new power reading as it is stored |
| `/health` | GET | None | `{status, db_ok, uptime_seconds}`; 503 if the database is unavailable. Fly's service check |
| `/health/data` | GET | None | Telemetry freshness by the age of the newest power reading: 200 `fresh`; 503 `stale`, `no_data` or `unavailable` |
| `/api/security/stats` | GET | Admin API Key | Security monitoring stats (`ADMIN_API_KEY` is unset, so this returns 403) |
| `/` | GET | None | Service information |

**Dashboard API (`/api/dashboard`):**

| Range | Series | Site refresh |
|-------|--------|--------------|
| `1h` | Raw points | 15 s |
| `6h` | 1-minute means | 15 s |
| `24h` | 2-minute means | 15 s |
| `7d` | 15-minute means | 60 s |
| `30d` | 1-hour means | 60 s |

Alongside the series it returns min/average/max power over the range, energy consumed (trapezoidal integral of `power_w` in Wh, gaps bridged), the latest meter reading (kWh, within 5 minutes), the rate (the configured BC Hydro Step 1 rate, `TIER1_RATE`), cost per hour (current power x rate) and estimated cost (energy x rate x 1.1). The price the Eagle itself reports is returned separately as `meter_price_per_kwh`: it is not updated when BC Hydro changes rates, so it is never used for costs. The series carries null markers across gaps longer than three buckets (three minutes for raw points), so outages show as breaks in the chart. This reproduces the panels and math of the retired Grafana dashboard.

**Data Processing Flow:**

```mermaid
sequenceDiagram
    participant P as Pi Uploader
    participant M as Eagle Monitor
    participant D as SQLite
    participant B as Browsers via SSE

    P->>M: POST /eagle (XML)
    Note over M: Authenticate (Basic Auth)
    Note over M: Rate limit check
    M->>M: Parse XML
    M->>M: Extract power_w, energy_kwh, price
    M->>D: Upsert (field, ts_ms)
    D-->>M: Commit
    M->>B: power_w event
    M-->>P: 200 OK
```

`BypassStatus` heartbeats are handled out of band: they are saved to `meta.bypass_status` (restored on restart) and never touch the readings or the freshness clock, so they cannot mask an outage. Messages from the ignored HAN radio (`...ef68`) and messages with no storable fields are acknowledged without a write.

**Security Features:**
- HTTP Basic Authentication for the ingest endpoint (`EAGLE_USERNAME` / `EAGLE_PASSWORD`)
- Optional API key for the read endpoints; not configured, so they are public and read-only
- Rate limiting: 60 requests/minute per peer address and username, applied only after authentication passes (in practice the Pi on `/eagle`); a missing or wrong password gets 401 and is not limited
- CORS restricted to specific origins (see [Security Model](#security-model)); the SSE stream sends `Access-Control-Allow-Origin: *`
- Security headers (HSTS, X-Frame-Options, etc.)
- Rate-limit violations are logged per peer address (flagged after 10 in an hour; the flag blocks nothing); failed logins are not counted and show only as 401 lines in the access log

---

#### Heating and the gas bill

`/api/heating` is built from three things the service holds:

| Source | Held as | From |
|--------|---------|------|
| Thermostat event log | Table `thermostat_events`, one row per change | The Pi, through `/thermostat` |
| Outdoor temperature | Field `outdoor_temp_c`, hourly | Open-Meteo's forecast API, fetched every 30 minutes for a point in White Rock (`weather.py`); the first fetch takes 35 days, and a failed one is tried again after 3 minutes |
| Gas rates and the usage model | Constants in `gas.py` | The FortisBC bills |

**Run time** (`thermostat.py`). A row's state holds until the next row, and the last row's until the logger's last read. Time the logger was not watching (after a `lost` or `stop` row, before a `start` row, past the last read) is unobserved: it is never counted as idle or as running, and a day with none observed has no figures. Days are local (Vancouver) days. A run is one cycle however many rows it spans, counted on the day it began. The state is the thermostat's call for heat, not proof the burner lit.

**Gas** (`gas.py`). FortisBC reads the meter once a month, so there is nothing to ingest. Usage is modelled as

```
GJ = base load x days  +  furnace rate x hours of heating
```

The base load (0.046 GJ/day) is the gas water heater and the range: what the four summer bills of 2026 show with the furnace off. It is held constant, though a water heater burns more in winter. The furnace rate is `FURNACE_INPUT_BTUH`, the gas burned per hour of call for heat: 44,000 BTU/h in `fly.toml`, measured by the meter between the Oct 30 and Dec 2, 2026 reads against the 152 hours of call logged in between. While it is unset 60,000 BTU/h is assumed and the payload says so (`gas.model.furnace_assumed`). Time in the period that was not logged is not counted as no heating: it gets the hours of heating its day's outdoor temperature calls for, at the forecast's hours per degree-day (`gas.unobserved_heating`; a day with no outdoor readings takes a normal year's). `usage.heating_h` is the hours logged and `usage.estimated_h` the hours put in for the rest; `usage.gj` and the bill include both. Before 2026-12-25 such time counted as no heating, which left the December 2026 bill so far about $56 low after the Pi's link to the thermostat was down for 12 days. The bill is built line by line (basic charge, delivery, storage and transport, cost of gas, municipal operating fee, clean energy levy, GST) and reproduces the bills of June to December 2026 (the cost of gas line leaves out a 3% renewable share, rounded to 0.1 GJ as the bill does). The period runs from the day after one meter read to the next: read dates from the bills go in `GAS_READ_DATES`, and without one a period starts on the 1st. **Gas forecast** (`gas.forecast`, `gas_trend` in `app.py`). Unlike electricity's, it is not fitted to the bill so far, so it stands from the first hour of a period. The period's GJ is the use so far plus, for the time left, the base load and the furnace's expected run time in a normal year's weather. The run time follows degree-days: each day, `heating_hours_per_degree_day` hours for every degree its mean outdoor temperature falls below `balance_point_c` (12.5 C). The slope is refitted to the whole days of the last 31 that were logged, once 7 of them were cold (`model.fit_days`); until then it is 0.921, fitted to the 64 whole days logged from Oct 11 to Dec 31, 2026. The balance point was chosen so that the April to October 2026 bills fit. The normals (`gas.NORMALS`) are each month's mean degree-days per day from the 2011 to 2025 temperatures at the same point (Open-Meteo's historical API, `scripts/gas_normals.py`), interpolated between mid-months. The forecast's standard deviation combines the weather's year-to-year spread over the days left, the daily scatter of the run time and the uncertainty of the two rates, plus the scatter and slope uncertainty of any hours estimated so far; `trend.projected_min` and `projected_max` are the 80% range, never below the use logged so far plus the base load still to come. The page draws the trendline from the bill now to the forecast (`slope_per_day` is the spend rate expected from here on) and the range as a fan from the bill now (`trend.band`).

**The gas meter.** Until 2027-02-01 it is a temperature-compensated Sensus R-275 diaphragm meter whose index counts hundreds of cubic feet: too coarse to time anything but weeks, since one count is 2% of even a cold month's gas. On that day FortisBC's Gas AMI Project replaces it with a Sensus Sonix IQ, radio on ([data sheet GDS-10007-07](Sonix-IQ-Data-Sheet-GDS-10007-07.pdf)). It is an ultrasonic meter with no moving parts, accurate to 1% from 10 CFH up (the furnace and the water heater each draw several times that) and blind below 0.25 CFH. As FortisBC configures it, the LCD alternates every 4 to 5 seconds between the reading (hundreds of cubic feet, with digits down to 0.1 ft3) and the live flow in ft3/h ([FortisBC's sheet for gas fitters](https://files.technicalsafetybc.ca/v3/assets/bltdec2ded849740f4d/blt95f6ae1eaa73d058/668f0f5542bfac02f386d1c4/FortisBC_Advanced_Gas_Meter_infosheet.pdf)). At the old meter's bill factor a metered ft3 is about 1,250 BTU, so the flow shown while only the furnace burns measures its input directly. It logs hourly data for 90 days and, on a FlexNet V2 network, can send those logs to the utility; FortisBC says more detailed usage information for customers will come later, and none is offered yet. When it is, the model's two rates can be fitted to metered gas instead of monthly bills. The Pi cannot listen in: FlexNet V2 traffic is encrypted (AES-CCM-256). The meter's pulse output is the utility's, on a meter with tamper detection, so it is not ours to wire to.

### 4. SQLite Store (Time-Series Database)

**Location:** `fly/eagle-monitor/store.py`
**Technology:** SQLite, WAL mode
**Deployment:** `/data/energy.db` on Fly volume `eagle_data` (1 GB, encrypted, daily snapshots kept 14 days)

**Configuration:**
| Parameter | Value |
|-----------|-------|
| Path | `/data/energy.db` (`DB_PATH`) |
| Journal | WAL, `synchronous=NORMAL` |
| Connections | Short-lived, one per operation; writes serialized by a lock; 1.5 s busy timeout (under the 2 s health-check timeout) |
| Retention | 5 years (`RETENTION_DAYS=1825`), enforced by a daily prune job |
| History | 30 days backfilled from InfluxDB (from 2026-08-27 23:50 UTC), live since 2026-09-26 23:50:02 UTC |

**Data Schema:**

```
readings(field_id INTEGER, ts_ms INTEGER, value REAL)
  PRIMARY KEY (field_id, ts_ms) WITHOUT ROWID
  field_id 1  power_w               Current power in watts
  field_id 2  energy_delivered_kwh  Cumulative energy consumed
  field_id 3  energy_received_kwh   Energy exported
  field_id 4  price_per_kwh         Utility pricing

text_readings(field TEXT, ts_ms INTEGER, value TEXT)
  PRIMARY KEY (field, ts_ms) WITHOUT ROWID
  link_strength, message_text

meta(key TEXT PRIMARY KEY, value TEXT)
  created_ms          When this store went live
  bypass_status       Last Pi heartbeat (restored on restart)
  watchdog_last_seen  Pi watchdog's last /health/data request, saved at most every 10 minutes (restored on restart)
  watchdog_alert      State of the watchdog-silent message (restored on restart)
```

Writes are upserts: writing the same (field, ts) again overwrites the value. The InfluxDB tags (`device_mac`, `meter_mac`, `message_type`) are gone, since each field comes from exactly one message type and the second radio is filtered at ingest.

**Sample Queries:**

```sql
-- Current power
SELECT ts_ms, value FROM readings
WHERE field_id = 1 ORDER BY ts_ms DESC LIMIT 1;

-- 24h average
SELECT AVG(value) FROM readings
WHERE field_id = 1 AND ts_ms >= (strftime('%s', 'now') - 86400) * 1000;
```

For ad-hoc queries on the machine, open the file read-only (`file:/data/energy.db?mode=ro`) with Python's `sqlite3` module.

---

### 5. Web Frontend

**Location:** `web/` (`wrangler.jsonc`, `public/`)
**Technology:** Vanilla JavaScript, HTML5/CSS3, uPlot 1.6.32 (vendored at `web/public/vendor/uplot-1.6.32/`)
**Deployment:** Cloudflare Worker `linknode-web` serving static assets only (no Worker code), routes `linknode.com/*` and `www.linknode.com/*`

```mermaid
flowchart TB
    subgraph Web Frontend
        direction TB
        HTML["index.html"] --> |Contains| JS[JavaScript]
        JS --> |"fetch /api/stats"| API[Eagle Monitor API]
        JS --> |"fetch /api/dashboard"| API
        JS --> |"EventSource /api/stream"| API
        JS --> |health check| HC[Service Status]

        HTML --> |uPlot| CHART[Power Consumption Trends]

        CFW["Cloudflare Worker<br/>static assets"] --> |serves| HTML
        HDR["_headers"] --> |security| SEC["CSP / HSTS / Headers"]
    end
```

**Frontend Features:**

1. **Live Power Display**
   - Hand-coded SVG gauge, updated from the `/api/stream` SSE feed as each reading arrives
   - `/api/stats` polled every 30 seconds (every 5 seconds if SSE fails after 5 reconnects)
   - Gauge zones scaled to the 24h min-max band
   - Data staleness detection (>2 minutes = stale)

2. **24-Hour Statistics**
   - Minimum, Maximum, Average power
   - Estimated cost from average power and the configured BC Hydro Step 1 rate

3. **Power Consumption Trends** (`#energy-dashboard`)
   - uPlot chart and 8 stat tiles from `/api/dashboard`, range picker 1h/6h/24h/7d/30d
   - Polling pauses while the tab is hidden
   - Tile colours use the thresholds of the retired Grafana stat panels (below)

   **Heating** (`#heating`) and **Gas Bill Forecast** (`#gas-forecast`), both from `/api/heating`, refreshed every minute
   - Two charts on one day axis: hours the furnace (and the air conditioner) ran each day as bars, and under them the outdoor temperature (daily mean inside a band from low to high) with the mean room temperature. Days the thermostat was not logged have no bar
   - Tiles: what the system is doing now, room, setpoint and outdoor temperature, heating and cycles today, heating yesterday and over 7 days
   - The gas forecast is the electricity forecast's chart drawn from the gas figures: bill so far, trendline, range band

4. **Service Status Indicators**
   - Eagle Monitor: `/health` reachable
   - Database: `db_ok` from `/health`
   - Meter Reads: `reads_24h` received vs expected
   - Active Viewers, Sample Interval (the Pi's measured cycle), Data Uptime and device health (from the Pi heartbeat)

**Stat Tile Thresholds:**

| Tile | Green below | Yellow from | Orange/Red from |
|------|-------------|-------------|-----------------|
| Min Power | 500 W | 500 W | 1000 W (orange) |
| Average Power | 2000 W | 2000 W | 3000 W (orange) |
| Peak Power | 3000 W | 3000 W | 5000 W (red) |
| Energy Consumed | 5 kWh | 5 kWh | 10 kWh (orange) |
| Meter Reading | 50,000 kWh | 50,000 kWh | 100,000 kWh (orange) |
| Rate | $0.15/kWh | $0.15/kWh | $0.25/kWh (red) |
| Cost/Hour | $0.25 | $0.25 | $0.50 (red) |
| Estimated Cost | $5 | $5 | $10 (orange) |

**Cloudflare Security and Delivery:**
- Security headers from `web/public/_headers`: CSP (`default-src 'self'`, `connect-src` adds only `https://linknode-eagle-monitor.fly.dev`, `frame-src 'none'`, `object-src 'none'`), HSTS, X-Frame-Options, nosniff, Referrer-Policy, Permissions-Policy
- Unknown paths return `404.html`; `/vendor/*` is cached as immutable; `build-info.json` (written by CI) is `no-store`
- Rocket Loader is off for the zone (it conflicts with the CSP)
- Cloudflare's zone-level WebMCP feature injects `/.webmcp/bridge.js` into proxied HTML; it is same-origin, so the CSP allows it
- Cloudflare Web Analytics is on for the zone in automatic mode: Cloudflare injects its beacon script (`https://static.cloudflareinsights.com/beacon.min.js`) into the page for browsers, and `script-src` lists that host so it can run. It reports to `/cdn-cgi/rum` on this domain, which `connect-src 'self'` covers. It is the only third-party script the page loads
- The foot of the page lists the site's traffic over 30 days: every request Cloudflare received for the zone (mostly bots) and the page loads its Web Analytics counted. The page cannot hold a token, so the ingest service fetches both hourly with the `CLOUDFLARE_ANALYTICS` secret (`site_traffic.py`) and publishes the summary as `site_traffic` in `/api/stats`
- `linknode.com` and `www.linknode.com` are proxied DNS records (placeholder `AAAA 100::`) intercepted by the Worker routes
- `energy.linknode.com` is a Cloudflare redirect rule: 301 to `https://linknode.com/#energy-dashboard`

---

## Data Flow Diagrams

### Complete Request Flow

```mermaid
sequenceDiagram
    participant SM as Smart Meter
    participant E200 as Eagle-200
    participant PI as Pi Uploader
    participant EM as Eagle Monitor
    participant DB as SQLite
    participant CF as Cloudflare Worker
    participant USER as User Browser

    Note over SM,E200: ZigBee Communication
    SM->>E200: Power readings (every 8-10s)

    Note over USER,CF: User Session
    USER->>CF: Load Page
    CF-->>USER: HTML + JS + uPlot
    USER->>EM: Open /api/stream (SSE)

    loop About every 33 seconds
        PI->>E200: Local API query (LAN)
        E200-->>PI: Meter data
        PI->>EM: XML Data (Basic Auth)
        EM->>DB: Upsert readings
        EM-->>USER: SSE power_w event
    end

    loop Every 30 seconds
        USER->>EM: GET /api/stats
        EM->>DB: SQL Query
        DB-->>EM: Results
        EM-->>USER: JSON Response
        USER->>USER: Update Display
    end

    loop Every 15 or 60 seconds
        USER->>EM: GET /api/dashboard
        EM-->>USER: Series and panel values
        USER->>USER: Redraw chart and tiles
    end
```

### Authentication Flow

```mermaid
flowchart TB
    subgraph "Ingest Auth"
        E1["Pi POST /eagle"] --> A1{Basic Auth<br/>Configured?}
        A1 -->|Yes| A2{Credentials<br/>Valid?}
        A1 -->|No| A3[Allow - Log Warning]
        A2 -->|Yes| A6{Rate Limit<br/>OK?}
        A2 -->|No| A5[401 Unauthorized]
        A6 -->|Yes| A4[Process Request]
        A6 -->|No| A7[429 Too Many Requests]
    end

    subgraph "API Auth"
        E2[Client Request] --> B1{API Key<br/>Configured?}
        B1 -->|Yes| B2{Key Valid?}
        B1 -->|"No (production)"| B3[Allow]
        B2 -->|Yes| B4{Rate Limit<br/>OK?}
        B2 -->|No| B5[401 Invalid Key]
        B4 -->|Yes| B6[Process Request]
        B4 -->|No| B7[429 Too Many Requests]
    end
```

---

## Deployment Architecture

```mermaid
graph TB
    subgraph "Fly.io"
        subgraph "Ashburn (iad)"
            EM["linknode-eagle-monitor<br/>Flask, one machine"]
        end
    end

    subgraph "Persistent Storage"
        V1["eagle_data<br/>Volume, 1 GB"]
    end

    EM --> V1

    subgraph "Cloudflare"
        WEB["Worker linknode-web<br/>static assets"]
        RR["Redirect rule<br/>energy.linknode.com"]
    end

    PI["Raspberry Pi<br/>home LAN"] -->|HTTPS| EM
    USER["Browser"] --> WEB
    USER --> EM
    RR -.->|301| WEB
```

**Resource Allocation:**

| Service | Platform | CPUs | Memory | Storage | Cost |
|---------|----------|------|--------|---------|------|
| Eagle Monitor | Fly.io (`iad`) | 1 shared | 256 MB | Volume (eagle_data, 1 GB) | ~$1.94 machine + $0.15 volume per month |
| Web (static site) | Cloudflare Workers | n/a | n/a | Static assets | Free tier |
| Bypass uploader | Raspberry Pi, home LAN | n/a | n/a | SD card | n/a |

Total hosting is about $2.09/month (`iad` has no regional markup; the same machine in `ord` cost $2.43).

**One machine only.** The database lives on the machine's volume, so a second machine would get its own separate database. Never scale `linknode-eagle-monitor` past one machine.

---

## Security Model

```mermaid
flowchart LR
    subgraph "External Access"
        USER[Users]
        PI[Pi Uploader]
        ATTACKER[Attackers]
    end

    subgraph "Security Layers"
        CF["Cloudflare<br/>Edge TLS"]
        CSP["Content Security<br/>Policy"]
        FLY["Fly Proxy<br/>TLS"]
        AUTH["Basic Auth<br/>ingest only"]
        RL["Rate Limiting<br/>60 req/min"]
    end

    subgraph "Protected Services"
        WEB[Static Site]
        API[Eagle Monitor API]
        DB[(SQLite)]
    end

    USER --> CF --> CSP --> WEB
    USER -->|"read-only API"| FLY
    PI --> FLY --> AUTH --> RL --> API --> DB
    ATTACKER -.->|"401"| AUTH
```

**Security Controls:**

| Layer | Control | Configuration |
|-------|---------|---------------|
| Network | Cloudflare | TLS termination and DDoS protection for linknode.com |
| Network | Fly.io proxy | TLS for linknode-eagle-monitor.fly.dev |
| Application | Rate Limiting | 60 req/min per peer address and username, after authentication only; failed logins are not limited |
| Application | CORS | Allow-list: linknode.com, www.linknode.com, `linknode-web` workers.dev hosts, local preview on port 8771 (plus the retired `linknode-web.fly.dev`) |
| Application | CSP | `web/public/_headers`: `connect-src` limited to self and the API, `frame-src 'none'` |
| Authentication | Basic Auth | Ingest endpoint `/eagle` |
| Authentication | API Key | Read endpoints (optional; unset, so public read-only) |
| Data | Fly volume | Encrypted at rest, daily snapshots kept 14 days |

---

## Monitoring & Observability

### Health Check Flow

```mermaid
sequenceDiagram
    participant FLY as Fly.io
    participant EM as Eagle Monitor
    participant DB as SQLite

    loop Every 10 seconds
        FLY->>EM: GET /health
        EM->>DB: SELECT 1
        DB-->>EM: OK
        EM-->>FLY: 200 {status: healthy, db_ok: true}
    end

    loop Every 15 seconds
        FLY->>EM: TCP check on port 5000
    end
```

A failed database check returns 503 with `db_ok: false`. See `docs/HEALTH_CHECKS.md`.

### Data Staleness Detection

The web frontend implements staleness detection to alert users when data stops flowing:

```
Data Age < 60s    → "Live"
Data Age 60-120s  → "Xm ago"
Data Age > 120s   → stale: gauge greyed, age shown ("Xm ago", "Xh Xm ago", "Xd Xh ago"), 24h stats show "--"
No timestamp      → "No data"
```

Data age here is the time since the last stored POST, not the age of the reading. While the Eagle keeps answering with a frozen reading, the gauge goes on saying "Live". Once that reading is over 30 minutes old `/health/data` reports stale and the alarm fires, but only if its timestamp is frozen too, that is, if the Eagle's `LastContact` stays at the last real contact. That is assumed, not captured on the device. If the timestamps keep advancing, the alarm's frozen-register rule reports it instead, about 2 hours in (see [ALERTING.md](ALERTING.md)).

### Outage Alerting

The full account, with diagrams, is in [ALERTING.md](ALERTING.md).

The ingest service runs two APScheduler jobs: a data-freshness check every 5 minutes and a retention prune once a day. The freshness check marks the feed unhealthy when the newest power reading in the store is older than `STALE_THRESHOLD_MINUTES` (30, set in `fly.toml`; the code's default is 5), when it is zero or missing, or when the meter's kWh register has not changed in 2 hours although readings keep arriving. It goes by the reading's own time, which the Pi takes from the Eagle's last contact with the meter, not by when a POST last arrived: the case it is built for is the Eagle answering after it has lost the meter, with the Pi re-posting the same reading under the same timestamp. The register rule does not trust timestamps at all, so it catches a frozen reading that arrives stamped as new. The check alerts on state transitions, so one continuous outage gets one siren from it:

- **healthy to unhealthy:** Slack (`SLACK_WEBHOOK_URL`), once, plus a Pushover emergency siren (priority 2, repeats every 60 s until acknowledged, at most 50 times). If Pushover does not accept the siren it is sent again on every run until it does; a 4xx reply holds it off for 24 hours
- **while unhealthy:** a normal-priority Pushover reminder 24 hours after each accepted message
- **unhealthy to healthy:** Slack only

The state is saved to `/data/monitor_state.json` on the volume (the file is created at the first transition), so a restart neither repeats a siren that got through nor drops one that did not.

The ingest service notes when the Pi watchdog last asked `/health/data` (by its User-Agent), and the same job sends a normal-priority message if it has been silent for 6 hours while readings keep arriving. It also sends one when the thermostat has gone unlogged for 24 hours while readings keep arriving (`ThermostatLiveness`), a reminder each week while that lasts, and one when it is logged again.

`GET /health/data` exposes the freshness half of that signal: 200 while the newest reading is fresh, 503 once it is stale. `/health` stays Fly's service check (process up, store answering). While it fails Fly stops routing requests to the machine and does not restart it, so wiring freshness into it would cut off the uploads whenever the feed went stale.

The ingest service cannot report its own death, so the Pi runs the other half: `scripts/linknode_watchdog.py`, a systemd timer every 2 minutes (`deploy/linknode-watchdog.*`). It checks that `/health/data` answers, that linknode.com serves the dashboard, and that `/api/stats` answers with the CORS header the page needs and a `current_power` value, and sends its own Pushover siren after three consecutive failures. It also treats a reading more than 24 hours old as a failure (`WATCH_BACKSTOP_SECS`), so a telemetry outage that is still open a day later, with the Pi online, gets a second siren from the watchdog. Its state is kept in RAM, so a full or read-only SD card cannot stop it counting. Each watcher covers the other's main blind spot. What still goes unreported, a watchdog that calls but cannot alert among it, is listed in ALERTING.md.

---

## File Structure Reference

```
linknode-com/
├── fly/
│   ├── eagle-monitor/                # Ingest + API service (the only Fly app)
│   │   ├── app.py                    # Flask routes, auth, SSE, scheduler
│   │   ├── store.py                  # SQLite time-series store
│   │   ├── dashboard.py              # /api/dashboard series and panel math
│   │   ├── thermostat.py             # Run time and state from the thermostat's event log
│   │   ├── gas.py                    # FortisBC bill and the gas usage model
│   │   ├── weather.py                # Outdoor temperature from Open-Meteo
│   │   ├── monitor_data_staleness.py # Slack/Pushover outage alerting
│   │   ├── security_monitor.py       # Security tracking
│   │   ├── test_*.py                 # Unit tests (run by deploy-fly.yml)
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── fly.toml
│   ├── README.md
│   └── SECRETS_SETUP.md
│
├── web/                              # Site (Cloudflare Worker, static assets)
│   ├── wrangler.jsonc                # Worker name, routes, assets config
│   └── public/
│       ├── index.html                # Frontend (HTML/CSS/JS)
│       ├── _headers                  # CSP and security headers
│       ├── 404.html
│       └── vendor/uplot-1.6.32/      # Vendored chart library
│
├── scripts/eagle_bypass.py           # Pi uploader (meter readings)
├── scripts/t5_upload.py              # Pi uploader (thermostat log)
├── deploy/                           # Pi systemd unit and env example
├── docs/                             # Documentation
│   ├── THEORY_OF_OPERATION.md        # This document
│   ├── HEALTH_CHECKS.md
│   ├── REGRESSION_TESTING.md
│   ├── WORKFLOW_NOTIFICATIONS.md
│   └── archive/                      # Retired systems (Grafana, InfluxDB, Kubernetes)
│
├── run.cmd                           # Local site preview (wrangler dev, port 8771)
└── .github/workflows/                # CI/CD pipelines
```

---

## Operational Procedures

### Deployment

Pushing to `main` is a production deploy:

- `fly/eagle-monitor/**` triggers `.github/workflows/deploy-fly.yml`: runs the unit tests, captures the current image, deploys (with retries) and checks `/health`. If `flyctl deploy` fails on the last of its three attempts it redeploys the captured image. The capture was broken until 2026-10-03, and the rollback step itself has never run. It restores the image only (the failed commit's `fly.toml` is applied with it), and a deploy that succeeds and then fails the `/health` check is not rolled back.
- `web/**` triggers `.github/workflows/deploy-web.yml`: writes `build-info.json`, deploys with Wrangler, and verifies the preview URL.

```bash
# Unit tests
python -m unittest discover -s fly/eagle-monitor -p "test_*.py"

# Ingest service (manual)
cd fly/eagle-monitor
flyctl deploy --remote-only

# Site (manual, needs wrangler login)
npx wrangler deploy --config web/wrangler.jsonc

# Local site preview on http://127.0.0.1:8771 (live production data)
run.cmd
```

### Secrets Management

```bash
# Ingest Basic auth; must match EAGLE_UPLOAD_PASSWORD in /etc/eagle-bypass.env on the Pi
flyctl secrets set EAGLE_PASSWORD=<password> -a linknode-eagle-monitor

# Outage alerting
flyctl secrets set SLACK_WEBHOOK_URL=<url> -a linknode-eagle-monitor
flyctl secrets set PUSHOVER_API_TOKEN=<token> PUSHOVER_USER_KEY=<key> -a linknode-eagle-monitor
```

GitHub Actions secrets: `FLY_API_TOKEN` (Fly deploy), `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` (site deploy). `INFLUXDB_TOKEN` and `GRAFANA_ADMIN_PASSWORD` are retired. See `fly/SECRETS_SETUP.md`.

### Troubleshooting

| Symptom | Check | Resolution |
|---------|-------|------------|
| Gauge shows stale or "No data" | Pi: `journalctl -u eagle-bypass`, `/run/eagle-bypass/stats.json`; `fly logs -a linknode-eagle-monitor` | The Eagle not answering its local API is expected flapping; a 401 on upload means the Pi and Fly passwords differ |
| Chart and tiles show "--" | `/api/dashboard?range=24h` | A 503 means the store is unavailable or Fly has stopped routing to the machine: see the next row |
| `/health` returns 503 (`db_ok: false`), or every API request gets an error from Fly's proxy or no answer | `fly checks list -a linknode-eagle-monitor`, `fly logs -a linknode-eagle-monitor` (SQLite errors) | While `/health` fails Fly routes nothing to the machine and does not restart it: fix the store, then `fly machine restart <machine-id> -a linknode-eagle-monitor` (the id is in `fly status`) |
| History suddenly empty on a healthy service | Fly logs (`/data is not a mounted volume`) | The machine started without its volume: confirm `eagle_data` is attached (`fly volumes list -a linknode-eagle-monitor`) and redeploy |
| A siren or a Slack alert arrived | [ALERTING.md](ALERTING.md), "When an alert arrives" | Read the alert's text first, then check `/health/data`, which answers for the feed only |
| Site loads but no data, CSP errors in console | `connect-src` in `web/public/_headers` | The API host must be listed; keep Rocket Loader off |
| CORS errors | `CORS(...)` origins in `fly/eagle-monitor/app.py` | Add the calling origin |
| History differs between requests | `fly status -a linknode-eagle-monitor` | More than one machine is running; scale back to one |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-01-14 | Initial document creation |
| 2.0 | 2026-09-27 | SQLite replaces InfluxDB, native chart replaces Grafana, Cloudflare Worker replaces nginx on Fly; Pi uploader and alerting documented |
| 2.1 | 2026-10-03 | Pi watchdog and `/health/data` documented (2026-10-02); outage alerting, troubleshooting, rate-limit and rollback statements corrected against the code and the live system; alerting retuned and extended (30-minute threshold, siren retry and daily reminder, frozen-register rule, watchdog-silent message, 24-hour backstop) |

---

## References

- [Eagle-200 Documentation](https://rainforestautomation.com/support/eagle-200/)
- [Sensus Sonix IQ data sheet GDS-10007-07](Sonix-IQ-Data-Sheet-GDS-10007-07.pdf), the gas meter from 2027-02-01 (source: [Xylem](https://amp.xylem.com/m/6da4983696053a2/original/Data-Sheets-NA-Data-Sheets-Sonix-IQ-Data-Sheet.pdf), linked from FortisBC's advanced gas meters page)
- [SQLite Documentation](https://www.sqlite.org/docs.html)
- [uPlot](https://github.com/leeoniya/uPlot)
- [Cloudflare Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/)
- [Fly.io Documentation](https://fly.io/docs/)
