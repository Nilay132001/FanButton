# FanButton

A menu bar fan control for an M5 Pro MacBook Pro. Click the fan icon to see live CPU and GPU temperatures and each fan's speed, set a fan speed with a slider, or pick **Boost fans** or **Automatic (macOS)**.

FanButton does not talk to the fans itself. It is a small SwiftUI front end for [ThermalForge](https://github.com/ProducerGuy/ThermalForge), a third-party command-line tool that does the actual fan control. You need ThermalForge installed for FanButton to do anything.

## Features

- Live CPU and GPU temperatures (the hottest `TC`/`Tp` and `TG`/`Tg` sensors, the same families ThermalForge's own safety check watches) and each fan's speed and mode (Auto or Manual).
- A fan speed slider in 100 rpm steps, from the last automatic speed up to the slowest fan's maximum.
- **Boost fans** (full speed) and **Automatic (macOS)** (hand control back to macOS).
- **Pop out as widget**: a small floating window with the temperatures and fan speeds. Drag it anywhere; it stays on top, shows on every Space, and comes back where you left it the next time FanButton starts.
- Errors from ThermalForge are shown in the panel word for word.
- Readings refresh every 2 seconds, and only while the panel or the widget is open.

## How it works

```mermaid
flowchart LR
    Panel["Menu bar panel"] --> Model["FanModel"]
    Widget["Desktop widget"] --> Model
    Model -->|"status every 2 s"| CLI["thermalforge CLI"]
    Model -->|"set rpm / max / auto"| CLI
    CLI --> Fans["Fans"]
```

- `FanButton.swift` sets up the menu bar item, the popover panel and the floating widget.
- `Views.swift` holds the SwiftUI views for the panel and the widget.
- `FanModel.swift` polls readings while something is on screen, works out the slider range and runs the button actions.
- `ThermalForge.swift` runs the `thermalforge` binary (looked up in `/opt/homebrew/bin` and `/usr/local/bin`) and decodes the JSON from `thermalforge status`.

## Requirements

- An Apple Silicon MacBook Pro. FanButton was built for and tested on an M5 Pro MacBook Pro; it has not been tested on other Macs.
- Xcode Command Line Tools (`swiftc`, `iconutil`).
- [ThermalForge](https://github.com/ProducerGuy/ThermalForge) installed. The project's compatibility list reports both 14-inch and 16-inch M5 Pro MacBook Pros.

## Install

1. Install Xcode Command Line Tools if needed: `xcode-select --install`
2. Install ThermalForge following its [official instructions](https://github.com/ProducerGuy/ThermalForge#install). Its installation uses an administrator password to set up the fan-control service.
3. In Terminal, go into this `FanButton` folder and run `bash build.sh`. It builds the app and copies it into your Applications folder (replacing any existing `/Applications/FanButton.app`).
4. Open **FanButton** from Spotlight (⌘ Space, type "FanButton"), Launchpad or Applications, then click the fan icon in the menu bar.

Run `thermalforge status` to confirm the controller sees your fans.

## Usage

FanButton lives only in the menu bar, so it has no Dock icon while it runs. After you choose **Quit**, open it again the same way from Spotlight or Applications. Opening it while it's already running pops the panel open. To start it with your Mac, add it under System Settings → General → Login Items.

If a button reports an error, the panel shows ThermalForge's exact message; send that along. Keep ThermalForge's own menu bar app in **Default** mode or closed so its profile doesn't change the speed after you press Automatic.

Quit only closes FanButton; choose **Automatic (macOS)** first when you want to release manual control.

## Testing without ThermalForge

Set `THERMALFORGE_PATH` to any executable that answers `status`, `set <rpm>`, `max` and `auto` like ThermalForge does, then start the app binary directly:

```bash
THERMALFORGE_PATH=/path/to/fake-thermalforge FanButton.app/Contents/MacOS/FanButton
```

## Safety

- The slider never goes below the last automatic speed FanButton saw (and never below the fans' hardware minimum), so a manual speed is normally faster than Apple's automatic setting. If the fans were already on a manual speed when FanButton started, the floor is that current speed instead.
- The slider tops out at the slowest fan's maximum, because `thermalforge set` drives every fan.
- ThermalForge adds its own safety check: if a critical sensor reaches 95°C while a manual speed is holding the fans too low, it forces them to maximum.
- ThermalForge's 15-second reset to Apple defaults applies only when ThermalForge's own app stops. Speeds that FanButton sets through the `thermalforge` command stay in place if FanButton quits or crashes, until you press **Automatic (macOS)**.
- So before quitting FanButton, press **Automatic (macOS)**.

## Design notes

[docs/superpowers/specs/2026-09-23-own-fan-helper-design.md](docs/superpowers/specs/2026-09-23-own-fan-helper-design.md) and its [implementation plan](docs/superpowers/plans/2026-09-23-own-fan-helper.md) describe a possible FanButton-owned fan helper that would replace ThermalForge. It is not implemented; the current app uses ThermalForge.

## Credits

Fan control is done entirely by [ThermalForge](https://github.com/ProducerGuy/ThermalForge) by ProducerGuy. FanButton is only a menu bar interface on top of its CLI.

## License

[MIT](LICENSE)
