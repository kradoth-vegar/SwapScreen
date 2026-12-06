# SwapScreen

Share one monitor between your PC and a PS5, Xbox, work laptop or another device – and switch with one click.

SwapScreen switches the monitor's input over DDC/CI, moves your windows to your other monitor (which becomes the main display while you play), and puts everything back when you switch again or turn the device off.

## Download

**[Download the latest installer](https://raw.githubusercontent.com/kradoth-vegar/SwapScreen/main/releases/SwapScreen-Setup-3.7.0.exe)** – Windows 10 or 11.

Windows SmartScreen may warn because the installer isn't signed: click **More info → Run anyway**.

After installing, SwapScreen updates itself: it checks for new versions and shows **Update** in the app and in the tray.

## You need
- At least two monitors
- DDC/CI turned on in the monitor's menu (usually on by default)

## Features
- One-click or hotkey switching per device, with windows and the main display moved automatically
- Several devices across several monitors
- Keeps the mouse off monitors that show a device
- Follows monitors that switch input by themselves when a device turns on
- Scenes (input, brightness, volume, picture mode, HDR), game rules, tray quick panel
- Stream Deck plugin with live status, plus macro key commands (`--switch`, `--to-device`, `--to-pc`, `--scene`)

## Stream Deck plugin

**[Download the SwapScreen plugin for Stream Deck](https://raw.githubusercontent.com/kradoth-vegar/SwapScreen/main/streamdeck/SwapScreen.streamDeckPlugin)** – double-click the file to install it. Needs SwapScreen 3.7 or newer and the Stream Deck app 7.1 or newer.

You get four actions in the **SwapScreen** category:
- **Switch device** – switch a monitor between your PC and a device. The key shows what the monitor shows right now (blue = PC, orange = device).
- **Run scene** – runs a scene; the key lights up while the scene is active.
- **Brightness / volume** – up, down or set to a value, per monitor. Hold the key to keep going; the key shows the current level.
- **Game rule on/off** – turns a game rule on or off; the key shows when the game is running.

If SwapScreen isn't running, pressing a key starts it.

