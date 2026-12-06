# Software validation

A Linux review on 15 October 2026 checked the firmware with builds, mocked hardware and static analysis. The [physical test record](TEST_RESULTS.md) covers a separate run with the assembled boards.

## Recorded checks

| Check | Result in the original review |
| --- | --- |
| Host firmware tests | The original suite passed 8,618 assertions but missed timing faults. Added cases reproduced a fresh callback rejected by an older clock snapshot, a 410 ms stale sample triggering an alarm, and 560 ms of history counted as 600 ms of clearance. The reviewed firmware passed 9,557 assertions. |
| PlatformIO | Both boards compiled and linked. After the name change the receiver was rebuilt and the host tests passed again. The sender was unchanged and was last built before the rename. |
| MATLAB | MISS_HIT 0.9.44 passed all five scripts in MATLAB R2019b language mode. The review recorded no MATLAB runtime or live capture. |
| Formatting | All 17 C++ files passed clang-format 18.1.8 in the original package. |

The host count includes repeated assertions within scenarios. The public checkout contains the firmware and MATLAB scripts. The original C++ mock harness and review reports are outside this release.

## Recorded build size

PlatformIO Core 6.2.0 used `espressif32@6.9.0`, Arduino ESP32 2.0.17 and, on the receiver, `TFT_eSPI@2.5.43`.

| Build | Static RAM | Program flash |
| --- | ---: | ---: |
| Receiver before and after rename | 48,948 bytes | 826,181 bytes |
| Sender before rename | 45,812 bytes | 752,329 bytes |

The figures are build-time allocations. The receiver also allocates a 400×272 four-bit display buffer at startup. Runtime peak memory and worst-case alarm latency still need measurements.

## Run from this checkout

From the repository root, build both PlatformIO projects.

```sh
pio run -d Receiver
pio run -d Sender
```

In MATLAB R2019b or later, set the current folder to `MATLAB/` and run the included tests and sample replay.

```matlab
test_csi_motion
result = analyse_csi("data/example_unlabelled.csv");
```

The [sample capture](../MATLAB/data/example_unlabelled.csv) has no movement labels. It can exercise the processing code. Measuring detection accuracy or false alarms requires a labelled recording. [MATLAB instructions](../MATLAB/README.txt)
