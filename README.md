<p align="center">
  <img src="media/ifruit.png" width="76" alt="">
</p>
<h1 align="center">iFruit Live</h1>
<p align="center">
  Control your devices, lights, music, and cameras from the in-game phone or your iPhone.<br>
  A Windows companion for <a href="https://github.com/viper-mods/mod-viper-phone-os">VIper Phone OS</a> in single-player.
</p>

## High Tide

I wanted to be able to pull up the phone in GTA and see what my Venty or Peak Pro is doing without leaving the game. That's what High Tide is for. I can check the temp, see how much time is left on the Peak, or switch between the two without reconnecting either one.

<p align="center">
  <a href="media/open-high-tide.gif"><img src="media/open-high-tide.gif" width="32%" alt="High Tide opens on the iPhone web app and switches from the Peak Pro assembly to the labeled Venty model."></a>
  <a href="media/venty.gif"><img src="media/venty.gif" width="32%" alt="Venty in the web demo moves from idle through heating to ready at 185 °C."></a>
  <a href="media/peak-pro.gif"><img src="media/peak-pro.gif" width="32%" alt="Peak Pro in the web demo moves from idle through preheating to an active session countdown."></a>
</p>
<p align="center">
  <a href="media/open-high-tide.gif">Phone to High Tide</a> &nbsp; · &nbsp;
  <a href="media/venty.gif">Venty</a> &nbsp; · &nbsp;
  <a href="media/peak-pro.gif">Peak Pro</a>
</p>

*I grabbed these GIFs from the web app in demo mode and gave each screen a beat so you can see what changes. The readings are simulated.*

### Reading the session

- **Peak Pro** shows the selected profile, target, and duration. After confirmation, a ring around the model tracks preheating. The countdown starts when the chamber reaches the target.
- **Venty** shows the base target and current mode. During heating, the 3D model lights up and the dial shows the active target. A timer appears when the device detects a draw.

The Windows companion shares device connections across the game and paired iPhone. Check the device readings before starting a session. The start prompt defaults to **Cancel**.

> [!IMPORTANT]
> **Closing the phone or disconnecting leaves the heater unchanged.** Keep the device in sight. Use **Turn heater off** on Venty or **Stop session** on Peak Pro and check the physical device.

## Using the phone

Open the in-game phone and switch to [VIper Phone OS](https://github.com/viper-mods/mod-viper-phone-os). Use the arrow keys or D-pad to move between controls. Select the **Peak Pro** or **Venty** tab to change devices.

On iPhone, the paired web app connects to the Windows companion over private Wi-Fi.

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
