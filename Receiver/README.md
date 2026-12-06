# Vault receiver

The receiver runs the alarm logic, reads the local ultrasonic sensor and controls the diamond shown on the LCD. It receives the other two distance readings over ESP-NOW.

## Build and upload

Use PlatformIO with the complete `Receiver/` project. Run these commands from this directory.

```sh
pio run
pio run -t upload
```

Flash the matching protocol-v4 [sender](../Sender/README.md). If both boards are connected, add `--upload-port YOUR_PORT` to the upload command.

## Try it

With both boards linked and the guard armed, bring a hand near the local sensor. Press the joystick to acknowledge the alarm, then move your hand away. The diamond returns once all three sensors report clearance and any motion warning has ended.

[Wiring and controls](../docs/HARDWARE.md) · [Alarm states](../docs/ARCHITECTURE.md) · [Test results](../docs/TEST_RESULTS.md)
