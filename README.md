# BlockingFocus

A small cube for people who lose track of time while they work. Turn it to a side and the countdown starts. When the time is up, it vibrates and tells you to take a break.

There is no start button and no stop button: you control the timer by turning the cube.

## How it works

| Side facing up | What happens |
|---|---|
| Display | Ready. Turn the cube to a timer side to start |
| Timer sides | Countdown of 5, 15 or 30 minutes |
| Fourth timer side | 15 seconds, a short test value for now |
| USB side | A running countdown is paused |

- Turning the cube to a different timer side restarts the countdown with that side's time.
- Turning the display up pauses the countdown. Going back to the same side resumes it.
- **The last 60 seconds are locked:** turning the cube no longer changes anything.
- When the time is up, the cube vibrates and sends the web requests you have set up (IFTTT, webhook or any HTTP address), one after the other.

The button:

- **Short press:** opens Bluetooth pairing for 60 seconds.
- **Hold 5 to 10 seconds, then release:** restarts the device.
- **Hold longer than 10 seconds, or 5 quick taps:** resets it to factory settings.

## Hardware

| Part | Used here |
|---|---|
| Board | Seeed Studio XIAO ESP32-C6, 4 MB flash |
| Display | 1.5" OLED, 128 × 128, SH1107, I2C |
| Motion sensor | LIS3DH; LIS3DSH and MPU-6050/9250 are also detected |
| Feedback | Vibration motor |
| Power | Single-cell LiPo battery, USB |

Pin assignments: [`pins.h`](Code/components/bf_pins/include/pins.h)

## In this repository

| Folder | Content |
|---|---|
| [`Code`](Code) | Firmware (ESP-IDF, C). Build steps are in its [README](Code/README.md) |
| [`KiCad_PCB`](KiCad_PCB) | Circuit board, KiCad |
| [`3D`](3D) | Printable enclosure, 3MF |

Ready-made firmware: [Releases](https://github.com/emekulas/BlockingFocus/releases). The source here can be newer than the latest release.

## Good to know

- This is a working prototype, not a finished product.
- Setup is done over USB serial, Bluetooth or the local network. The companion app (SKAPP) is not public at the moment.
- The board and the screen still show the project's earlier name, SmartKraft.

## License

- Firmware: [GPL-3.0](LICENSE). The two shared components `sk_core` and `sk_api` are marked AGPL-3.0-or-later.
- Circuit board: [CERN-OHL-S-2.0](KiCad_PCB/LICENSE)

---

A [RE\*maker](https://remaker.ch) project.
