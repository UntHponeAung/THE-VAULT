# THE-VAULT

Two ESP32 boards guard an animated diamond on a small LCD. Bring your hand near one of the three ultrasonic sensors and the diamond retracts, the shutters close and both buzzers can sound. The project, inspired by *Lupin*, also experiments with motion sensing from changes in the Wi-Fi signal. [Watch the demo](https://youtube.com/shorts/hcL8IggtzgA)

## How the vault responds to an intrusion

The sender reports two distances and its Wi-Fi motion warning. The receiver combines those with its own readings and controls the alarm. Press the joystick to silence the buzzers. The diamond stays hidden until the sensors report clearance.

```mermaid
flowchart TD
    accTitle: How the vault responds to an intrusion
    accDescr: The receiver combines local sensing with reports from the sender. An intrusion sounds the alarm, while a missing radio link seals the vault silently. Acknowledgment and confirmed clearance allow the diamond to return.
    sender["Sender checks two ultrasonic sensors<br/>and changes in the Wi-Fi signal"] -->|ESP-NOW| guard{"What does the armed<br/>receiver detect?"}
    local["Receiver checks one ultrasonic sensor<br/>and its own Wi-Fi signal"] --> guard
    guard -->|Confirmed intrusion| alarm["Seal the on-screen vault<br/>and sound the alarm"]
    guard -->|Sender link lost| fault["Seal the vault silently"]
    alarm --> ack["Press the joystick to acknowledge"]
    fault --> ack
    ack --> clear["Keep the vault closed until all three distances<br/>are clear and no motion warning is active"]
    clear --> rearm["Re-arm and reveal the diamond"]
    rearm --> guard
```

## Build and run

Wire two classic ESP32 development boards using the [pin map](docs/HARDWARE.md). Each HC-SR04 echo needs a voltage divider before the ESP32 input. With PlatformIO installed, run these commands from the repository root.

```sh
pio run -d Receiver
pio run -d Sender
pio run -d Receiver -t upload
pio run -d Sender -t upload
```

If both boards are plugged in, add `--upload-port YOUR_PORT` to select the correct board for each upload. Power both boards and hold them still for at least 10 seconds of usable radio traffic to calibrate Wi-Fi sensing. The ultrasonic guard has a separate 1.2-second arming delay.

## Project guides

- [Hardware and controls](docs/HARDWARE.md) — wiring, joystick, buzzer and sender test modes.
- [Architecture](docs/ARCHITECTURE.md) and [code guide](docs/CODE_EXPLANATION.md) — alarm states, radio messages and display updates.
- [Physical trials](docs/TEST_RESULTS.md) and [software validation](docs/VALIDATION.md) — what was observed on hardware and what was checked with test inputs.
- [MATLAB instructions](MATLAB/README.txt) — record radio measurements over USB and compare them with an independent detector.

Wi-Fi sensing detects changes along the radio path. Room coverage and detection range have yet to be measured. The boards use unencrypted, unauthenticated ESP-NOW broadcast.
