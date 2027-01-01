# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Selectable skins** on the site: a Classic / Scope picker under the page title. Classic is
  the existing look, unchanged. Scope is a bench-instrument look (flat
  panels on a graticule, phosphor green readouts, amber chart trace, monospace type, CRT
  scanlines, edge vignette and phosphor bloom),
  written as an `html[data-skin="scope"]` override block in `web/public/index.html`. The
  choice is kept in `localStorage` (`linknode-skin`) and applied before first paint;
  `?skin=scope` selects it by URL. Colours the script sets (gauge needle, sample interval,
  chart canvas) now come from CSS variables so each skin can define them
- **Notch skin** (`?skin=notch`), a third choice in the picker, borrowing the visual language
  of Bklit UI (bklit.com): neutral near-black on a dot grid, hairline cards, a cyan chart
  ramp, a notched gauge track, hatched call-out boxes and mono numerals. No Bklit code or
  fonts are used; it is a CSS override block like Scope
- **Bill Forecast chart** on the site: the bill so far at each day of the billing cycle, with
  the least-squares trendline through it carried on to the last day and the projected bill
  written where it ends. The slope is the spend rate in $/day. `GET /api/stats`
  `billing_period` gains `trend` (`points`, `slope_per_day`, `intercept`, `projected_total`)
- **Range band on the Bill Forecast chart**: a shaded band around the trendline showing where
  it has pointed over the period, with the lowest and highest projected bill labelled at the
  last day. `trend` gains `estimates` (the line as it stood after each day from day 2 on, and
  now), `projected_min` and `projected_max`. The line through day 1 alone is no longer drawn:
  until two full days are in, the trendline runs from $0 to the bill the previous period
  ended on, when the store holds that whole period
- **Heating and gas** on the site, from the Honeywell T5 thermostat the Pi already logs
  over HomeKit (the `t5-runtime` logger, kept in the private `1344-network` repo):
  - `scripts/t5_upload.py` and `deploy/t5-upload.service`: a second small uploader on the Pi
    that posts the logger's rows to the new `POST /thermostat` (Basic Auth, the same
    credentials as `/eagle`). It keeps no state: each reply says which rows the service holds
  - `thermostat.py`: run time per local day, cycles, room temperature and the current state
    from those rows. Time the logger was not watching is never counted as idle or running
  - `weather.py`: the hourly outdoor temperature from Open-Meteo (keyless), fetched every
    30 minutes and stored as `outdoor_temp_c`
  - `gas.py`: the FortisBC bill, line by line, checked against the June to September 2026
    bills. The house has no gas telemetry, so gas is modelled as a base load (0.046 GJ/day,
    from the summer bills) plus the furnace's input rating for each hour of heating. The
    rating is `FURNACE_INPUT_BTUH` in `fly.toml`. Unset, a 60,000 BTU/h placeholder is used
  - `GET /api/heating`: the thermostat's state, 31 days of run time and temperatures, and
    the gas bill so far with the same trend, estimates and range as the electricity forecast
  - The page gains a **Heating** card (daily run time over the outdoor and room temperature)
    and a **Gas Bill Forecast** card. The Bill Forecast card is now titled Electricity Bill
    Forecast, and a range band under 50 cents wide is no longer labelled
- **Site traffic at the foot of the page**: 30 days of figures from Cloudflare, each with a
  few words on what it counts. All requests to the zone (total, 404s, blocked, page views,
  unique IPs per day, and the top statuses, countries and clients) and the page loads Web
  Analytics counted in real browsers (loads, visits, referrers, countries). The ingest
  service fetches them hourly with the `CLOUDFLARE_ANALYTICS` Fly secret (`site_traffic.py`)
  and publishes them as `site_traffic` in `GET /api/stats`
- Cloudflare Web Analytics can now run: the site's CSP lists
  `https://static.cloudflareinsights.com` in `script-src`. The zone was already injecting
  the beacon and the CSP was blocking it
- `BILLING_READ_DATES` (was `BILLING_NEXT_READ`, which is still read): the meter read dates
  printed on the bills, comma separated. Each ends a period on that day in place of the
  nominal boundary. It holds a list because a single date could not keep both ends of a
  period: the Nov 30, 2026 bill's read (Nov 26) starts the current period on Nov 27 and its
  next read (Jan 27) ends it, 62 days
- The Nov 30, 2026 bill (1,136 kWh over 62 days, $158.55) as a third test of the bill
  calculator; the rates were unchanged. Linknode's own total for that period was $158.18
- The Sep 29, 2026 bill (914 kWh over 59 days, $130.38) as a second test of the bill
  calculator; the rates were unchanged
- `GET /health/data`: telemetry freshness (200 fresh, 503 stale) by the age of the newest
  meter reading. `/health` is unchanged and stays Fly's service check (Fly stops routing to
  the machine while it fails; it does not restart it)
- **Pi watchdog** (`scripts/linknode_watchdog.py`, `deploy/linknode-watchdog.*`): a systemd
  timer on the Pi that sends a Pushover siren when the ingest service, linknode.com or the
  stats API stops answering, covering the outages the ingest service cannot report itself
- **Frozen-register rule** in the outage alarm: the feed is unhealthy when the meter's
  kWh register has not changed in 2 hours although readings keep arriving. It does not
  trust timestamps, so it catches a frozen reading that arrives stamped as new
- **Daily reminder**: while an outage lasts, a normal-priority Pushover message 24 hours
  after each accepted one
- **Watchdog-silent message**: the ingest service notes when the Pi watchdog last asked
  `/health/data` (published as `monitor_stats.watchdog_last_seen`) and sends a
  normal-priority message when it has been silent for 6 hours while readings keep
  arriving, and another when it calls again
- **Thermostat-unlogged message** (`ThermostatLiveness`): a normal-priority Pushover
  message when nothing has read the thermostat for 24 hours while power readings arrive,
  a reminder each week while that lasts, and one when it is logged again. It waits while
  the power feed is down and for 30 minutes after. Why: from 2026-12-13 the Pi's Wi-Fi
  link to the thermostat was down for 12 days and only the page's "No Signal" said so.
  The link itself now comes back by itself: `deco-iot-reconnect.timer`, in the
  1344-network repo, re-activates it every 5 minutes while it is down, after
  NetworkManager had blocked its autoconnect

### Changed
- **Time the thermostat was not logged is estimated in the gas bill**, from that day's
  outdoor temperature at the forecast's hours per degree-day (`gas.unobserved_heating`),
  where it used to count as no heating. On 2026-12-25 this raised December's bill so far
  from $70 to about $126. Its uncertainty joins the forecast's range, whose floor is now
  the use logged so far. `/api/heating` gains `usage.estimated_h`; `usage.heating_h` stays
  the hours logged
- **The gas forecast stands from day 0.** It is no longer a straight line fitted to the bill
  so far: the period's total is the use so far plus the rest of the period in a normal
  year's weather (`gas.forecast`), so the trendline spans the chart from the first hour. The
  furnace's run time follows degree-days below 12.5 C, at 0.79 hours each until the log's
  last 31 days hold 7 cold days to refit it from; the normals are the 2011 to 2025
  temperatures (`scripts/gas_normals.py`). The shaded band is now the 80% range of the bill,
  fanning out from today, and the line starts at today. `/api/heating` gains
  `trend.projected_gj` and `trend.band`, and `model.balance_point_c`,
  `model.heating_hours_per_degree_day` and `model.fit_days`; `trend.estimates` is gone from
  the gas payload, and so is the seed from the previous period's bill
- **The gas model is recalibrated on the Dec 2, 2026 bill** (8.6 GJ, $129.00): the furnace
  rate goes from 42,000 to 44,000 BTU/h and its uncertainty from 6% to 3%, and the fallback
  hours of heating per degree-day from 0.794 to 0.921. The read date joins `GAS_READ_DATES`
- **The furnace burns 42,000 BTU/h per hour of call for heat, measured** (was 80,000, inferred
  from its four burners): the meter's gain between a photo on Oct 11 and the Oct 30 read,
  less the base load, over the hours of call logged in between. The tile is now Furnace Rate
- **The Oct 30, 2026 gas bill** is in: its read date joins `GAS_READ_DATES` (the period now
  runs Oct 31 to Nov 30) and the bill model reproduces it, which needed the cost of gas line
  to leave out the renewable share (`GAS_RNG_SHARE`, 3%)
- **Notch is the site's default skin**, and the picker reads Notch / Scope / Classic. A
  visitor who chose a skin keeps it, Classic included; `?skin=classic` selects Classic by URL
- **Alerting retuned for what it is for** (not mission critical: say that the system has
  stopped reporting, so it can be fixed within a day or two). The alarm's threshold goes
  from 5 to 30 minutes (`STALE_THRESHOLD_MINUTES` in `fly.toml`), so a stop shorter than
  that is no longer reported, and the watchdog's backstop from 15 minutes to 24 hours
  (`WATCH_BACKSTOP_SECS` in the Pi's env file), so its second siren comes only for an
  outage still open a day later
- The Pi watchdog keeps its state and its temp directories in RAM
  (`deploy/linknode-watchdog.service`), so a pass writes nothing to the SD card and a
  card gone read-only or full cannot stop it counting. A reboot clears its counts
- Fly connection limits raised from 20 and 25 to 150 and 200, clear of the number of
  pages likely to hold a live stream open; the two inert `restart_limit` lines removed

### Fixed
- The outage siren is sent again on every run until Pushover accepts it. Before, one
  failed request meant the outage was never announced. A 4xx reply holds it off for 24
  hours
- The deploy workflow's rollback can now run: its image capture read `.Tag` from an
  array and failed on every run. `--yes` is off the rollback's deploy line, and the job
  timeout is 30 minutes. The rollback step itself has still never run
- `/api/stats` reports `current_power` from the store when nothing has been posted since
  the process started, so a restart during a telemetry outage no longer makes the
  watchdog report the stats API as down
- A failed Slack send no longer writes the webhook URL to the log
- `test_stats_shape_and_values` runs on a fixed clock. It failed for the first 40
  minutes of each billing period, which would have blocked a CI deploy
- The outage alarm now goes by the newest reading's own time, not the arrival time of the
  last POST, so it fires when the Eagle loses the meter but keeps answering the Pi with a
  frozen reading, provided the Eagle's `LastContact` stays at the last real contact
  (assumed, not captured on the device; see `docs/ALERTING.md`)
- Alerting documentation corrected against the code and the live system (2026-10-03).
  The review found that Fly does not restart a machine that fails `/health`, that the
  watchdog's backstop (then 15 minutes) sent a second siren on any long telemetry outage
  with the Pi online, and that the deploy workflow's rollback did not arm; the last two
  are changed above. The docs now list what goes unreported, what each
  alert text means and what to do when one arrives (`docs/ALERTING.md`,
  `docs/THEORY_OF_OPERATION.md`, `docs/HEALTH_CHECKS.md`, `deploy/README.md`, the READMEs,
  the `linknode-stats` skill, and a dated Corrections section on the 2026-10-02 journal
  entry). The same corrections are made on the site's Technology Stack panel
  (`web/public/index.html`) and in two docstrings in `fly/eagle-monitor/app.py`.
  `deploy/linknode-watchdog.env.example` and `deploy/eagle-bypass.env.example` no longer
  put comments after values, which systemd would have read as part of them

## [2.0.0] - 2026-09-27

### Changed
- **Infrastructure consolidated from four Fly.io apps to one (2026-09-26/27)**, taking
  hosting from about $13.10 to about $2.09 a month
  - The one remaining machine and its volume moved from `ord` (1.25x regional price markup)
    to `iad` (1.0x), from $2.58 to $2.09 a month
  - Readings are stored in SQLite (`fly/eagle-monitor/store.py`) on the new `eagle_data`
    Fly volume (1GB, daily snapshots kept 14 days) instead of InfluxDB. Writing the same
    (field, timestamp) again overwrites, as InfluxDB did, so `reads_24h` still counts only
    fresh reads. 30 days of history were imported from InfluxDB and checked against it
    (count/min/max/mean and the energy integral: no differences); older history was retired
  - New `GET /api/dashboard?range=1h|6h|24h|7d|30d` serves the chart series and the
    retired Grafana dashboard's stat panels (trapezoid energy integral, cost estimate)
  - The site moved from nginx on Fly (`linknode-web`) to a Cloudflare Worker serving static
    assets (`web/`, `web/wrangler.jsonc`, deployed by `deploy-web.yml`); linknode.com and www
    are Worker routes
  - The Grafana iframe is replaced by a native uPlot chart and eight stat tiles with a
    1h/6h/24h/7d/30d range picker; `energy.linknode.com` redirects (301) to
    `https://linknode.com/#energy-dashboard`
  - The page's security headers, including a CSP, now come from `web/public/_headers`.
    nginx never applied its CSP to `/` (add_header does not inherit into location blocks),
    so this is the first CSP the page has actually carried
  - Cloudflare Rocket Loader turned off for the zone (it conflicts with the CSP)
  - `deploy-fly.yml` deploys only eagle-monitor and runs its unit tests first

### Removed
- Fly apps `linknode-web`, `linknode-grafana` and `linknode-influxdb`, with their volumes and
  Fly certificates; `fly/grafana/` and `fly/influxdb/`; the `influxdb-client` dependency and
  `INFLUXDB_*` configuration; the `influxdb_connected` field of `/health` (use `db_ok`)
- DNS records pointing at the retired Fly hostnames (now proxied `AAAA 100::`
  placeholders) and the Fly certificate-validation records

### Added
- **BC Hydro bill calculator.** The ingest service estimates the current bill from the stored
  readings, built line by line like BC Hydro's residential tiered bill (rate schedule 1101):
  basic charge, Tier 1/Tier 2 energy with the 22.1918 kWh/day threshold prorated over the
  period, deferral account rate rider, regional transit levy and GST, each rounded to the cent.
  Verified against the Jul 30, 2026 bill ($123.75), which `test_api.TestBilling` reproduces
  exactly
  - "This Bill So Far" tile on linknode.com: running total including GST, day of the period
    and kWh used, with the bill lines on hover
  - `GET /api/stats` `billing_period` gains `next_start` and `cycle_days`; its `tiered_cost`
    gains `rider`, `transit_levy`, `subtotal` and `gst`, and `total_cost` is now the amount due
  - Two-month billing cycle (periods start in odd months) counted in Vancouver time, using the
    pinned `tzdata` package (BC is on permanent UTC-7 from 2026); `BILLING_PERIOD_START` pins an
    exact start from a bill
  - Every rate and bill line is a setting with a current default; see README "Bill Calculator"
- Eagle-200 local-API bypass: a hot-standby failover uploader that keeps the data
  pipeline alive through the meter's hardware faults (`scripts/eagle_bypass.py`, `deploy/`)
  - Polls the Eagle's LAN REST API and forwards synthetic Rainforest XML to the Fly
    `/eagle` endpoint only while the real cloud path is stale, filling gaps without
    duplicating data
  - Runs as a systemd service on a Raspberry Pi on the home network (the one host that
    can reach the meter; Fly cannot). See `deploy/README.md`
  - Single standard-library-only file, so there is nothing to clone or `pip install`
    on the Pi
- Persistent reliability statistics for the bypass
  - Counters kept in RAM, mirrored to a tmpfs live file each cycle for querying
    (`/run/eagle-bypass/stats.json`, zero SD wear), and checkpointed hourly to two
    CRC-tagged flash copies that survive reboots (restores from whichever copy is valid)
  - Distinguishes real OS reboots from service restarts via the kernel boot id
- Outage log with reliability analytics for the bypass
  - Timestamps each device outage and records its duration, measured on the monotonic
    clock so an NTP step mid-outage cannot distort it
  - `--report` prints device uptime %, mean-time-between-outages, an outage-duration
    histogram, an hour-of-day sparkline of when the device stalls, and a table of
    recent outages with the readings the bypass rescued during each
- Live uptime on the dashboard, replacing the previously hardcoded "100%"
  - The bypass posts a small `BypassStatus` heartbeat every 15 minutes; the collector
    surfaces it under `/api/stats.bypass_status` and the site renders it
  - Shows **Data Uptime** (the availability a visitor actually experiences, kept high
    by the bypass) with a **device health** sublabel (the Eagle-200's own uptime)
  - The heartbeat is recorded out-of-band and never touches the data-freshness signal,
    so it cannot mask the staleness / Pushover alerting during a genuine total outage
- Pushover emergency-priority alerting for power-meter outages (`fly/eagle-monitor`)
  - Fires a siren push that repeats every 60s until acknowledged when data stops arriving
  - Triggers only on the healthy→unhealthy transition (exactly one alert per outage); recovery stays Slack-only
  - Credentials supplied via `PUSHOVER_API_TOKEN` / `PUSHOVER_USER_KEY` Fly secrets
  - Regression tests assert exactly one alert per outage and per recovery event
  - Advertised in the dashboard Technology Stack ("Monitoring & Alerting")
- Data staleness detection for power monitoring dashboard
  - Displays dashes (--) instead of stale values when data is older than 2 minutes
  - Shows age indicator: "Live" (<30s), "Updated Xs ago" (30-60s), "Updated Xm ago" (1-2m), "No data for Xh Xm" (>2m)
  - Prevents misleading display of outdated power consumption values
  - Automatically resumes showing real values when fresh data arrives
- Theory of Operation documentation (`docs/THEORY_OF_OPERATION.md`) with comprehensive Mermaid diagrams
- Public dashboard URL for Grafana: `https://linknode-grafana.fly.dev/public-dashboards/cbdf956d4ab84932bf6841531f6524d9`

### Security
- **CRITICAL FIX**: Grafana anonymous access changed from `Admin` to `Viewer` role
  - Previously, any anonymous user had full admin access to Grafana
  - Could edit/delete dashboards, modify datasources, access admin settings
  - Reported by Robbie G. (Cloud Security @ Accelerant) via LinkedIn
- Implemented proper authentication model:
  - Anonymous users: Viewer role (read-only dashboard access)
  - Authenticated admin: Full access via login
- Admin password now stored securely:
  - Fly.io secret: `GF_SECURITY_ADMIN_PASSWORD`
  - GitHub secret: `GRAFANA_ADMIN_PASSWORD`
- Disabled unnecessary Grafana features for anonymous users:
  - Explore, Alerting, Unified Alerting, News feed, Help, Profile
- Re-enabled Grafana login form for admin authentication
- Explicit dashboard permissions set for Viewer/Editor roles via API
- Updated Grafana security documentation in `fly/grafana/README.md`
- **Removed hardcoded credentials from scripts**:
  - `fly/influxdb/verify-influxdb.sh` - removed hardcoded InfluxDB token
  - `fly/eagle-monitor/deploy.sh` - removed hardcoded InfluxDB token
  - `clear-energy-data.sh` - removed hardcoded token, added validation
  - `monitoring/live-dashboard-update.sh` - removed hardcoded Grafana credentials
- **Rotated InfluxDB API token** (old tokens exposed in git history):
  - Created new secure token: "Production API Token - Jan 2026"
  - Updated Fly.io secrets: linknode-influxdb, linknode-eagle-monitor, linknode-grafana
  - Revoked old compromised token (`my-super-secret-auth-token`)
  - Added `INFLUXDB_TOKEN` to GitHub repository secrets

### Fixed
- The earlier billing estimate understated a bill by about 6.5% (no rate rider, transit levy
  or GST), reset every month instead of every two months, and counted days in UTC; replaced by
  the bill calculator (see Added)
- Cost figures use BC Hydro's rates effective 2026-04-01 (Step 1 11.87 cents/kWh, basic charge
  23.44 cents/day; Step 2 14.08 cents and the 22.1918 kWh/day threshold unchanged) and the
  configured rates now take precedence over the price the Eagle reports, which still read the
  April 2025 Step 1 of 11.72 cents. The Eagle's value stays visible as `meter_price_per_kwh`
- The Pi's uptime heartbeat is saved in the store and restored at startup, so a restart no
  longer blanks the Data Uptime and Sample Interval tiles for up to 15 minutes
- A failed database write no longer counts as fresh data for the staleness alarm; the
  freshness bookkeeping depends only on the primary store's write
- CORS now allows `https://www.linknode.com` (the page's API calls failed from www)
- `/api/stats?hours=` rejects non-integer or out-of-range values with 400 instead of a 500
- Restored GitHub Actions auto-deploy to Fly.io
  - `FLY_API_TOKEN` had an expired third-party discharge token, so every push-triggered deploy was failing authentication
  - Rotated to a fresh org deploy token; push-to-`main` now deploys changed services automatically again
- Updated remaining hardcoded paths to use relative paths in scripts
  - `monitoring/test-api-endpoints.sh`: Fixed cloudflare-setup path reference
  - `monitoring/fix-eagle-404.sh`: Changed rackspace-connect.sh to linknode-connect.sh
  - `websites/website-manager/create-website.sh`: Now uses SCRIPT_DIR pattern for dynamic paths
  - `websites/website-manager/scripts/git-integration.sh`: Replaced all hardcoded paths with dynamic resolution
- All scripts now work correctly regardless of project directory name (linknode-com vs rackspace)
- Cloudflare DNS configuration issues causing 522 errors
- Fly.io auto-stop settings preventing reliable uptime
- Cleaned up orphaned volumes in InfluxDB and Grafana deployments

## [1.1.0] - 2025-01-28

### Changed
- Renamed repository from `rackspace-k8s-demo` to `linknode-com`
- Updated all scripts to use relative paths instead of absolute paths
- Scripts now use standard bash pattern for dynamic path resolution

### Added
- Security enhancements with CSP headers, API authentication, and rate limiting
- Comprehensive E2E testing with Playwright (3 phases, 30+ test scenarios)
- Regression testing baseline established for quality assurance
- Security monitoring and automated vulnerability scanning

### Infrastructure
- Migrated from Kubernetes to Fly.io for simplified deployment
- Deployed services: web (nginx), eagle-monitor, grafana, influxdb
- Live at https://linknode.com