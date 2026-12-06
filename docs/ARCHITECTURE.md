# Vault architecture

The [sender](../Sender/README.md) reports two ultrasonic distances and changes in its radio signal. The [receiver](../Receiver/README.md) adds its own sensor data, decides the alarm state and commands the display and both buzzers.

```mermaid
flowchart TD
    U[Three ultrasonic sensors] --> F[Filtered distance samples]
    R[Both Wi-Fi receivers] --> C[Local CSI detectors]
    F --> G[Receiver guard controller]
    C --> G
    J[Joystick acknowledgment] --> G
    G --> V[Vault animation]
    G --> B[Receiver buzzer]
    G --> S[ESP-NOW status to sender outputs]
    R --> M[USB telemetry to MATLAB]
```

## Alarm and recovery

```mermaid
stateDiagram-v2
    [*] --> Arming
    Arming --> Armed: 1200 ms grace
    Armed --> AlarmLatched: Confirmed intrusion or CSI event
    Armed --> AlarmLatched: Remote link loss (silent)
    AlarmLatched --> WaitingForClear: Joystick acknowledgment
    WaitingForClear --> Armed: Valid clearance and no active CSI warning
```

The guard arms after 1.2 seconds. At the default 30 cm boundary, an ultrasonic intrusion needs 140 ms of confirming samples. The threshold is adjustable from 10 to 100 cm in 5 cm steps. A calibrated Wi-Fi motion event can also trigger an alarm.

Pressing the joystick silences the sirens. Reopening requires valid readings from all three sensors at least 5 cm beyond the boundary for 600 ms, with no active motion warning. Missing echoes block clearance. If Wi-Fi sensing is disabled, unavailable or still calibrating, the guard can recover on ultrasonic evidence alone.

The animation finishes closing even if you acknowledge early. A new intrusion can reverse reopening. Losing the sender link while armed closes the vault silently.

## Radio and timing

The boards broadcast 68-byte protocol-v4 packets on Wi-Fi channel 1 using ESP-NOW. The sender reports about every 70 ms. Each remote sensor supplies a fresh reading about every 140 ms. The receiver acknowledges a report and sends back the current alarm state.

Boot sessions, sequence numbers and sample ages help reject stale or duplicate measurements. Reported sample age plus time in the receive queue must stay below 350 ms. Packet checks filter messages, but the broadcast has no encryption or cryptographic authentication.

Interrupts capture echo edges. Wi-Fi callbacks copy packets or radio measurements into buffers, and the main loops process them. A full eight-packet queue drops the oldest packet. CSI keeps one pending frame, so a newer frame can replace an unprocessed one.

## Wi-Fi motion detection

Each board compares the normalised amplitudes of 24 Wi-Fi subcarriers with its previous sample. Calibration takes at least 10 seconds and 80 comparisons. The threshold is the larger of a fixed minimum and the baseline mean plus a multiple of its standard deviation.

| Setting | ESP32 firmware | Independent MATLAB detector |
| --- | --- | --- |
| Minimum / noise multiplier | 2% / 2 | 10% / 10 |
| Trigger | One processed score above threshold | Three qualifying comparisons using both instantaneous and smoothed scores |
| Smoothing | Instantaneous score | Exponential average, weight 0.25 |
| Warning hold | 2 seconds | 2 seconds |

Stale CSI resets calibration. MATLAB reads telemetry over USB and has no role in alarm decisions. [MATLAB guide](../MATLAB/README.txt) · [Firmware source guide](CODE_EXPLANATION.md)
