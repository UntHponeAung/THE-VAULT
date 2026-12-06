# Wiring and controls

Use two classic ESP32 development boards with the `esp32dev` PlatformIO configuration. Pin numbers below are GPIO numbers. The HC-SR04 uses trigger and echo pulses, including on pins sometimes labelled RX2 and TX2.

## Ultrasonic sensors and power

Supply each HC-SR04 with 5 V and share ground with its ESP32. Give **each echo its own divider**. Connect echo through 1 kΩ to the GPIO junction, then 2 kΩ from that junction to ground. This gives about 3.33 V at the GPIO for a 5 V echo. Check the supply and resistor values before connecting. A direct 5 V echo exceeds the ESP32 input voltage.

## Receiver pins

| Signal | GPIO or connection |
| --- | --- |
| HC-SR04 trigger / echo | 16 / 17 through divider on echo |
| Passive piezo buzzer | 27, PWM channel 4 |
| Joystick X / Y / button | 34 / 35 / 21, joystick powered from 3.3 V |
| ILI9488 CS / DC / RST / WR | 33 / 32 / 26 / 25 |
| Display D0–D3 / D4–D7 | 4, 5, 13, 14 / 18, 19, 22, 23 |
| Display RD | Disabled in configuration (`-1`). Follow the module’s wiring requirements. |

The display uses a 480×320, 8-bit parallel interface. Check power and backlight requirements for the actual module. The buzzer outputs are for passive piezos. Higher-current buzzers need a suitable driver.

## Sender pins

| Signal | GPIO or connection |
| --- | --- |
| Sensor 1 trigger / echo | 16 / 17 |
| Sensor 2 trigger / echo | 18 / 19 |
| Red LED | 25 with a series resistor (1 kΩ on the prototype) |
| Passive piezo buzzer | 27, PWM channel 4 |
| Built-in BOOT | 0, active low |

## Controls

On the receiver, a short joystick press acknowledges an alarm or toggles diagnostics when idle. Hold for one second to open settings. Up/down selects a setting, left/right changes it, and pressing saves it. Hold at startup to recalibrate the joystick.

On the sender, hold **BOOT** after startup to simulate 5 cm on both sensors. Releasing it restores the selected mode. The LED blinks briefly when healthy, flashes during an alarm, stays on while waiting for clearance, and gives a faster periodic blink after link loss.

| Sender serial command | Action |
| --- | --- |
| `h` | Restore physical sensors (startup default) |
| `1`, `2`, `t` | Simulate intrusion on sensor 1, sensor 2 or both |
| `c`, `i`, `d` | Simulate clearance, invalid readings or a repeating demo |
| `p`, `r` | Pause or resume transmission |
| `m`, `n` | Start or stop CSI telemetry |
| `?` | List commands |

Close the serial monitor before opening the same USB port in MATLAB. [Receiver build](../Receiver/README.md) · [Sender build](../Sender/README.md)
