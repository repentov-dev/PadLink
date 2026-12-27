<p align="center"><img src="icon.jpg" width="128" alt="PadLink icon"></p>

<h1 align="center">Silvex Gamepad</h1>
<p align="center"><b>PadLink fork with a Wi-Fi mode for Silvex on the Mac</b></p>
<p align="center">Use a modded Nintendo Switch as a <b>Wi-Fi controller for Silvex on the Mac</b>, or as a USB controller for a <b>Switch 2</b>, a Switch, or a <b>PC</b>.<br>
Use your Hori Split Pad Pro or Joy-Cons, with motion controls.</p>

<p align="center"><img src="docs/screen_home.png" width="640" alt="PadLink home screen"></p>

---

## What it does

| Plug into | Shows up as | Needs on the other side |
|---|---|---|
| **Switch 2 / Switch** | Wired Pro Controller, with motion | "Pro Controller Wired Communication" turned on |
| **Windows / Linux PC** | Xbox controller | Nothing |
| **Steam (any PC)** | Pro Controller, with motion | Nothing |
| **Mac or anything else** | Generic USB gamepad | Nothing |
| **Silvex Gamepad (Mac)** | Wi-Fi gamepad for Silvex | Silvex 2.0 on the Mac with **Silvex Gamepad** enabled |
| **Wii U games in Cemu** | Wii U GamePad: buttons, motion **and touchscreen** | The PadLink PC receiver with `--cemu` |

## Wii U games (Cemu)

<p align="center"><img src="docs/screen_run_cemu.png" width="640" alt="PadLink in Wii U (Cemu) mode"></p>

1. On the PC: download **`PadLink-PC-receiver.zip`**, unzip it and run `python padlink_receiver.py --cemu`
   (for touch on macOS/Linux also `pip install pynput`; Windows needs nothing extra).
2. In Cemu: **Options > Input settings**, Controller API **DSUController**, IP `127.0.0.1`, port `26760`, pick controller 1 and map the buttons. Turn on **Options > Separate GamePad view** for touch.
3. On the Switch: pick **Wii U (Cemu)**. Your buttons, sticks and tilt go to Cemu, and touching the Switch screen touches the GamePad screen.

Tilt the wrong way? Flip **Settings > Tilt axis X/Y/Z** on the Switch.

## Install (2 minutes)

1. Download **`Silvex-Gamepad-sd.zip`** from this fork's [latest release](../../releases/latest).
2. Unzip it to the **root of your SD card**. That gives you `switch/Silvex Gamepad/Silvex Gamepad.nro`.
   - No card reader? Use DBI's *Run MTP responder* (with OpenMTP on a Mac), copy the `switch` folder over, then **close DBI completely**.
3. On the Switch, **hold R while starting any game**. The homebrew menu opens. Pick **Silvex Gamepad**.

You need a Switch running Atmosphère (tested on firmware 16.0.2, Atmosphère 1.11.1).

## Use it

1. Pick what you're plugging into: tap a card or use the D-pad and **A**.
2. Connect a USB-C cable from the Switch to the other device.
3. Play. The screen turns green and shows **Connected**, with your buttons, sticks and tilt live on screen.

<p align="center"><img src="docs/screen_run_switch.png" width="640" alt="PadLink running in Switch 2 mode"></p>

| | |
|---|---|
| **Stop** | Hold **+** and **–** together for 2 seconds, or tap **Stop** |
| **HOME** | Hold **–** and click the **right stick** |
| **Capture** | Hold **–** and click the **left stick** |
| **Motion** | Keep the Switch still for 1.5 s after starting. With a Split Pad Pro (it has no motion sensor) PadLink uses the console's own sensor, so you tilt the whole Switch. |

Everything else (motion source, tilt direction, gyro sensitivity, latency, Xbox button layout, start automatically) is under **Settings** in the app.

### Switch 2 setup (once)
On the Switch 2: **System Settings › Controllers & Accessories › Pro Controller Wired Communication › On.**

### Silvex Gamepad on the Mac (this fork)
1. In Silvex on the Mac, turn on **Silvex Gamepad** and start the game.
2. On the Switch, open **Silvex Gamepad** and pick the **Silvex Gamepad** card (it starts there automatically).
3. Keep the Switch and the Mac on the same Wi-Fi. No cable and no PC receiver are needed.
4. If the Switch cannot find Silvex, put the Mac's IP address in `switch/Silvex Gamepad/mac_ip.txt` (one line) and restart the mode.

The fork's **Silvex Gamepad** card uses UDP port `47112`. The **Wii U (Cemu)** mode still uses the original `PadLink-PC-receiver.zip` on the PC with `--cemu`.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Couldn't start" | Close DBI, Goldleaf, Tinfoil or anything else that uses the Switch's USB port, then try again. |
| Switch 2 doesn't react | Check that Pro Controller Wired Communication is on. Unplug and plug the cable back in. |
| Tilt goes the wrong way | Settings › Tilt axis X / Y / Z › Inverted. |
| Something acts up | Settings › Latency › Standard. |
| It crashed | Send `switch/padlink/padlink.log` and the newest file in `atmosphere/crash_reports/` with your issue. |

Don't press the Switch's own HOME button while playing: it pauses PadLink.

## Build it yourself

With [devkitPro](https://devkitpro.org/wiki/Getting_Started) (`switch-dev`) installed:
```
git clone https://github.com/<you>/PadLink && cd PadLink
make
```
Every push builds automatically on GitHub Actions. Pushing a tag like `v1.0.0` publishes a release with the zips.

## How it works

PadLink runs as a normal homebrew app (not a background sysmodule), so it can't break your other sysmodules and it's gone once you quit. It uses the Switch's USB-device mode (`usb:ds`) to present a standard controller: the Pro Controller USB protocol, XInput, or USB HID. Wi-Fi mode only uses normal network sockets.

*Not affiliated with Nintendo or Microsoft. Use at your own risk.*

MIT License.
