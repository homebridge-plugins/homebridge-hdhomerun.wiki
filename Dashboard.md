The plugin has a live dashboard, as a tab in the Homebridge UI (the plugin's **Settings**) and as its own page at `http://<your Homebridge machine>:8588/`.

![Live tab](images/live-light.png)

## Tabs

- **Live** - each tuner's channel, what's on now and next, the device watching it, how long, and signal strength and quality with a one-hour graph. A badge shows when a firmware update is available.
- **Recordings** - from Channels DVR: recording now, the next 7 days, recent and failed recordings, with a warning when a recording needs more tuners than you have.
- **Reception** - signal per channel over 7 or 30 days, weakest first, or per frequency, which is the view to use when lining up an aerial.
- **Statistics** - tuner time, sessions, time with every tuner busy, top channels, watching devices, and an hour-of-day profile.
- **Sessions** - each channel watched: when, by which device, how long, and the signal quality.
- **Channels** - the tuner's channel list, which channels are on now, and how long your 15 most-watched channels were watched in the last 30 days.
- **Settings** (Homebridge UI only) - search the network for HDHomeRun tuners or test an address, add them with one click, and the normal settings form below.

![Recordings tab](images/recordings-light.png)

![Reception by frequency](images/reception-light.png)

![Statistics tab](images/stats-light.png)

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| `dashboard.enabled` | `true` | Turn the standalone page on or off. The Homebridge UI tab still works when it is off. |
| `dashboard.port` | `8588` | The port of the standalone page |
| `dashboard.host` | `0.0.0.0` | Use `127.0.0.1` to keep the page to the Homebridge machine only |

- ⚠️ The standalone page has no login. Anyone on your network who can reach port 8588 can see it. Set `dashboard.host` to `127.0.0.1` if that matters to you.
- **Reset statistics** on the Statistics tab (click twice) empties the statistics and sessions.

## Dashboard API

- `GET /api/snapshot` - everything the dashboard shows
- `GET /api/state` - the live devices and open sessions
- `GET /api/events` - server-sent events, an `event: live` on every poll

These are handy for your own widgets, for example Home Assistant's REST sensor.

## Where the Data Is Kept

Everything is kept in the Homebridge storage folder, under `hdhomerun-monitor/`:

- `stats.json` - time per tuner, channel, client and hour, per day
- `sessions.json` - the last 1000 sessions
- `history.json` - signal per tuner per minute, for the last 24 hours
- `reception.json` - signal per channel per day, for the last 60 days
- `energy.json` - estimated energy, in total and per day
- `guide.json`, `channels.json` - the latest guide and Channels DVR schedule
- `state.json`, `lineup-<id>.json` - the latest state and channel lists, which the Homebridge UI tab reads when the plugin is not running
