# Andrzej Zakrzewski

**Senior Embedded Software Engineer | C/C++ | Embedded Linux | ARM & MIPS | Networking / GPON | DSP & SIMD**

Electronics and telecommunications engineer with 11+ years of experience developing embedded software and firmware for networking and telecommunications equipment.

I work across bare-metal microcontrollers and embedded Linux, building reliable real-time systems and communication interfaces. My experience includes ARM and MIPS platforms, GPON equipment, DSP, and performance-focused C/C++ software.

## Core expertise

- **Embedded systems:** C, C++, bare-metal firmware, Embedded Linux, RTOS
- **Platforms:** ARM Cortex-M, ARM, MIPS, STM8
- **Networking:** GPON, OMCI, TR-069/TR-181, TR-069 ACS/ONU concepts, SNMP
- **Hardware interfaces:** UART, SPI, I2C, firmware/hardware integration
- **Performance engineering:** SIMD, AVX2/FMA, SSE2, NEON, FFT, multithreading, profiling
- **Real-time platforms:** VxWorks, QNX, Linux

## Featured projects

### [Native Convolution Engine](https://github.com/JORN-ST/native-convolution-engine)

A C++20 performance-engineering project for complex-IQ FIR and FFT convolution, with runtime CPU dispatch, numerical verification, autotuning, and CI-based regression checks.

**Highlights:** AVX2/FMA, SSE2, NEON, FFTW, overlap-save and overlap-add, worker pools, persistent FFT plans, cross-platform validation.

**Implementations:** [C++20](https://github.com/JORN-ST/native-convolution-engine) · [C11](https://github.com/JORN-ST/native-convolution-engine/tree/c11) · [C++11](https://github.com/JORN-ST/native-convolution-engine/tree/cpp11) · [Rust](https://github.com/JORN-ST/native-convolution-engine/tree/rust)

### [Modern TR-069/TR-181](https://github.com/JORN-ST/libtrModern)

A modern telecommunications stack for GPON ONT management:

- [libtrModern](https://github.com/JORN-ST/libtrModern) — C11/C++23 library with a generated TR-181 Device:2.14 data model, high-volume parameter support, and a zero-allocation codec
- [modern-acs](https://github.com/JORN-ST/modern-acs) — Go ACS server with TimescaleDB telemetry and device profiles
- [ont-simulator](https://github.com/JORN-ST/ont-simulator) — C++23 ONT simulator with a static libtrModern C ABI
- [GPON ARM64 ONU simulator](https://github.com/JORN-ST/gpon-arm64-simulator) — ARM64 GPON ONU simulation project

## Engineering principles

- Optimize only after profiling and measuring
- Prefer deterministic behavior and reproducible builds
- Validate numerical accuracy against reference implementations
- Automate portability, numerical, performance, and compatibility checks
- Keep embedded and networked systems observable and maintainable

## Selected validation

- Cloud benchmark data: AVX2/FMA direct FIR implementations reached 20.7–23.3× scalar throughput at one thread on the measured workloads.
- The best median configuration reached 324.04 million complex samples/s (32 taps, four threads).
- QEMU validation passed 4,680 numerical configurations and 44 functional checks across C11, C++11, and C++20 on emulated ARM and MIPS targets.
- Android NDK validation passed 360 numerical checks on Android 14 x86-64 emulators.

*Results are workload- and revision-specific. Personal projects are experimental and not presented as production guarantees.*

## Let’s connect

- [LinkedIn](https://www.linkedin.com/in/andrzej-zakrzewski/)
- [GitHub repositories](https://github.com/JORN-ST?tab=repositories)

Open to senior embedded software engineering opportunities focused on C/C++, embedded Linux, networking, GPON, ARM/MIPS, DSP, or performance engineering.
