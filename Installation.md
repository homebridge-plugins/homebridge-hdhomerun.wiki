## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `HDHomeRun` and install the `@homebridge-plugins/homebridge-hdhomerun` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-hdhomerun
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin, with a button to find the HDHomeRun tuners on your network - no account or credentials are needed.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your HDHomeRun tuners *should* be added to your Homebridge instance, with a TV In Use switch and a Poor Reception sensor.
