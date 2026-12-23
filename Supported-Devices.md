## HDHomeRun Tuners

- Any SiliconDust HDHomeRun network tuner with the HTTP API - that is every current model, including:
  - HDHomeRun FLEX 4K, FLEX DUO and FLEX QUATRO
  - HDHomeRun CONNECT DUO and CONNECT QUATRO (ATSC)
  - HDHomeRun DUO and QUATRO (DVB-T/T2, for example on Freeview)
  - HDHomeRun PRIME (CableCARD)
- Older firmware without the tuner status page is read over HDHomeRun's own control protocol instead (TCP port 65001). This happens by itself.
- The plugin only reads from the tuners. Nothing in Apple Home can change a channel or a setting on the device.

## Finding Tuners

- The plugin finds HDHomeRun tuners on your network by itself (a UDP broadcast every 10 minutes), unless you turn this off in the settings.
- A tuner on another subnet or VLAN won't answer the broadcast. Add it under **Devices** with its address.
- If a tuner gets a new address, the plugin follows it, unless an address is set for it under **Devices** (the **Add** button sets one). To let the plugin follow it, leave the address empty and keep only the Device ID.

## Channels DVR

- [Channels DVR](https://getchannels.com) is optional. If you use it, the plugin also shows recordings and online (M3U and TV Everywhere) channels - see [[Channels DVR]].

## Programme Guide

- What's on now and next comes from SiliconDust's guide service, where it covers your area - the same guide the HDHomeRun app shows.
