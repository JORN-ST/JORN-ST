# Andrzej Zakrzewski

**Senior Embedded Software Engineer · C/C++ · Embedded Linux · GPON/ONT · TR-069/TR-181 · Performance Engineering**

Embedded and telecommunications engineer based in **Warsaw, Poland**, with 10+ years of experience delivering resource-constrained software, firmware and systems for ARM/MIPS platforms. My work focuses on reliable device communication, low-level performance, cross-compilation, numerical validation and practical engineering trade-offs.

[LinkedIn](https://www.linkedin.com/in/andrzej-zakrzewski/) · [Technical projects](https://github.com/JORN-ST?tab=repositories)

## Why hire me

- Senior-level experience across C/C++, Embedded Linux, RTOS, bare-metal firmware and telecommunications protocols.
- Strong low-level debugging and hardware integration background: UART, SPI, I2C, Trace32, ARM Cortex-M/A and MIPS.
- Builds and verifies portable systems with CMake, GCC/Clang, QEMU, sanitizers and CI.
- Documents benchmark methods, limitations and architecture instead of presenting results as universal claims.

**Primary areas:** Embedded C/C++, Embedded Linux, GPON/OMCI, TR-069/CWMP, TR-181, ARM/MIPS, DSP/SIMD, systems programming and performance engineering.

## Technical expertise

| Domain | Technologies |
| --- | --- |
| Embedded & systems | C, C++, Embedded Linux, bare-metal firmware, RTOS, VxWorks, QNX |
| CPU architectures | ARM Cortex-M, ARM Cortex-A, MIPS, STM8, x86-64 |
| Networking & telecom | GPON ONT/ONU, OMCI, TR-069/CWMP, TR-181, SNMP |
| Hardware integration | UART, SPI, I²C, firmware debugging |
| Performance & DSP | SIMD (AVX2/FMA, SSE2, NEON), FFTW, FIR, multithreading, profiling |
| Engineering tools | GCC, Clang, CMake, GitHub Actions, QEMU, sanitizers, Trace32 |

## Featured engineering projects

### 1. [modernTR — Embedded telecom management stack](https://github.com/JORN-ST/libtrModern)
**C11 / C++23 / Rust / Go**

My flagship project: a coordinated stack for TR-069/TR-181 device management and simulated ONT/ACS integration.

- [libtrModern](https://github.com/JORN-ST/libtrModern) — generated TR-181 Device:2.14 model (3,832 parameters), compact offset-based representation and allocation-free CWMP codec.
- [modern-acs](https://github.com/JORN-ST/modern-acs) — Go ACS server with PostgreSQL/TimescaleDB telemetry.
- [ont-simulator](https://github.com/JORN-ST/ont-simulator) — portable Rust simulator using the static libtrModern C ABI.

**Measured model-data reduction:** 30.21% on MIPS32 and ARMv7; 50.25% on AArch64 and x86-64 when both C and C++ APIs are linked.

[Memory layout analysis and measurements](https://github.com/JORN-ST/libtrModern/blob/main/docs/model-memory.md) · [Cross-platform CI](https://github.com/JORN-ST/libtrModern/actions)

### 2. [Native Convolution Engine](https://github.com/JORN-ST/native-convolution-engine)
**High-performance DSP / C++20, C11, C++11 and Rust**

Complex-IQ filtering and FFT convolution with runtime SIMD dispatch, persistent worker pools, FFT plan reuse, autotuning and numerical validation.

- Up to **324 million complex samples/s** for a 32-tap C++20 direct FIR using AVX2/FMA and four threads.
- **20.7–23.3×** single-thread AVX2/FMA throughput relative to scalar C++20 FIR across the measured filter lengths.

[Benchmark methodology and raw results](https://github.com/JORN-ST/native-convolution-engine/blob/main/benchmarks/cloud-2026-12-21.md) · [Releases](https://github.com/JORN-ST/native-convolution-engine/releases) · [CI](https://github.com/JORN-ST/native-convolution-engine/actions)

### 3. [GPON ARM64 Simulator](https://github.com/JORN-ST/gpon-arm64-simulator)
**Embedded Linux / C11 / OpenWrt SDK / AArch64**

Offline GPON ONU control-plane model with deterministic provisioning tests, cross-compilation and QEMU validation for Cortex-A53/A55. A functional model, not an emulator of physical GPON hardware.

[Architecture and limitations](https://github.com/JORN-ST/gpon-arm64-simulator/blob/main/docs/ARCHITECTURE.md) · [CI](https://github.com/JORN-ST/gpon-arm64-simulator/actions)

### 4. [PocketTranscode](https://github.com/JORN-ST/PocketTranscode)
**Android / C++20 / Kotlin / FFmpeg / Vulkan**

Offline video and audio conversion with hardware codec capability detection, CPU SIMD fallback, optional Vulkan scaling and multithreaded native processing.

[Source & build instructions](https://github.com/JORN-ST/PocketTranscode) · [Device measurements](https://github.com/JORN-ST/PocketTranscode/blob/main/docs/MOTOROLA.md) · [Releases](https://github.com/JORN-ST/PocketTranscode/releases)

### 5. [Embedded LTE Gateway Monitor](https://github.com/JORN-ST/embedded-lte-gateway-monitor)
**C++20 / Embedded Linux / REST API / Web UI**

Lightweight Linux service for LTE signal monitoring, combining threaded data acquisition, file-based IPC and a JSON/HTTP interface for local diagnostics.

[Source & architecture](https://github.com/JORN-ST/embedded-lte-gateway-monitor) · [CI](https://github.com/JORN-ST/embedded-lte-gateway-monitor/actions)

## Engineering approach

- Profile first; validate optimizations against a reference implementation.
- Design for portability, predictable resource usage and maintainability.
- Use cross-compilation, automated correctness tests, sanitizers and reproducible benchmarks.
- Document architecture, trade-offs, limitations and measurement protocols.

*The projects above are independent engineering projects. Benchmark results are workload- and revision-specific; the convolution figures were measured on a shared Linux x86-64 cloud VM, and the model-data reductions refer to ELF section sizes, not process RSS.*

## Professional interests

I am open to opportunities in **embedded C/C++, telecommunications, Embedded Linux, systems programming, DSP and performance engineering**. I am also exploring efficient native AI inference and GPU acceleration.

[Connect on LinkedIn](https://www.linkedin.com/in/andrzej-zakrzewski/)
