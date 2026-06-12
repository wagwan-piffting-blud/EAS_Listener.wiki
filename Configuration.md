# Configuration

Wondering how to configure your instance? Well, let me help out by telling you what most of the "knobs" (variables) do and how to properly set them up for your situation. Below is a sample config.json from the example file in the repo. Let's go through it, line by line, and see what we can change.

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
    "STORAGE_SAVER_MODE": true,
    "STORAGE_SAVER_MODE_EXT": "ogg",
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
    "USE_PRE_POST_ROLL_FOR_RECORDINGS": false,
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

- `ICECAST_STREAM_URL_ARRAY`
  - An array of URLs to monitor. Each URL should be quoted and (optionally) end in an extension, like .mp3 or .ogg.
  - Each URL is monitored independently, meaning that you can have as many sources as you'd like.
  - Icecast/Shoutcast URLs are the only officially supported listening options. If you want something more esoteric like YouTube streams or something that requires external dependencies, you're not going to find it here.

- `ICECAST_STREAM_URL_MAPPING`
  - An array of URL to nickname mappings. Will show up in the dashboard like `Your Stream #1 (http://icecast.your-stream.com:8000/stream1.mp3)` if set, otherwise just displays the URL only if unset. Not required.

- `SHARED_STATE_DIR`
  - Should match what is in your Compose file. This is where all the logs are written, including the "downstream automation" files `rainy_day.txt` and `severe_day.txt`. These files are made depending on alerts received, and are cleared when the alert expires (or on daily cleanup failing that).

- `ALERT_LOG_FILE`
  - This is where the Rust logs are written. Pretty simple.

- `DEDICATED_ALERT_LOG_FILE`
  - This is where ONLY the received alerts are written. This file should be accessible by your dashboard, as without it, the archived alerts portion of the dashboard will fail to work. An example log line from this file is:
  - `ZCZC-WXR-RWT-031025-031021-031155-031153-019155-031177-031055-031131-019085-031053-019129+0100-2782118-KOAX/NWS-: The National Weather Service in Omaha, NE (OAX); has issued a Required Weekly Test for Harrison County, IA; Mills County, IA; Pottawattamie County, IA; Burt County, NE; Cass County, NE; Dodge County, NE; Douglas County, NE; Otoe County, NE; Sarpy County, NE; Saunders County, NE; and Washington County, NE; beginning at 04:18 PM and ending at 05:18 PM. Message from KOAX/NWS. (Received @ 2025-10-05 4:39:32 PM)`

- `SHOULD_LOG_ALL_ALERTS`
  - Must be either `true` or `false`. Self-explanatory, whether the logger should write ALL alerts to `DEDICATED_ALERT_LOG_FILE` or if it should only write if the FIPS codes you have set (below) match.

- `ALERT_SOUND_SRC`
  - Should be left alone if you don't have/want a custom alert sound for the dashboard. Defaults to the IEMBot ping sound.

- `ALERT_SOUND_ENABLED`
  - `true/false`, should the dashboard play the sound on new alerts being received?

- `TZ`
  - IANA TZ Database format timezone you're located in. A full list of these is available [here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) on Wikipedia.

- `PROCESS_CAP_ALERTS`
  - `true/false`, should the listener listen for CAP alerts and process them? The default polling frequency is once per minute. This is not customizable for the time being.

- `CAP_ENDPOINTS`
  - Mapping of which CAP endpoints to listen to for new CAP alerts. If you have another, custom endpoint you want to add, you can extend it here.

- `WATCHED_FIPS`
  - Should be a comma-separated list of FIPS codes. `000000` (All of United States) is included by default, so no need to include it yourself in the config file. If you want to find your local FIPS code, you can use [this tool published on my website](https://wagspuzzle.space/tools/fips/). If you want to filter by ALL FIPS codes, just set this to `"WATCHED_FIPS": "000000"` or a blank string: `"WATCHED_FIPS": ""`.

- `RECORDING_DIR`
  - Where to put the recordings. 99% of the time, it should be somewhere within `SHARED_STATE_DIR`, and should also be accessible by the dashboard so archived alert recordings can be served.

- `STORAGE_SAVER_MODE`
  - Should alerts be saved uncompressed, or compressed? `true` means yes, compress, `false` means no, save uncompressed (WAV).

- `STORAGE_SAVER_MODE_EXT`
  - If compression is enabled above, what format should the compression take place as ("mp3" or "ogg" are the two current options, with possibly more in the future if there is a demand for a certain codec to be added)? "mp3" means more compatibility with older devices but not as much storage savings, but "ogg" means better storage savings at the risk of reduced compatibility across the board. Take your pick depending on what your aim/goal is.

- `RUST_LOG`
  - One of `ERROR`, `WARN`, `INFO`, `DEBUG`, `TRACE`. Most of the time, INFO is just fine.

- `APPRISE_CONFIG_PATH`
  - An [Apprise](https://github.com/caronc/apprise) YAML config file for sending out your received alerts to almost any web destination. You can [visit their wiki](https://github.com/caronc/apprise/wiki/config_yaml) for more about setting this up.

- `EAS_RELAY_NAME`
  - This should ideally be your own string of characters, letting people know who is relaying the alert on behalf of the EAS. If you have an at-home radio station (or are a licensed HAM) or are officially part of a radio station, you can use your call letters.

- `WEB_SERVER_PORT`
  - The port the dashboard will listen on. See more below for how this works in context of the dashboard and accessing it.

- `LOCAL_DEEPLINK_HOST`
  - Should be left alone unless you have a static DHCP IP and want to set it up as such. If you don't know what "a static DHCP IP" is, don't change it.

- `MONITORING_BIND_PORT`
  - The port the Axum backend will listen on.

- `MONITORING_BIND_ADDR`
  - Should usually be kept as-is (`0.0.0.0` means "listen on all addresses"), but make sure to update the port to match `MONITORING_BIND_PORT` if you update that.

- `MONITORING_MAX_LOGS`
  - Self-explanatory. How many logs will show up in the dashboard before overflowing and truncating to the most recent logs.

- `MONITORING_ACTIVITY_WINDOW_SECS`
  - Also self-explanatory. Usually the default of "45" works perfectly fine.

- `USE_REVERSE_PROXY`
  - Either `true` or `false`. If you set this to true, update `WS_REVERSE_PROXY_URL` and `REVERSE_PROXY_URL` accordingly. Make sure you actually set up your reverse proxy to point at `MONITORING_BIND_HOST:WEB_SERVER_PORT`!

- `WS_REVERSE_PROXY_URL`
  - Where the WebSockets connections will go. For security, you should NOT set this to be the same host as `REVERSE_PROXY_URL`.

- `REVERSE_PROXY_URL`
  - Where the dashboard will be accessible at outside of your local network.

- `DASHBOARD_USERNAME` and `DASHBOARD_PASSWORD`
  - Set these to something secure! NOTE: PHP _may_ encounter an issue with certain characters, like the percent sign `%` if you use them in your password. Please try to avoid at the very least that character, most others are fair game.

- `SHOULD_RELAY`
  - Whether to take the audio of the alert and relay it to Icecast OR MYOD. This is especially useful if you have an at-home radio station or MYOD set up (more on that below).

- `SHOULD_RELAY_ICECAST`
  - `true/false`, useful for Icecast. Disable if you don't have an Icecast destination to send to.

- `ICECAST_RELAY`
  - This uses ffmpeg on the backend, but this is where the alert audio will go to if you set `SHOULD_RELAY` to `true`. Make sure you have an input harbor or something similar ([Liquidsoap](https://www.liquidsoap.info/) can help a lot with this process).

- `ICECAST_INTRO` and `ICECAST_OUTRO`
  - Something to play before the alert and after. Doesn't need to be set, but can be if you'd like "stinger audio" before/after the alert plays.

- `USE_PRE_POST_ROLL_FOR_RECORDINGS`
  - `true/false`, should the intro/outro audio (defined above) be appended to the recordings as well? Helpful if you want a "stinger" before/after alerts like Central Alert Repository!

- `SHOULD_RELAY_DASDEC`
  - `true/false`, useful for the [Make Your Own DASDEC project](https://github.com/wagwan-piffting-blud/MYOD/tree/cross-platform-with-audio). Disable if you don't have MYOD set up.

- `DASDEC_URL`
  - Where your DASDEC is located in your network, if you have it set up.

- `ENABLE_FILTERS`
  - `true/false`, if you want to filter alerts by event code and tell EAS_Listener what to do with certain alerts.

- `FILTERS`
  - You can see the example above, but basically, `name` is the name of the filter that will appear in messages sent by EAS_Listener, `event_codes` is a list of SAME event codes (full list [here](https://en.wikipedia.org/wiki/Specific_Area_Message_Encoding#Event_codes), and `action` is one of `ignore` (will just drop the alert like nothing ever came in), `log` (will log the alert but NOT relay it to Icecast/MYOD), `forward` (send to loggers configured in `apprise.yml` and log locally, but do NOT relay), or `relay`, (where everything is performed).

And that's it! Thanks for reading this whole thing if you did, have a cookie: 🍪