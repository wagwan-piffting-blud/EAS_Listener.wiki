## Repository Structure (top level)

```
.
├─ Cargo.toml                 # Crate metadata & deps
├─ Cargo.lock
├─ clippy.toml                # Lints
├─ Dockerfile                 # Multi-stage build: Rust + runtime (ffmpeg, nginx, php-fpm)
├─ docker-compose.yml         # One-container deploy: API + dashboard
├─ docker_entrypoint.sh       # Boot glue: config→env, PHP-FPM env wiring
├─ nginx.conf                 # Fronts the PHP dashboard
├─ README.md
├─ example.env                # Example port/env defaults
├─ config.example.json        # Canonical runtime config (see “Configuration”)
├─ apprise.example.yml        # Example notification targets
├─ requirements.txt           # Python (decoder helper)
├─ decoder.py                 # CLI: ZCZC→EAS text JSON (EAS2Text-Remastered)
├─ src/                       # Rust application
│  ├─ main.rs
│  ├─ audio.rs
│  ├─ header.rs
│  ├─ recording.rs
│  ├─ relay.rs
│  ├─ alerts.rs
│  ├─ webhook.rs
│  ├─ backend.rs
│  ├─ monitoring.rs
│  ├─ state.rs
│  ├─ filter.rs
│  └─ config.rs
└─ web_server/                # Dashboard (PHP + vanilla JS/CSS)
   ├─ index.php               # Main dashboard shell & auth/token
   ├─ index.js                # Live status via WS + REST
   ├─ archive.php             # Recordings browser/downloader
   ├─ archive.js
   ├─ style.css, favicon*, site.webmanifest, assets/*
```

---

## High-Level Architecture

```
[Icecast/HTTP Audio] --> [audio.rs]
   |  symphonia decode (multi-format)
   |  resample -> 48 kHz (rubato)
   |  SAME detection (sameold)
   |      |
   |      v
[recording.rs]  <-- PCM chunks ---------------+
   |   • prepend SAME header tones (header.rs) |
   |   • write WAV                             |
   +-------------------------------------------+
   |                                           |
   v                                           v
[alerts.rs]                            [relay.rs]
 • Track active alerts                  • Build program chain:
 • Maintain day-state files               leadin -> segment -> leadout
 • Fan-out to:                            • Push to Icecast via ffmpeg
   - webhook.rs (Apprise/Discord)         • Optional silence padding
   - optional DASDEC relay

                            ^
                            |
                    [monitoring.rs]
                   • In-memory log/event hub (tracing Layer)
                   • Stream status, logs, active alerts
                            |
                            v
                  [backend.rs] (axum)
             /api/health, /api/status, /api/logs, /ws
            • Bearer token auth (see “Auth”)
                            |
                            v
                   [web_server/*] (PHP/JS)
                 • Dashboard + simple auth shell
                 • Consumes the API & WebSocket
```

---

## Rust Modules (what each file does)

* `main.rs`
  * Program entry. Loads `config.json`, wiring:
    * `MonitoringHub` + tracing subscriber (file + console)
    * Spawns: audio processor(s), alert manager, relay, cleanup, API server.

* `config.rs`
  * Loads and validates **`/app/config.json`** (mounted in the container).
  * Strongly-typed fields for everything (streams, directories, ports, auth, reverse proxy flags, filters, DASDEC relay, etc.).
  * Exposes `Config::from_config_json(path)`.

* `audio.rs`
  * Stream ingest, decode, and SAME detection:
    * `reqwest` pulls by URL, `symphonia` decodes (all formats enabled) → f32 PCM.
    * Resample to 48 kHz with `rubato`.
    * `sameold::SameReceiver` detects SAME bursts → emits raw headers & “NNNN” markers.
  * Pushes audio frames to the recorder, and publishes stream health to `MonitoringHub`.
  * Handles timeouts for inactivity to mark a stream “stalled”.
  **Public:** `run_audio_processor(config, monitoring, recording_state, …)`

* `header.rs`
  * Generates SAME header tones (`ZCZC-...` and `NNNN`) using Mark (2083.3 Hz) and Space (1562.5 Hz) at 1.92ms/bit, with a 3× preamble.
  * **Public:** `generate_same_header_samples(header, sample_rate, amplitude) -> Vec<i16>`

* `recording.rs`
  * Creates a `.wav` per event: writes SAME header tones first, then live audio frames.
  * Default: 48kHz mono, 16-bit PCM (via `hound`).
  * **Public:**
    * `struct RecordingState { audio_tx, output_path }`
    * `start_encoding_task(config, header_text) -> RecordingState` (spawns the writer task and returns a sender).

* `relay.rs`
  * Event-aware ffmpeg pipeline:
    * Prepares a temporary concatenation: optional `leadin.mp3` → recorded event → optional `leadout.mp3`.
    * Can insert defined silence segments (`anullsrc`) between parts.
    * Streams to Icecast using the configured `ICECAST_RELAY` URL with metadata.
  * Applies **filter rules** (see `filter.rs`) before relaying.
  * **Public:** `RelayState::new(config)`, `RelayState::start_relay(event_code, recorded_segment, source_stream)`

* `alerts.rs`
  * Receives decoded event payloads and manages the **active alerts** list.
  * Enforces per-FIPS filtering (“watched” regions) and special codes.
  * Creates “day state” marker files in `SHARED_STATE_DIR`:
    * `severe_day.txt` (any severe alert active)
    * `rainy_day.txt` (moderate watch active)
  * Invokes `webhook.rs` to send notifications (Apprise/Discord), and coordinates DASDEC relay if enabled.
  * **Public:** `run_alert_manager(config, state, rx)`, `run_state_cleanup(config, state)`

* `webhook.rs`
  * Notification fan-out:
    * Reads `apprise.yml` and posts to all configured URLs (Apprise CLI and/or direct HTTP).
    * Builds a human-readable title, attaches the WAV recording if present.
    * Optionally relays to “Make Your Own DASDEC” depending on `should_relay_dasdec` & `dasdec_url`.
  * **Public:** `send_alert_webhook(url, ActiveAlert, dsame_text, raw_header, recording_path)`

* `filter.rs`
  * In-memory global filter set for event codes:
    * `FilterAction = { Ignore, Relay, Log }`
    * `FilterRule { name, action, matchers }` where matchers can be exact codes or wildcard `*`.
  * **Public:** `install_filters(filters)`, `match_filter(filters, event_code) -> Option<&FilterRule>`

* `monitoring.rs`
  * Central hub for **logs, stream status**, and **active alert snapshots**:
    * Implements a `tracing` Layer to collect structured logs (`LogEntry { id, timestamp, level, target, message, fields }`).
    * Tracks per-stream health: `StreamStatusPayload { stream_url, is_connected, is_receiving_audio, connected_since, last_activity, last_disconnect, last_error, uptime_seconds }`.
    * Broadcasts events to API handlers and WebSocket clients.
  * **Public:** `MonitoringHub`, `MonitoringLayer`, `MonitoringEvent`

* `backend.rs`
  * `axum` HTTP/WS server exposing:
    * `GET /api/health` → `{ status: "OK" }`
    * `GET /api/status` (auth) → snapshot `{ streams: [...], active_alerts: [...], logs: [...] }`
    * `GET /api/logs?tail=N` (auth) → `{ logs: [...] }`
    * `GET /ws` → WebSocket stream emitting:
      * `Snapshot` (on connect), then incremental events:
      * `Log(LogEntry) | Stream(StreamStatusPayload) | Alerts(Vec<ActiveAlert>)`
  * CORS policy adapts to reverse proxy settings from config.
  * **Bearer token auth** for protected endpoints (see next section).
  * **Public:** `run_server(bind_addr, app_state, monitoring)`

* `state.rs`
  * Wire formats and shared state:
    * `EasAlertData { eas_text, event_text, event_code, fips[], locations, originator }`
    * `ActiveAlert { data, raw_header, received_at, expires_at, purge_time }`
    * `AppState { active_alerts, filters }`

* `cleanup.rs`
  * Daily job that removes alert log files older than 3 days from `SHARED_STATE_DIR`.

---

## HTTP API & WebSocket

* `GET /api/health`
  **Public** health check: `{ "status": "OK" }`.

* `GET /api/status` *(auth required)*
  Returns a snapshot:
  `{ "streams": StreamStatusPayload[], "active_alerts": ActiveAlert[], "logs": LogEntry[] }`.

* `GET /api/logs?tail=N` *(auth required)*
  Returns recent logs: `{ "logs": LogEntry[] }`. `tail` limits count.

* `GET /ws`
  WebSocket. On connect sends `Snapshot` (same shape as `/api/status`), then live `Log`, `Stream`, and `Alerts` messages.

### Auth (protected routes)

Pass a **Bearer** token where the token is **Base64(username:password)** from config:

```
Authorization: Bearer BASE64_OF("DASHBOARD_USERNAME:DASHBOARD_PASSWORD")
```

If username/password are the insecure defaults (`admin`/`password`) or blank, the API rejects all tokens.

---

## Dashboard (PHP/JS)

* `web_server/index.php`
  Auth/session shell. Emits a `window.TOKEN` JavaScript variable (base64 of user:pass) which the JS uses to call the API. Can be reverse-proxy friendly (secure cookie flags).
* `web_server/index.js`
  Connects to `/ws` for live cards; fetches `/api/status` and `/api/logs` for priming/tailing.
* `web_server/archive.php` & `archive.js`
  Simple recordings browser/downloader; resolves `EAS_Recording_*.wav` under `RECORDING_DIR`.

---

## Configuration

Primary file: **`config.json`** (mounted at `/app/config.json` inside the container). Key fields (see `config.example.json` for the full set):

* **Streams & Recording**
  * `ICECAST_STREAM_URL_ARRAY`: array of source URLs (mp3/ogg/etc.).
  * `RECORDING_DIR`: output directory for `.wav` recordings.
  * `SHARED_STATE_DIR`: directory for logs and *day-state* marker files.
  * `ALERT_LOG_FILE`, `DEDICATED_ALERT_LOG_FILE`: log filenames in `SHARED_STATE_DIR`.
  * `TZ`: e.g. `"America/Chicago"`.

* **Relaying**
  * `SHOULD_RELAY` (bool), `ICECAST_RELAY` (sink URL), `ICECAST_INTRO`, `ICECAST_OUTRO` (optional lead-in/out files).

* **DASDEC**
  * `SHOULD_RELAY_DASDEC` (bool), `DASDEC_URL` (MYOD endpoint).

* **Dashboard/API**
  * `WEB_SERVER_PORT` (host‐facing dashboard port), `MONITORING_BIND_PORT`, `MONITORING_BIND_HOST`.
  * `USE_REVERSE_PROXY` (bool), `REVERSE_PROXY_URL`, `WS_REVERSE_PROXY_URL`.
  * `DASHBOARD_USERNAME`, `DASHBOARD_PASSWORD`.
  * `EAS_RELAY_NAME` (metadata).

* **Filters**
  * `ENABLE_FILTERS` (bool), `FILTERS`: array of rules:
    ```json
    { "name": "RWT Filter", "event_codes": ["RWT"], "action": "ignore" }
    { "name": "Default Filter", "event_codes": ["*"], "action": "relay" }
    ```

> On container start, `docker_entrypoint.sh` converts `config.json` → `.env` and exports key values for PHP-FPM, so the dashboard can read them via `getenv()`.

---

## Build & Run (Container)

* `Dockerfile`
  **Stage 1**: builds `EAS_Listener` in a slim Rust image.
  **Stage 2**: runtime with `ffmpeg`, `nginx`, `php-fpm`, copies the binary and web assets, sets healthcheck to `/api/health`.

* `docker-compose.yml`
  Binds:
  * `${WEB_SERVER_PORT}:80` (dashboard)
  * `${MONITORING_BIND_PORT}:${MONITORING_BIND_PORT}` (API)
    Mounts:
  * `config.json`, `apprise.yml`, `leadin.mp3`, `leadout.mp3`
  * `/data` for logs & recordings
  * `web_server/` for the dashboard

---

## Notable Runtime Files

* Recordings: `${RECORDING_DIR}/EAS_Recording_YYYY-MM-DD_HH-MM-SS.wav`
* Logs: `${SHARED_STATE_DIR}/${ALERT_LOG_FILE}`, `${DEDICATED_ALERT_LOG_FILE}`
* Day-state markers: `${SHARED_STATE_DIR}/severe_day.txt`, `rainy_day.txt`

---

## External Dependencies (selected crates)

* **axum** (0.7) — HTTP/WS API
* **sameold** (0.5) — SAME decoding
* **symphonia** (0.5) — Audio demux/decoding
* **rubato** — Resampling to 48 kHz
* **hound** — WAV writer
* **tokio**, **reqwest** — async runtime & HTTP
* **serde** — JSON/structs
* **tracing** — structured logging + appender
* **tower-http (cors)** — CORS
* **crossbeam-channel**, **parking_lot** — concurrency primitives
* **chrono / chrono-tz** — time handling
* **base64**, **Inflector**, **lazy_static**, **phf**, **tempfile**

---

## Quick Data Flow - Summary

1. **Ingest** multiple Icecast URLs → decode to PCM and resample (48 kHz).
2. **Detect** SAME headers; start a recording session:
   * Write *synthetic* SAME header tones (`header.rs`) then live audio.
3. **Manage** `ActiveAlert` set; update “day-state” files.
4. **Notify** (Apprise/Discord) and optionally **relay** to Icecast with intro/outro.
5. **Monitor** logs & stream health via `MonitoringHub`.
6. **Expose** status via `/api/*` and `/ws`; dashboard consumes both.