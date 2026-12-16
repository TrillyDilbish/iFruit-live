<p align="center">
  <img src="media/ifruit.png" width="76" alt="">
</p>
<h1 align="center">iFruit Live</h1>
<p align="center">
  Control your devices, lights, music, and cameras from the in-game phone or your iPhone.<br>
  A Windows companion for <a href="https://github.com/viper-mods/mod-viper-phone-os">VIper Phone OS</a> in single-player.
</p>

## High Tide

Open **High Tide** from the home screen. Venty and Peak Pro each have a tab, so you can check one device without losing the connection to the other.

<p align="center">
  <a href="media/open-high-tide.gif"><img src="media/open-high-tide.gif" width="31%" alt="Open High Tide from the VIper home screen and switch between the two device tabs"></a>
  <a href="media/venty.gif"><img src="media/venty.gif" width="31%" alt="Connect Venty, enable controls, confirm heating, then turn the heater off"></a>
  <a href="media/peak-pro.gif"><img src="media/peak-pro.gif" width="31%" alt="Connect Peak Pro, confirm the Sunset profile, watch the session countdown, then stop"></a>
</p>
<p align="center">
  <a href="media/open-high-tide.gif">Open High Tide</a> &nbsp; · &nbsp;
  <a href="media/venty.gif">Venty</a> &nbsp; · &nbsp;
  <a href="media/peak-pro.gif">Peak Pro</a>
</p>

*Captured directly from the VIper phone renderer outside the game. Both devices were simulated. The `LIVE` indicator reflects the test connection.*

### What the dials show

- **Venty** displays the target temperature and time in the current mode. Confirming **Start heating** brings up the active target, Boost, and Superboost.
- **Peak Pro** displays the chamber temperature during preheating. Once the session starts, the dial becomes a countdown. The chamber reading and target stay visible below it.

Each new connection starts locked. Check the readings against the device before enabling controls. The start prompt defaults to **Cancel**.

> [!IMPORTANT]
> **Closing the phone or disconnecting leaves the heater unchanged.** Keep the device in sight. Use **Turn heater off** on Venty or **Stop session** on Peak Pro and check the physical device.

## Using the phone

Open the in-game phone, then press <kbd>Tab</kbd> or <kbd>Y</kbd> to enter VIper. Use the arrow keys or D-pad to move, <kbd>Enter</kbd> or <kbd>A</kbd> to select, and <kbd>Backspace</kbd> or <kbd>B</kbd> to go back. In High Tide, <kbd>Q</kbd> and <kbd>E</kbd> switch devices.

On iPhone, the paired web app connects to the Windows companion over private Wi-Fi. The game and iPhone use separate Bluetooth sessions. Disconnect a device on one before moving it to the other.

<details>
<summary><strong>More on iPhone · Spotify, Home Assistant, and Frigate</strong></summary>

<p align="center">
  <img src="media/spotify.png" width="31%" alt="Spotify demo player with Glass Harbor by Palma">
  <img src="media/home.png" width="31%" alt="Home Assistant demo showing rooms and light levels">
  <img src="media/frigate.png" width="31%" alt="Frigate demo with four fictional camera views">
</p>

The iPhone demo above uses sample media and fictional rooms and cameras. With a paired PC, Spotify controls desktop playback, Home Assistant manages selected lights, and Frigate opens approved snapshots or live feeds on demand.

</details>

---

**Project preview** · This repository contains only the README and its media.
