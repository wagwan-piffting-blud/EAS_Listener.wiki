# Installation of EAS_Listener

The official installation method is via [Docker Compose](https://docs.docker.com/compose/), or via normal [Docker](https://docker.com/) if you would rather not use Compose for whatever reason. NOTE: Previous versions did _unofficially_ support running as a native app, this is no longer the case for the most recent versions. Attempting to run EAS_Listener as a native Rust app on whatever platform you normally use is not going to work well, to the point that I _will not_ help you set it up this way under any circumstances. Find a way to install Docker, or you're, sadly, out of luck.

## Docker Compose

A sample Compose file is already included in the repo, but you may need to change some portions to best serve your needs.

```yaml
services:
    eas_listener:
        image: ghcr.io/wagwan-piffting-blud/eas-listener:latest # Choose from "latest" or "latest-lite", "latest" includes Speechify Tom for CAP TTS, "latest-lite" does not and is overall smaller in size
        container_name: eas_listener
        restart: unless-stopped
        volumes:
            - ./data:/data
            - ./apprise.yml:/app/apprise.yml
            # - ./leadin.mp3:/app/leadin.mp3         # Include if you have lead-in audio and want to use it when relaying
            # - ./leadout.mp3:/app/leadout.mp3       # Include if you have lead-out audio and want to use it when relaying
            - ./config.json:/app/config.json
            # - ./cap_tts_replacement_config.json:/app/cap_tts_replacement_config.json # Include if you have a TTS replacement config for CAP alerts and want to use it
        env_file:
            - .env
        ports:
            - "${WEB_SERVER_PORT}:80"
            - "${MONITORING_BIND_PORT}:${MONITORING_BIND_PORT}"
```

The above Compose file should work with 99% of installations. Everything is relative to wherever you have copied the repo files to. Once you have config.json and your Compose file good to go, just run `docker compose up -d --build`, wait for the builder to complete, and then it should automatically start running from there. If you want to include something that is commented out, remove the `# ` before the `-`; the comment after the inclusion, however, can remain without issue.

## config.json

The config.json is the main and proper way to configure EAS_Listener. The config.json looks like this:

```json
{
    "ICECAST_STREAM_URL_ARRAY": [
        "http://icecast.your-stream.com:8000/stream1.mp3",
        "http://icecast.your-stream.com:8000/stream2.ogg"
    ],
    "ICECAST_STREAM_URL_MAPPING": {
        "http://icecast.your-stream.com:8000/stream1.mp3": "Your Stream #1",
        "http://icecast.your-stream.com:8000/stream2.ogg": "Your Stream #2"
    },
    "SHARED_STATE_DIR": "/data",
    "ALERT_LOG_FILE": "eas_alerts.log",
    "DEDICATED_ALERT_LOG_FILE": "EAS2Text.log",
    "SHOULD_LOG_ALL_ALERTS": false,
    "ALERT_SOUND_SRC": "iembot.mp3",
    "ALERT_SOUND_ENABLED": true,
    "TZ": "America/Chicago",
    "PROCESS_CAP_ALERTS": true,
    "CAP_ENDPOINTS": [
        {
            "name": "ENDEC CAP Endpoint",
            "url": "https://apps.fema.gov/IPAWSOPEN_EAS_SERVICE/rest/feed"
        },
        {
            "name": "WEA CAP Endpoint",
            "url": "https://apps.fema.gov/IPAWSOPEN_EAS_SERVICE/rest/PublicWEA/recent/2012-08-21T11:40:43Z"
        },
        {
            "name": "EAS CAP Endpoint",
            "url": "https://apps.fema.gov/IPAWSOPEN_EAS_SERVICE/rest/eas/recent/2019-12-31T11:59:59Z"
        }
    ],
    "WATCHED_FIPS": "031055,031153",
    "RECORDING_DIR": "/data/recordings",
    "RUST_LOG": "INFO",
    "APPRISE_CONFIG_PATH": "/app/apprise.yml",
    "EAS_RELAY_NAME": "ASMARA-EAS",
    "WEB_SERVER_PORT": "3010",
    "LOCAL_DEEPLINK_HOST": "auto",
    "MONITORING_BIND_PORT": "8080",
    "MONITORING_BIND_ADDR": "0.0.0.0:8080",
    "MONITORING_MAX_LOGS": "500",
    "MONITORING_ACTIVITY_WINDOW_SECS": "45",
    "USE_REVERSE_PROXY": false,
    "WS_REVERSE_PROXY_URL": "eas-ws.example.com",
    "REVERSE_PROXY_URL": "eas.example.com",
    "DASHBOARD_USERNAME": "your_username_here",
    "DASHBOARD_PASSWORD": "your_password_here",
    "SHOULD_RELAY": false,
    "SHOULD_RELAY_ICECAST": false,
    "ICECAST_RELAY": "icecast://source:your_password_here@192.168.1.100:8000/live",
    "ICECAST_INTRO": "/app/leadin.mp3",
    "ICECAST_OUTRO": "/app/leadout.mp3",
    "SHOULD_RELAY_DASDEC": false,
    "DASDEC_URL": "http://192.168.1.100:5000/send",
    "ENABLE_FILTERS": false,
    "FILTERS": [
        {
            "name": "RWT Filter",
            "event_codes": ["RWT"],
            "action": "ignore"
        },
        {
            "name": "Default Filter",
            "event_codes": ["*"],
            "action": "relay"
        }
    ]
}
```

If this looks like a lot, well, it kind of is. But I wanted this project to be highly customizable and so, there are a ton of variables and knobs you can tweak. If you want a full breakdown of how to configure your instance, [see the dedicated "Configuring" page on this wiki](https://github.com/wagwan-piffting-blud/EAS_Listener/wiki/Configuration).

## .env file

The .env file is extremely simplified from earlier versions. This is because most of the configuration is now done by the above config.json file instead. The .env file is only three lines, officially:

```env
# Web server: bind port for API.
MONITORING_BIND_PORT=8080

# Web server: bind port for dashboard.
WEB_SERVER_PORT=3010

# Web server: bind address (usually should not be modified).
MONITORING_BIND_ADDR=0.0.0.0:${MONITORING_BIND_PORT}

# Timezone for logging and other time-related operations.
TZ=America/Chicago

# TTS engine for CAP alert speech synthesis.
# Supported: "piper" (default, lightweight neural TTS), "espeak-ng", "speechify" (if you specifically want Tom, requires Wine/Speechify and makes the image very large!)
TTS_ENGINE=piper

# TTS model path (Piper only). Defaults to /app/piper/en_US-lessac-medium.onnx in Docker.
# TTS_MODEL=/app/piper/en_US-lessac-medium.onnx
```

When referring to the "API", this refers to the Rust backend that Axum spawns and uses WebSockets to send data to the "dashboard", which is run via NGINX. Speaking of which...

---

## The Dashboard

The dashboard looks like this on a normal installation:

<a href="https://raw.githubusercontent.com/wagwan-piffting-blud/EAS_Listener/refs/heads/main/dashboard.png"><img alt="EAS_Listener Dashboard" src="https://raw.githubusercontent.com/wagwan-piffting-blud/EAS_Listener/refs/heads/main/dashboard.png" /></a>

> By the way, you can click on any image in this wiki to enlarge it.

This dashboard is meant to be light and easy to use. When an alert is received, it will pop up in real time and show alert details like the originator, locations affected, etc. Alerts are also color-coded by severity. Archived alerts can be accessed by clicking the small link below the "Active alerts" header. Archived alerts will also present the recording of the alert, if available. All logging is done in real time as well. If you're curious about "is this secure?", yes. So long as you have chosen a sufficiently strong username and password and keep it to yourself, the dashboard, API, and everything else related to it is all secured via your credentials. The WebSockets connection even uses a Bearer token, which is just `<?php base64_encode($user . ":" . $pass) ?>`. Therefore, nobody can access your instance unless you a. expose it and b. expose it with purposefully weak credentials/tell people your credentials. If you're extra paranoid, you can configure something like [NGINX Proxy Manager](https://nginxproxymanager.com/) and put extra security in front of your instance, something like [Authentik](https://goauthentik.io/) works well for this. This lets you have Single Sign-On in front of your instance, preventing any unauthorized access by default on top of the built-in authorization this project has.

IMPORTANT SECURITY NOTE IF YOU ARE NOT USING A REVERSE PROXY: This, consequently, means your credentials are sent over PLAIN, SNIFFABLE HTTP if you do not use or configure a Reverse Proxy. If you are worried about sniffing attacks, set up a proxy, or don't use the project.