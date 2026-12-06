# Firmware source guide

To follow one alarm, start in the receiver’s main loop, follow a sensor reading into the guard, then see how the display and sender respond.

## Receiver

| File | What to look for |
| --- | --- |
| [main.cpp](../Receiver/src/main.cpp) | `setup()` restores settings and starts the hardware. `loop()` services wireless input, sensing, controls, animation and display updates. |
| [security.cpp](../Receiver/src/security.cpp) | Filters local distance readings, tracks the guard state and updates the vault animation and sound. |
| [wireless.cpp](../Receiver/src/wireless.cpp) | Validates remote measurements, runs the receiver’s Wi-Fi detector and publishes alarm status. |
| [display.cpp](../Receiver/src/display.cpp) | Draws the diamond, shutters, settings and diagnostics. |
| [firmware.h](../Receiver/src/firmware.h) | Defines pins, packet layout, timing constants and shared types. |

Echo interrupts capture the start and end of each pulse. With two readings available, the filter uses the larger distance. With three, it uses the median. The guard tracks validity separately so a missing echo cannot count toward clearance. Acknowledging changes the alarm state while the animation finishes sealing. [State diagrams and thresholds](ARCHITECTURE.md)

## Sender

| File | What to look for |
| --- | --- |
| [main.cpp](../Sender/src/main.cpp) | Schedules sensing, radio reports and output updates. |
| [sensors.cpp](../Sender/src/sensors.cpp) | Alternates two ultrasonic pings, selects physical or test input and drives the LED and buzzer. |
| [wireless.cpp](../Sender/src/wireless.cpp) | Sends sample reports, processes receiver acknowledgments and tracks local Wi-Fi changes. |
| [firmware.h](../Sender/src/firmware.h) | Defines the sender pins, sensor types and matching packet layout. |

Each report carries a sequence number for each sensor. Repeated packets cannot turn one measurement into several confirmations. The receiver sends its alarm state back, and the sender uses that reply to update its outputs. [Wiring and serial controls](HARDWARE.md)

## MATLAB

[Capture](../MATLAB/capture_csi.m) streams selected amplitudes over USB. The [parser](../MATLAB/parse_csi_line.m) checks each row, the [detector](../MATLAB/csi_motion_step.m) updates the score, and [analyse_csi](../MATLAB/analyse_csi.m) replays a saved capture. The [test script](../MATLAB/test_csi_motion.m) uses controlled inputs. [Run the MATLAB tools](../MATLAB/README.txt)
