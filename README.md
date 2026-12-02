<p align="center">
  <img src="assets/banner.svg" alt="HacNTosh Remote Track Controller" width="100%">
</p>

<h1 align="center">HacNTosh Remote Track Controller</h1>
<p align="center"><strong>Give your Apple TV Siri Remote a second life as a dedicated macOS music controller.</strong></p>
<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.2.1--RC-blue">
  <img alt="Platform" src="https://img.shields.io/badge/platform-macOS-lightgrey">
  <img alt="Language" src="https://img.shields.io/badge/language-Objective--C-orange">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>
<p align="center"><a href="#installation">Installation</a> · <a href="#remote-controls">Controls</a> · <a href="#compatibility">Compatibility</a> · <a href="#troubleshooting">Troubleshooting</a></p>

---

## Overview

HacNTosh Remote Track Controller is a lightweight native macOS menu bar utility that turns a compatible Bluetooth Apple TV Siri Remote into a convenient controller for Apple Music and, in principle, iTunes. It maps the Menu and TV/Screen buttons to previous and next track commands without taking exclusive ownership of the remote.

The project was developed and tested on an Intel-based Hackintosh after discovering that macOS exposed the connected Siri Remote through multiple HID interfaces. Rather than intercepting every Apple Bluetooth device, the controller targets the supported remote's specific Consumer Control interface.

It requires no paid subscription, third-party runtime, kernel extension, cloud service, or changes to SIP or OpenCore. Apple Command Line Tools are required for local compilation.

## Remote controls

| Remote button | Default behavior |
| --- | --- |
| Menu | Previous track |
| TV / Screen | Next track |
| Play/Pause | Not intercepted |
| Volume Up / Down | Not intercepted |
| Siri / microphone | Not intercepted |
| Touch surface / click | Not intercepted |

Menu and TV assignments can be reversed in the application menu. Other controls retain whatever native behavior macOS provides; the utility does not add support for unsupported native controls. Shared HID access also means existing system actions associated with Menu or TV may still occur.

## Features

- Native Objective-C menu bar application using Cocoa and IOKit.
- Direct Bluetooth HID report monitoring for the supported Siri Remote.
- Previous and next track commands addressed to the running music application.
- Pause and resume remote control without quitting.
- Persistent option to swap Menu and TV assignments.
- Manual playback test commands.
- Automatic detection of matching HID interfaces as they connect or disconnect.
- Rising-edge detection and 300 ms per-button debounce to reduce duplicate commands.
- Optional raw button-report diagnostics, disabled by default.
- Strict model and interface matching that excludes ordinary keyboards and mice.
- No embedded personal remote serial number, network requests, or telemetry in the application.

## Menu bar interface

<p align="center"><img src="assets/menu-preview.svg" alt="Illustrated menu bar controls" width="90%"></p>

*Illustration of the implemented menu, not an actual macOS screenshot.*

| Menu item | Purpose |
| --- | --- |
| Enabled / Waiting for remote | Displays the current matching HID interface count. |
| Pause controller | Temporarily disables remote-triggered track commands. |
| Swap Menu and TV directions | Reverses the two button assignments and saves the preference. |
| Test previous track / Test next track | Tests music control independently of Bluetooth input. |
| Log remote button codes | Enables optional raw HID report diagnostics. |
| Open diagnostic log | Opens the local log in TextEdit. |
| Open Input Monitoring settings | Opens the relevant system privacy settings. |
| Quit Remote Track Controller | Stops the utility. |

Manual playback tests remain available when remote input is paused.

## Compatibility

### Supported hardware identification

| Property | Expected value |
| --- | --- |
| Remote family | Original black Siri Remote / Apple TV Remote (first generation) |
| Apple Bluetooth vendor ID | `0x004C` (76) |
| Product ID | `0x026D` (621) |
| Primary HID usage page | `0x000C` (Consumer) |
| Primary HID usage | `0x0001` (Consumer Control) |
| Transport observed in testing | Bluetooth Low Energy |

The product ID and interface are the actual matching criteria. Other Siri Remote generations, infrared-only Apple Remotes and unrelated Bluetooth controllers are not supported by this build unless they expose the matching interface and report format.

### macOS and music player support

| Environment | Status |
| --- | --- |
| Intel Hackintosh, macOS 26.7.3 (as reported by the test machine) | Original v1.2 confirmed working by the operator |
| Public v1.2.1 release candidate | Generalized hardware matching; native compilation and hardware retest pending |
| macOS 10.15 or later | Intended deployment target; not a verified compatibility range |
| Apple Silicon | Intended native build support; unverified |
| Genuine Intel Macs | Unverified |
| Apple Music | Confirmed with original v1.2 |
| iTunes | Included in application selection logic; unverified |
| Spotify, VLC and other players | Not implemented |

The installer produces a native binary for the machine on which it runs, not a universal binary. A working Bluetooth stack is required; this utility does not fix Hackintosh Bluetooth drivers or pairing problems.

## Installation

> **Publication status:** Source and installer uploads are pending. The following instructions apply after those files are published.

### 1. Prerequisites

- A Mac or Hackintosh running macOS with functioning Bluetooth.
- A compatible Siri Remote, charged and available for pairing.
- Apple Command Line Tools. Install them if needed:

```bash
xcode-select --install
```

Complete the Apple installer before continuing. No Homebrew or administrator password is required by this project's installation script.

### 2. Obtain the source

Once the source files have been uploaded to this repository, clone it:

```bash
git clone https://github.com/MrGeque/HacNTosh-RemoteTrackController.git
cd HacNTosh-RemoteTrackController
```

Alternatively, use **Code → Download ZIP** on GitHub, extract the archive and open Terminal in the extracted directory.

### 3. Build and install

Quit any existing instance of Remote Track Controller from its menu bar before running:

```bash
bash Install.command
```

The installer compiles the Objective-C source locally, validates the bundle metadata, applies an ad-hoc signature, backs up an existing installation and opens the newly installed app.

Installation location:

```text
~/Applications/Remote Track Controller.app
```

To launch it again:

```bash
open "$HOME/Applications/Remote Track Controller.app"
```

The local build is not Developer ID signed or notarized. Review the source before running an installer; do not disable Gatekeeper or SIP globally.

### 4. Pair your remote

Open **System Settings → Bluetooth**. For the original black Siri Remote, hold **Menu + Volume Up** for approximately five seconds near the computer and attempt to connect the discovered device. If necessary, disconnect it from a nearby Apple TV first. Pairing behavior can vary with macOS and remote firmware.

The remote may appear under a serial-number-like Bluetooth name. It does not need to be named “Siri Remote” for the controller to identify it.

### 5. Grant permissions

Open **System Settings → Privacy & Security → Input Monitoring** and enable Remote Track Controller if required. On older macOS releases, use **System Preferences → Security & Privacy → Privacy**.

If the app is not listed, add it manually from `~/Applications`. Quit and relaunch after changing permissions.

When macOS requests permission to control Music or iTunes, allow the Apple Events/Automation request. The manual track test is a useful way to trigger and verify this permission. Check **Privacy & Security → Automation** if playback commands fail.

### 6. Test playback

Open Apple Music and start a playlist. Look for the controller icon in the menu bar. A typical connected status is `Enabled — 1 HID interface(s)`.

First run **Test next track** and **Test previous track** from the application menu. Then press the remote's Menu and TV buttons. If the buttons are reversed from your preference, use the swap option.

## Start automatically at login

Open **System Settings → General → Login Items & Extensions** (or the equivalent Login Items settings on your macOS version), add Remote Track Controller under Open at Login, and select the installed app from your user Applications directory.

The application does not install a launch daemon or automatically register itself as a login item.

## Technical architecture

```mermaid
flowchart TD
    A[Siri Remote via Bluetooth LE] --> B[macOS HID subsystem]
    B --> C[IOHIDManager: model and interface filter]
    C --> D[Input report callback]
    D --> E{Recognized report 0xFA?}
    E -->|No| F[Ignore report]
    E -->|Yes| G[Rising-edge detection and debounce]
    G --> H{Menu or TV?}
    H -->|Other button| F
    H -->|Menu or TV| I[Apply user direction preference]
    I --> J[Serial AppleScript dispatch queue]
    J --> K[Running Apple Music or iTunes]
```

### Device filtering

The controller accepts only vendor `0x004C`, product `0x026D`, usage page `0x0C`, usage `0x01`. This prevents the earlier issue where Apple keyboards and mice were incorrectly accepted as remote candidates.

The app uses non-exclusive HID access and listens to device matching and removal notifications. It does not seize the device, replace Apple drivers, or inject global keyboard events.

### Button decoding

The decoder accepts the two-byte input representation `FA XX` with report ID `0xFA` or `0`, and the one-byte payload representation `XX` with report ID `0xFA`.

| Field | Value |
| --- | --- |
| Button report identifier | `0xFA` |
| Menu bit mask | `0x20` |
| TV bit mask | `0x01` |
| Released state | `0x00` (when no buttons are held) |

Only rising edges of the two supported button bits dispatch track commands. Other bits are not mapped. The controller applies a 300 ms debounce interval separately to each mapped button.

Example report sequence:

```text
FA 20  -> Menu pressed
FA 00  -> Buttons released
FA 01  -> TV pressed
FA 00  -> Buttons released
```

### Music dispatch

The application checks whether Apple Music (`com.apple.Music`) or iTunes (`com.apple.iTunes`) is already running. It sends an application-specific AppleScript `previous track` or `next track` command using `/usr/bin/osascript` on a serial background dispatch queue. It does not automatically launch a music player when neither is running.

## Troubleshooting

### Remote is not detected

Check Bluetooth settings and wake the remote. Verify that macOS exposes the expected HID interface:

```bash
hidutil list
```

Look for product ID `0x26d` with usage page `12` and usage `1`. If the remote is connected by Bluetooth but does not expose that interface, the controller cannot receive its button reports. Resolve the Bluetooth/HID connection first.

### Manual menu tests work but remote buttons do not

This indicates that music dispatch works but does not establish that remote HID input is available. Confirm the matching interface, Input Monitoring permission and the controller's status. Enable **Log remote button codes**, then press Menu and TV individually.

```bash
tail -n 30 -F "$HOME/Library/Logs/RemoteTrackController-v1.2.1.log"
```

Press Control-C to stop following the log. Expected diagnostic lines can include:

```text
BUTTON REPORT id=0xfa len=2 bytes=fa 20
MENU -> previous
BUTTON REPORT id=0xfa len=2 bytes=fa 01
TV -> next
```

The actual byte representation may vary. These are examples, not a guaranteed trace.

### Manual tests also fail

Ensure Apple Music or iTunes is running, check Automation permission and inspect the log for AppleScript exit status or errors. Confirm that playback can be controlled from the music application itself.

### Installer fails

Check Apple Command Line Tools and confirm that `Install.command`, `src/main.m` and `src/Info.plist` are present. Ensure the existing controller is closed. Record the actual compiler or signing error when reporting a problem.

### Native controls behave unexpectedly

The utility does not claim exclusive HID access. It cannot guarantee suppression of the system's original Menu or TV actions, and native volume, touch and microphone functionality depends on macOS. Pause or quit the utility to compare native behavior.

## Privacy and security

The application performs its music control locally. It does not implement telemetry, a network client, or a cloud dependency. The model/interface filter is designed to avoid keyboard and mouse report capture.

Raw report logging is off by default, but startup events, track commands and errors are still logged locally. Logs can contain timestamps and interface diagnostics. Before posting troubleshooting output publicly, remove serial numbers, Bluetooth addresses, usernames and unrelated device information. Repository badges load from an external badge service when viewed; they are not part of the macOS application's runtime.

## Uninstallation

Quit the app and remove it from Login Items if you added it. Move `~/Applications/Remote Track Controller.app` to the Trash. Optionally remove its local diagnostic log and any installation backups after checking that they are no longer needed. You may also remove the app's Input Monitoring and Automation permissions through System Settings.

## Project layout

Expected layout after the source package has been uploaded:

```text
HacNTosh-RemoteTrackController/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── Install.command
├── .gitignore
├── assets/
│   ├── banner.svg
│   └── menu-preview.svg
└── src/
    ├── main.m
    └── Info.plist
```

## Development history

- **v1.0:** Initial menu bar controller and Apple Music dispatch.
- **v1.1:** Expanded HID diagnostics and direct report monitoring; exposed the incorrect generic device selection.
- **v1.2:** Hardware-specific matching and button decoding confirmed working on the original test setup.
- **v1.2.1 RC:** Removes unit-specific identifiers, restricts matching to the supported model/interface, separates source from installer and disables raw diagnostics by default. Public candidate retest pending.

## Roadmap

Potential future work includes testing additional macOS releases and Apple Silicon, adding support for other Siri Remote generations, distributing notarized builds, optional mappings for other music players, and improving device-level diagnostics. These are proposed enhancements, not currently implemented features.

## Contributing

Issues, compatibility reports and pull requests are welcome. When reporting a problem, include the macOS version, processor architecture, remote model and product ID, whether manual playback tests work, and a short redacted diagnostic excerpt. Do not include personal hardware identifiers or full keyboard/mouse input logs.

Please keep changes model-specific and avoid broad device interception. New mappings should be tested for press, release, long hold, rapid presses, disconnect/reconnect and coexistence with native controls.

## Credits and license

Maintained by [MrGeque](https://github.com/MrGeque) under the HacNTosh project name.

Protocol reference: [open-appleremote protocol notes](https://github.com/a-funk/open-appleremote/blob/main/docs/PROTOCOL.md).

Released under the [MIT License](LICENSE). Apple, Apple TV, Siri, macOS, iTunes and Apple Music are Apple trademarks. This independent project is not affiliated with or endorsed by Apple Inc.

---

<p align="center"><strong>Made for people who want a simpler way to control their music.</strong></p>
