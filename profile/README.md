# SFWA

Deterministic, zero-heap embedded C and C++ libraries for UAV state estimation, nonlinear flight control, geodesy, wire protocols, benchmarking, and safety-critical verification.

All libraries are designed to run on bare-metal microcontrollers (ARM Cortex-M4F / Cortex-M7 and STM32) as well as host simulation targets, with no dynamic allocation, no C++ exceptions, and bounded stack usage.

## Public Libraries & Tooling

| Repository | Language | Description |
| --- | --- | --- |
| **[ukf](https://github.com/sfwa/ukf)** | C++17 (header-only) | Unscented Kalman Filter library (`Core`, `SquareRootCore`, parameter estimation, innovation gating, and RTS smoothing) built on Eigen. |
| **[nmpc](https://github.com/sfwa/nmpc)** | C++17 (header-only) | Box-constrained Gauss–Newton iLQR nonlinear model predictive control solver and inner-loop building blocks for real-time embedded control. |
| **[eigen-mcu](https://github.com/sfwa/eigen-mcu)** | C++14/17 (header-only) | MCU-targeted fork of Eigen 5.0.1 with register-blocked small-matrix kernels and zero-malloc decompositions for Cortex-M4F and Cortex-M7. |
| **[mcu-geo](https://github.com/sfwa/mcu-geo)** | C11 (zero-`libm`) | Compact evaluators for WMM2025, EGM2008 geoid undulation, compressed WGS84 HAE terrain elevation tiles (MGT1), WGS84 geodesy, ISA atmosphere/airspeed, and pure-integer GNSS/UTC time. |
| **[TRICAL](https://github.com/sfwa/TRICAL)** | C99 + Python | Real-time 3D scale, bias, and alignment calibration for magnetometers and accelerometers via cell-gated moment accumulation and hyper-accurate ellipsoid fitting. |
| **[omniserial](https://github.com/sfwa/omniserial)** | C11 (freestanding) | Zero-allocation UAV receiver and ESC wire protocol codecs (PWM, PPM, DShot/EDT, SBUS, CRSF, iBUS, DSM, SRXL2, ESC telemetry and bootloaders) with a bare-metal STM32 HAL. |
| **[qa](https://github.com/sfwa/qa)** | Python / GitHub Actions | Centralized verification, 100% region/line/branch/MC/DC coverage, MISRA-C:2012 & C++ checks, Cortex-M symbol/stack/QEMU testing, and DO-178C / FAA AC 20-148 pre-qualification tooling. |
| **[mcu-bench](https://github.com/sfwa/mcu-bench)** | Python / C | Bare-metal QEMU Cortex-M4F and Cortex-M7 benchmarking harness with a custom TCG instruction and cycle-weight counting plugin. |

## Design Principles

- **Embedded-first determinism:** Caller-owned storage, zero heap allocation, no exceptions or RTTI, and single-precision fast paths verified on ARM Cortex-M targets.
- **Measured and verified:** Public libraries track numerical accuracy, Cortex-M code size, stack high-water marks, and instruction counts alongside CI regression gates and `sfwa/qa` structural coverage.
- **Semantic Versioning:** Each library carries its version in a public header and documents its compatibility contract and numerical-change policy in `RELEASING.md`.

Technical notes and architecture writeups live at [e76.ch](https://e76.ch).
