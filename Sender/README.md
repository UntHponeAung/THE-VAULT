# Vault sender

The sender reads two ultrasonic sensors and reports their distances and Wi-Fi motion warnings to the [receiver](../Receiver/README.md) over ESP-NOW. Its red LED and buzzer follow the alarm state.

## Build and upload

Use PlatformIO with the complete `Sender/` project. Run these commands from this directory.

```sh
pio run
pio run -t upload
```

Flash the matching protocol-v4 receiver. If both boards are connected, add `--upload-port YOUR_PORT` to the upload command.

## Try it

After startup, hold **BOOT** to simulate a target 5 cm from both sensors. Release it to return to the selected input mode. Physical readings are the default.

For a serial test, `c` simulates clearance and `h` restores physical readings. Use `p` and `r` to pause and resume transmissions when testing a lost link.

[Wiring and controls](../docs/HARDWARE.md) · [Alarm states](../docs/ARCHITECTURE.md) · [Test results](../docs/TEST_RESULTS.md)
