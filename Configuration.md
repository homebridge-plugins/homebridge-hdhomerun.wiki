⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "HDHomeRun",
   "platform": "HDHomeRun"
}
```

- ⚠️ The `"platform": "HDHomeRun"` line **must not** be changed
- No credentials are needed - the plugin finds HDHomeRun tuners on your network by itself. Add a device under `devices` only to name it, change its switches, or reach one on another subnet by its address.

## Optional Settings

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `appleHome` | `string` | `matter` | Matter needs Homebridge 2.3+ with "Enable Matter" on for this plugin's bridge, and iOS/tvOS 27+ for watts. For Matter only, run the plugin as a child bridge with HAP off and add it to the Home app with its Matter code. Without Matter, HomeKit is used. Changing this means adding the accessories to the Home app again, and their automations. |
| `homekitLayout` | `string` | `combined` | TV In Use covers the HDHomeRun tuners, Channels DVR online channels and recordings in one switch. |
| `discovery` | `boolean` | `true` | Also follows a device to a new address. Turn off to use only the devices listed. |
| `pollSeconds` | `number` | `5` | Check tuners every (seconds) |
| `guide` | `boolean` | `true` | Uses the guide the HDHomeRun app shows, where SiliconDust has one for your area. |
| `logSessions` | `boolean` | `true` | Log each channel watched |
| `keepDays` | `number` | `400` | Keep statistics for (days) |

## TV In Use switch (`combined`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | `TV In Use` | Name |
| `includeRecordings` | `boolean` | `true` | Recordings turn it on too |
| `sensorType` | `string` | `switch` | Show as |
| `onDelaySeconds` | `number` | `30` | Skips channel surfing and quick checks. |
| `offDelaySeconds` | `number` | `120` | Rides over channel changes and gaps between programmes. |

## Estimated energy (`energy`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `idleWatts` | `number` | `3` | The HDHomeRun has no power meter, so this is an estimate. Measure it with a smart plug to make it exact. |
| `tunerWatts` | `number` | `1` | Extra per busy tuner (watts) |
| `onlineStreamWatts` | `number` | `0` | Optional: add the draw of whatever plays online channels. The HDHomeRun uses nothing for them. |
| `pricePerKwh` | `number` | - | Optional, in your currency (e.g. 0.30 for 30c/kWh): the dashboard shows the cost. |

## Channels DVR (`channelsDvr`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `enabled` | `boolean` | `true` | Use Channels DVR (recordings and online channels) |
| `url` | `string` | - | Leave empty if Channels DVR runs on this Homebridge machine; it is found by itself. |
| `homekit` | `boolean` | `true` | Switches for the channels Channels DVR streams from your M3U (and other online) sources, which the HDHomeRun never sees. |
| `switchName` | `string` | `Online TV` | The switch is called "(this name) In Use", for example "Online TV In Use". |
| `onlineSwitch` | `boolean` | `true` | "In Use" switch (on while any online channel is watched) |
| `channelSwitches` | `array` | - | Channel numbers as Channels DVR shows them. Each gets its own switch, on while that channel is watched through Channels DVR, from any source. |
| `includeRecordings` | `boolean` | `false` | Recordings turn the switches on too |
| `sensorType` | `string` | `switch` | Show as |
| `onDelaySeconds` | `number` | `30` | Turn on after (seconds) |
| `offDelaySeconds` | `number` | `120` | Turn off after idle (seconds) |

## Web dashboard (`dashboard`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `enabled` | `boolean` | `true` | Serve the dashboard |
| `port` | `number` | `8588` | Port |
| `host` | `string` | `0.0.0.0` | 0.0.0.0 for every network interface, 127.0.0.1 for this machine only. |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### Devices (`devices`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | Shown in HomeKit, the log and the dashboard. Defaults to the device's own name. |
| `host` | `string` | - | IP address or host name. Leave empty to find the device by its ID. |
| `deviceId` | `string` | - | On the label underneath the device. Lets the plugin follow it if its address changes. |
| `homekit` | `boolean` | `true` | Show in HomeKit |
| `sensorType` | `string` | `switch` | Switches turn on and off by themselves; tapping one changes nothing. Occupancy sensors can send Home app notifications. Changing this replaces them in HomeKit, with any automations on them. |
| `tunerSensors` | `boolean` | `true` | One per tuner (Tuner 1, Tuner 2…) |
| `tuners` | `array` | - | Tick the tuners to show in HomeKit. Leave them all unticked to show every tuner. Tuners your HDHomeRun doesn't have are ignored. |
| `anyTunerSensor` | `boolean` | `true` | "In Use" (on while any tuner is streaming) |
| `allBusySensor` | `boolean` | `false` | "All Busy" (on while every tuner is streaming) |
| `onlineSensor` | `boolean` | `false` | "Online" contact sensor |
| `onDelaySeconds` | `number` | `30` | How long a tuner must stream before its switch turns on. Skips channel surfing and quick checks. |
| `offDelaySeconds` | `number` | `120` | How long a tuner must be idle before its switch turns off. Rides over channel changes and gaps between programmes. |
| `poorReceptionSensor` | `boolean` | `true` | An occupancy sensor that comes on when signal quality stays low. Turn on its notifications in the Home app. |
| `poorReceptionThreshold` | `number` | `60` | Poor below signal quality (%) |
| `poorReceptionMinutes` | `number` | `3` | For at least (minutes) |
| `idleWatts` | `number` | - | Overrides the estimate for this HDHomeRun. |
| `tunerWatts` | `number` | - | Per busy tuner (watts) |

### Client names (`clients`)

Names for the devices watching, by IP address. Without one, the plugin uses the reverse DNS name if there is one.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `ip` | `string` | - | IP address |
| `name` | `string` | - | Name |
