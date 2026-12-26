# Andrzej Zakrzewski

### Senior Embedded Software Engineer | C/C++ | Embedded Linux | ARM & MIPS | Networking / GPON | SIMD & DSP Optimization

Electronics and telecommunications engineer with 11+ years of experience developing embedded software and firmware for networking and telecommunications devices. I work across bare-metal microcontrollers and embedded Linux, building reliable real-time systems and communication interfaces. My experience includes ARM and MIPS platforms, GPON equipment, and performance-focused DSP and SIMD software.

- **Embedded:** C, C++, bare-metal firmware, Embedded Linux, RTOS, ARM, MIPS, STM8
- **Networking & interfaces:** GPON, OMCI, TR-069, SNMP, UART, SPI, I2C
- **Performance & DSP:** SIMD, AVX2/FMA, SSE2, NEON, FFT, multithreading, profiling
- **Systems:** real-time software, VxWorks, QNX, Linux, hardware/firmware integration

---

## Featured work

### [Native Convolution Engine 2.0](https://github.com/JORN-ST/native-convolution-engine)

A personal performance-engineering project for complex-IQ FIR and FFT convolution, complementing my work in embedded systems, telecommunications and DSP. It includes numerical verification against an FP64 reference.

[![CI](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/ci.yml)
[![Performance Regression](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/performance-regression.yml/badge.svg?branch=main)](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/performance-regression.yml)
[![CPU Compatibility](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/cpu-compatibility.yml/badge.svg?branch=main)](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/cpu-compatibility.yml)
[![CodeQL](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/codeql.yml)
[![Android NDK](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/android-ndk.yml/badge.svg?branch=main)](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/android-ndk.yml)

**Implementations:** [C++20](https://github.com/JORN-ST/native-convolution-engine/tree/main) · [C11](https://github.com/JORN-ST/native-convolution-engine/tree/c11) · [C++11](https://github.com/JORN-ST/native-convolution-engine/tree/cpp11) · [Rust](https://github.com/JORN-ST/native-convolution-engine/tree/rust)

**Engineering highlights**
- Runtime CPU dispatch: AVX2/FMA, SSE2, NEON and scalar paths in the C/C++ variants.
- FFTW overlap-save and overlap-add, persistent worker pools and reusable FFT plans in the C/C++ implementations.
- Empirical autotuning, numerical verification, CPU compatibility and performance-regression checks.
- Linux, Windows and Android NDK validation.

### Selected validation results

- **Cloud benchmark (21 Dec 2026):** C++20 direct AVX2/FMA FIR reached 20.7–23.3× scalar throughput at one thread on the measured workloads. The best median configuration reached 324.04 million complex samples/s (32 taps, four threads).
- **QEMU portability (22 Dec 2026):** 4,680/4,680 numerical configurations and 44/44 functional checks passed across C11, C++11 and C++20 on emulated ARM and MIPS targets.
- **Android NDK:** 360 numerical checks passed on Android 14 x86-64 emulators. These emulated results are not physical-device throughput measurements.

**Reports and project activity:** [Cloud benchmark](https://github.com/JORN-ST/native-convolution-engine/blob/main/benchmarks/cloud-2026-12-21.md) · [QEMU report (PDF, Polish)](https://github.com/JORN-ST/native-convolution-engine/blob/main/docs/benchmarks/NCE-QEMU-ARM-MIPS-raport.pdf) · [Android benchmark](https://github.com/JORN-ST/native-convolution-engine/blob/main/benchmarks/android-ndk-2026-12-22.md) · [CI history](https://github.com/JORN-ST/native-convolution-engine/actions)

*Results are workload- and revision-specific. This is an experimental benchmark project, not yet a production streaming library.*

---

## Engineering focus

| Area | Technologies and topics |
|---|---|
| Embedded development | C, C++, bare-metal firmware, Embedded Linux, RTOS |
| Platforms | ARM Cortex-M, ARM, MIPS, STM8 |
| Networking & telecom | GPON, OMCI, TR-069, SNMP, IoT gateways |
| Hardware interfaces | UART, SPI, I2C, firmware/hardware integration |
| DSP & performance | SIMD, FFT, complex-IQ processing, multithreading, profiling |
| Safety-critical systems | VxWorks, QNX, real-time software |

---

[LinkedIn](https://www.linkedin.com/in/andrzej-zakrzewski/) · [Explore my repositories](https://github.com/JORN-ST?tab=repositories) · [View the main project](https://github.com/JORN-ST/native-convolution-engine)

## modernTR

New project: a modern TR-069/TR-181 stack for GPON ONT management.

- **libtrModern** - C11/C++23 library, full TR-181 Device:2.14 model
  generated from Broadband Forum XML, 3832 parameters, zero-allocation codec
- **modern-acs** - Go ACS server, TimescaleDB telemetry, device profiles
- **ont-simulator** - C++23 ONT simulator based on libtrModern

Goals: one library on both ACS and ONT side, full data model in RAM,
deterministic performance, predictive GPON telemetry, mutual TLS,
USP/MQTT bridge, prototype device on RTL960.

- https://github.com/JORN-ST/libtrModern
- https://github.com/JORN-ST/modern-acs
- https://github.com/JORN-ST/ont-simulator
