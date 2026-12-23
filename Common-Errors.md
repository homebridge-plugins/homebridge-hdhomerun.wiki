Here are some of the common problems you may experience with the plugin and how to resolve them.

### No HDHomeRun Is Found

The plugin finds tuners with a broadcast on your local network.

* Check the tuner is on the same network (and subnet) as Homebridge.
* If it is on another subnet or VLAN, or Homebridge runs in Docker without host networking, add it under **Devices** with its address.
* Use **Search** or **Test** on the plugin's **Settings** tab in the Homebridge UI to check the plugin can reach it.

### "Unreachable" in the Log

The plugin could not reach a tuner. Its switches turn off after the turn-off delay, and its Online sensor (if you turned it on) opens.

* Check the tuner is powered on and connected.
* If its address changed, update it under **Devices**. If no address is set there and discovery is on, the plugin finds the new one by itself.

### "Dashboard Could Not Listen on Port 8588"

Something else on the machine already uses port 8588.

* Set a different port under **Dashboard**, or turn the standalone dashboard off. The Homebridge UI tab still works.

### No Watts on the TV In Use Tile

* Watts need Homebridge `v2.3` or above, **Enable Matter** on for the plugin's bridge, and iOS/tvOS `27` or above - see [[Apple Home and Matter]].
* The log says why the plugin is using HomeKit instead of Matter.
* With **Separate switches**, watts need the **Matter only** connection.

### "Could Not Save State.json"

The plugin could not write to the Homebridge storage folder, for example because the disk is full or read-only. It keeps working, but the dashboard's statistics won't be saved.

* Free up space, or check the folder's permissions.

### Clear Cache

To remove a single HDHomeRun accessory from the Homebridge cache:

* In the Homebridge UI, open **Settings**.
* In the **Accessories** section, click **Remove Individual Accessories**.
* Find the accessory you want to remove, and remove it.
* Homebridge restarts, and the plugin adds the accessory again as if it was new.
