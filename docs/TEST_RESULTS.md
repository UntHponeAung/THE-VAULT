# Hardware test results

Unt Hpone Aung tested the assembled vault on 14 October 2026 in an air-conditioned bedroom. The alarm boundary was 30 cm with sound enabled. A MacBook powered the receiver and a power bank powered the sender. The log lists no local changes and gives no commit ID. [Watch the demo](https://youtube.com/shorts/hcL8IggtzgA)

![Assembled vault electronics used for the physical test](../images/setup.jpg)

## Uploads

Both PlatformIO logs reported a successful flash, verified write hashes and a reset on two ESP32-D0WD-V3 boards. The logs cover programming the boards. The bench observations below come from the tester’s checklist.

| October 14 upload | Receiver | Sender |
| --- | ---: | ---: |
| Static RAM | 48,948 bytes | 45,812 bytes |
| Program flash | 826,037 bytes | 752,249 bytes |
| Image written | 832,608 bytes | 758,832 bytes |
| Build and upload time | 25.25 s | 51.38 s |

## Physical checks

The tester marked all 18 checklist entries as passes. These are the behaviours grouped by the original test IDs.

| Checks | Behaviour recorded |
| --- | --- |
| T01–T04 | Startup and arming, then intrusion at the local sensor and each of the two remote sensors. |
| T05–T09 | Alarm stayed latched after target removal. Early acknowledgment silenced the alarm while sealing completed. Close targets or invalid echoes blocked recovery. Confirmed clearance allowed reopening. |
| T10–T12 | A fresh intrusion reversed reopening. Monitoring continued in settings. Muting silenced the buzzers while the shutters still closed. |
| T13–T14 | Losing the sender link sealed the vault silently. A sender already sounding an alarm kept that state after losing the receiver. |
| T15–T16 | The checklist records triggers attributed to each board’s Wi-Fi detector. |
| T17–T18 | The sender BOOT test reported 5 cm on both remote sensors. Receiver settings survived a restart. |

The record gives no per-event cause traces for the individual detector trials. On a repeat, log the displayed cause for each sensor. If two detectors trigger together, record a combined event.

## Stationary Wi-Fi trial

During five minutes intended as a stationary baseline, the system alarmed once and the tester noted moving their hands. Recorded thresholds were 17.29, 19.09 and 26.36 after recalibration. That short run with movement cannot establish a false-alarm rate or detection range. [Software validation](VALIDATION.md)
