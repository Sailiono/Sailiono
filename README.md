# Hi, I'm Clark Cui

Embedded and industrial systems engineer based in Hefei, Anhui, China.

I build systems from hardware bring-up to application software, algorithms, and verification.

[Portfolio / 个人作品集](https://sailiono.github.io)

[Email / 邮箱](mailto:clarkcui2you@gmail.com): clarkcui2you@gmail.com

我目前在安徽合肥，工作覆盖硬件、STM32/Linux 底层、应用架构、算法、测试平台与工程交付。相比单纯的“功能做出来”，本人更重视通过 HIL、SIL、测量、回放和自动化测试证明其可靠性。

## Engineering profile

| Capability | Public proof |
| --- | --- |
| Flight-estimation algorithms and validation | [Aerakia Flight Algorithms](https://github.com/Sailiono/aerakia-flight-algorithms): portable C99 attitude and navigation estimators (standard/robust Mahony, 15-error-state ESKF), reproducible PC validation, EuRoC and PX4 ULog replay (full STM32H743 flight stack kept private) |
| Hardware-system development | [dpiny RTK Base Station](https://github.com/Sailiono/dpiny-rtk-base-station): isolated power, STM32 + GNSS, dual RS-422, firmware, diagnostics, and bench verification |
| AI-assisted engineering workflow | [Liakia](https://github.com/Sailiono/liakia-ai-embedded-workflow): repeatable build → flash → test → diagnose → evidence → handoff, proven on real STM32 hardware through dpiny |
| Linux and industrial product systems | [Splicia Vision Platform](https://github.com/Sailiono/splicia-vision-platform): completed Linux camera/platform bring-up and diagnostics, plus a clearly marked Phase2 UI and modular architecture concept |
| Open hardware and protocol validation | [SBUS-RS422 Bridge](https://github.com/Sailiono/sbus-rs422-bridge): isolated transparent hardware bridge, browser analyzer, logic-capture analysis, and input/output consistency testing |

## Featured work

### [Aerakia Flight Algorithms](https://github.com/Sailiono/aerakia-flight-algorithms)

Portable, zero-heap C99 flight-estimation algorithms (standard/robust Mahony and 15-error-state ESKF) paired with a reproducible PC validation platform, regression gates, EuRoC MH_01_easy evaluation, and sanitized PX4 ULog replay. The board-level STM32H743 flight stack (drivers, RTOS, and hardware HIL) is maintained privately.

### [dpiny RTK Base Station](https://github.com/Sailiono/dpiny-rtk-base-station) × [Liakia](https://github.com/Sailiono/liakia-ai-embedded-workflow)

Two views of one engineering result. dpiny demonstrates the hardware and firmware system; Liakia extracts the reusable AI-assisted delivery workflow used to build, flash, test, diagnose, document, and hand off that real system.

### [Splicia Vision Platform](https://github.com/Sailiono/splicia-vision-platform)

A privacy-safe, in-progress case study. Completed work covers embedded-Linux camera/platform bring-up, IMX296 topology and RAW-output diagnostics, and migration investigation. The published Phase2 UI and modular architecture are original design concepts; vision algorithms, motion control, closed-loop performance, and production UI are not claimed as completed.

### [SBUS-RS422 Bridge](https://github.com/Sailiono/sbus-rs422-bridge)

An open-source hardware-and-software project that turns a small protocol bridge into a complete verification story: schematic, isolation, selectable polarity, live decoding, generic waveform import, consistency analysis, and a planned hardware-versus-MCU benchmark.

## Technology range

```text
hardware / schematic / interfaces
STM32 / C / C++ / FreeRTOS / DMA / USB / Ethernet
Linux / camera pipelines / OpenCV / Python
serial protocols / GNSS / RTCM / SBUS / RS-422
HIL / SIL / digital twin / replay / automated evidence
JavaScript / TypeScript / Shell / PowerShell / engineering automation
```

## How I work

```text
understand → build → measure → diagnose → verify → document → share
```

I use AI to increase engineering throughput, while keeping hardware measurements, reproducible tests, source review, and human judgment as the acceptance boundary.

Most projects are active engineering work. Safety-critical use always requires independent review and validation for the intended environment.
