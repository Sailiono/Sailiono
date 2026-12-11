# Hi, I'm Clark Cui (崔云龙)

eVTOL flight control hardware/firmware & airworthiness systems engineer based in Hefei, China.

- Website / 个人主页: [cuiyl.com](https://cuiyl.com)
- Email / 邮箱: [hi@cuiyl.com](mailto:hi@cuiyl.com)

目前从事载人 eVTOL 飞控嵌入式软硬件开发与型号适航系统工程，涉及多旋翼与全倾转旋翼两类构型，日常负责自研机载及配套硬件的需求分解、硬件方案、底层固件开发与适航符合性对接。相比单纯“把功能做出来”，更重视通过 HIL、SIL、测量、回放和自动化测试验证可靠性。

## Engineering focus & public proof

| Focus | Public proof |
| --- | --- |
| Flight-estimation algorithms & SIL replay | [Aerakia Flight Algorithms](https://github.com/Sailiono/aerakia-flight-algorithms): portable zero-heap C99 attitude and navigation estimators (standard/robust Mahony, 15-error-state ESKF) with deterministic PC validation and EuRoC / PX4 ULog replay |
| Embedded automation & AI-assisted workflow | [Liakia](https://github.com/Sailiono/liakia-ai-embedded-workflow): repeatable STM32 build → flash → bench test → diagnose → evidence → handoff loop |
| Cross-stack system architecture | [Domikia](https://github.com/Sailiono/domikia): contract-first self-hosted smart energy & mobility gateway pairing a Go BFF with native iOS and HarmonyOS clients |
| 4-layer hardware design & DRC audit | [Halokia](https://github.com/Sailiono/halokia-stm32-4l-hw): 10-sheet hierarchical KiCad 10 STM32 controller schematic with quantified 4-layer decoupling remediation (R1–R4) and negative-control DRC evidence |
| Hardware-to-firmware & bench verification | [dpiny RTK Base Station](https://github.com/Sailiono/dpiny-rtk-base-station): STM32F407 + UM982 GNSS base station with isolated power, dual RS-422, diagnostics, and automated bench tests |
| Open hardware & protocol diagnostics | [SBUS-RS422 Bridge](https://github.com/Sailiono/sbus-rs422-bridge): isolated transparent hardware bridge paired with a browser-based signal analyzer |

## Featured projects

### [Aerakia Flight Algorithms](https://github.com/Sailiono/aerakia-flight-algorithms)

Portable, zero-heap C99 flight-estimation algorithms (standard/robust Mahony and 15-error-state ESKF) with a reproducible PC validation platform, regression gates, EuRoC MH_01_easy evaluation, and sanitized PX4 ULog replay.

### [Liakia](https://github.com/Sailiono/liakia-ai-embedded-workflow)

An engineering workflow applying scripting and AI-assisted tooling to real STM32 hardware—connecting build, flash, bench measurement, failure triage, and reproducible evidence handoff.

### [Domikia](https://github.com/Sailiono/domikia)

A cross-platform side project built around open JSON contracts: Go BFF backend + native iOS and HarmonyOS clients unifying vehicles, EV chargers, and home energy devices.

### [Halokia](https://github.com/Sailiono/halokia-stm32-4l-hw)

A 10-sheet hierarchical KiCad 10 STM32 controller schematic reference (CAN, RS-485, INA180/OPA4197 current sensing, MOSFET power outputs) paired with quantified 4-layer decoupling path compression (R1–R4), custom `.kicad_dru` keepout rules, and negative-control DRC verification logs.

## Technology range

```text
flight control & airworthiness : triplex redundancy / TC traceability / ICD / Mahony & ESKF
embedded hardware & firmware   : KiCad / 4-layer PCB / STM32 / C99 / FreeRTOS / Linux / RS-422 / CAN / GNSS
verification & automation      : HIL / SIL / ULog replay / DRC audit / Python / CI gates / AI-assisted workflows
cross-stack prototyping        : Go / TypeScript / Astro / iOS / HarmonyOS
```

## How I work

```text
understand → build → measure → diagnose → verify → document
```

I use scripting and AI-assisted workflows to speed up engineering iteration and cross-stack learning, while keeping hardware measurements, reproducible tests, and human review as the acceptance boundary.
