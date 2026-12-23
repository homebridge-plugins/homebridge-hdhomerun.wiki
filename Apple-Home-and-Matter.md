The **Apple Home connection** setting (`appleHome`) chooses how the plugin's accessories reach the Home app.

## The Three Choices

| Setting | What you get |
| --- | --- |
| HomeKit, with TV In Use over Matter (`matter`, the default) | Everything over HomeKit, except TV In Use, which is a Matter outlet with **estimated watts and kWh** |
| Matter only (`matterOnly`) | Everything over Matter, nothing over HomeKit |
| HomeKit only (`homekit`) | Everything over HomeKit, with no watts |

- With **Separate switches**, the default choice shows no watts. Choose **Matter only** to get them.
- Matter needs Homebridge `v2.3` or above, with **Enable Matter** turned on for the bridge this plugin runs on.
- Watts on the Home app tile need iOS/tvOS `27` or above. Earlier versions show the outlet without watts.
- Without Matter, the plugin uses HomeKit, and the log says why.

## Setting Up TV In Use With Watts

1. Run the plugin as a child bridge: **Plugins** → HDHomeRun → ⋮ → **Child Bridge Config**.
2. Turn on **Enable Matter** for that child bridge. Keep HAP on, as the Poor Reception sensor still uses it.
3. Restart Homebridge. The log shows `[Matter] "TV In Use" published with estimated watts and kWh`, and the bridge's Matter pairing code.
4. In the Home app, tap **+** → **Add Accessory**, and scan or enter that Matter code.

- The Matter outlet replaces the HomeKit TV In Use switch, so automations on the old switch need moving to the new one.

![TV In Use with estimated watts](images/tv-in-use-energy.png)

## How the Watts Are Worked Out

- The HDHomeRun has no power meter, so the plugin estimates its draw:
  - **3 W** while it is on, plus **1 W** for each busy tuner, by default
  - both can be set per device, for example from a smart plug reading
  - you can add watts for each online stream, for whatever plays them
- The kWh total only goes up, and carries on over restarts.
- Apple's Energy view lists only certified Matter devices on their own. Bridged accessories like this one count towards the home's total.

## Matter Only

- Run the plugin as a child bridge with **Enable Matter** on and **HAP off**, then add the bridge to the Home app with its Matter code.
- One Matter pairing then covers everything, and it can be shared with Google Home, Alexa or SmartThings too.

| | HomeKit | Matter only |
| --- | --- | --- |
| TV In Use | switch | outlet with estimated watts and kWh |
| Poor Reception | occupancy sensor | occupancy sensor (the Home app may show it as a motion sensor) |
| Online | contact sensor | contact sensor |
| Separate switches | switches | outlets - each HDHomeRun's watts are on its **In Use** outlet only, so the home's total isn't counted twice |

- ⚠️ Changing the Apple Home connection replaces the accessories. Add them to the Home app again, and redo their automations.

## Report Only

- Every switch and outlet only reports what is happening. Tapping one in the Home app changes nothing - it goes back to what is really happening.
