If you use [Channels DVR](https://getchannels.com), the plugin can also show its recordings and the online channels it streams.

## Connecting

- If Channels DVR runs on the same machine as Homebridge, the plugin finds it by itself at `127.0.0.1:8089`. If Channels DVR starts after Homebridge, the plugin keeps looking every 5 minutes.
- If it runs somewhere else, set its address under **Channels DVR**, for example `http://192.168.1.5:8089`.
- The plugin only uses Channels DVR's read-only API, on your network.

## What It Adds

- **TV In Use** also turns on while an online channel is watched, or while Channels DVR records (you can leave recordings out).
- With **Separate switches**, a Channels DVR accessory with:
  - an **Online TV In Use** switch, on while any online channel is watched
  - a switch for each channel number you list, on while that channel is watched through Channels DVR, from any source
- These use the same channel-surfing delays as the tuner switches, set separately.
- Watching an HDHomeRun channel through Channels DVR turns on that tuner's switch, not the online one, and the dashboard shows the device really watching instead of the Channels DVR server.

## Recordings

- The dashboard's **Recordings** tab shows what is recording now, the next 7 days, and recent and failed recordings.
- It warns when a recording needs more tuners than your HDHomeRun has, or would leave none for live TV.
