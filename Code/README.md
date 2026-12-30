# BlockingFocus firmware

ESP-IDF project for the Seeed Studio XIAO ESP32-C6. What the device does is described in the [main README](../README.md).

## Build

Requires [ESP-IDF 5.5.2](https://docs.espressif.com/projects/esp-idf/en/v5.5.2/esp32c6/get-started/index.html).

```bash
cd Code
idf.py build
idf.py -p <PORT> flash monitor
```

`<PORT>` is `/dev/cu.usbmodem*` on macOS, `/dev/ttyACM0` on Linux and `COM3` or similar on Windows. On Windows, `bf_build.bat` does the same; set the ESP-IDF path at the top of the file first.

The serial monitor is also the command line of the device. Type `help` to list the commands.

## Layout

```
main/main.c              start-up order, device name, version, update address
components/
  bf_timer_engine/       countdown states; side-to-minutes table
  bf_face_detector/      which side of the cube is up
  bf_lis3dsh/            motion sensor driver
  bf_display/            OLED driver
  bf_ui/                 screens
  bf_vibration/          vibration motor
  bf_battery/            battery level and charging state
  bf_power/              screen off and power saving
  bf_secure_store/       encrypted storage
  bf_pins/               pin assignments
  sk_core/               shared base: USB, Bluetooth, WiFi, pairing, updates
  sk_api/                outgoing web requests
partitions.csv           flash layout, two firmware slots
ota/                     firmware file and manifest for updates
```

To change the countdown times, edit `s_face_duration_sec` in `components/bf_timer_engine/src/bf_timer_engine.c`.

## Release

1. Set the same version in `version.txt`, in `SK_FW_VERSION` (`main/main.c`) and in `ota/manifest.json`.
2. Build, then copy `build/blocking_focus.bin` to `ota/` and write its SHA-256 into `manifest.json`.
3. Attach `blocking_focus.bin` and `manifest.json` to a GitHub release. The device reads both from the latest release.
