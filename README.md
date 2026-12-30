<div align="center">

# Andrzej Zakrzewski

### Senior Embedded Software Engineer

**C/C++ · Embedded Linux · GPON/ONT · TR-069/TR-181 · DSP/SIMD**

Warsaw, Poland · 10+ years building software for resource-constrained systems

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/andrzej-zakrzewski/)
[![Projects](https://img.shields.io/badge/GitHub-Featured_Projects-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JORN-ST?tab=repositories)

</div>

---

I build reliable **embedded and telecommunications software** for ARM and
MIPS platforms. My work spans low-level C/C++, Embedded Linux, RTOS,
device-management protocols, cross-platform builds, hardware integration
and performance engineering. I focus on measurable results, clear
trade-offs and reproducible validation.

## Flagship project

### [modernTR — Embedded telecom management stack](https://github.com/JORN-ST/libtrModern)

An end-to-end TR-069/TR-181 portfolio spanning an embedded library, an ACS
server and a portable ONT simulator.

| Project | Stack | What it demonstrates |
|---|---|---|
| [libtrModern](https://github.com/JORN-ST/libtrModern) | C11 · C++23 | Generated Broadband Forum Device:2.14 model (3,832 parameters), compact shared data layout and CWMP codec |
| [modern-acs](https://github.com/JORN-ST/modern-acs) | Go · PostgreSQL · TimescaleDB | ACS server and telemetry |
| [ont-simulator](https://github.com/JORN-ST/ont-simulator) | Rust · C ABI | Portable simulator using the static libtrModern library |

**Measured model-data reduction:** 30.21% on MIPS32 and ARMv7, and 50.25%
on AArch64 and x86-64 when both C and C++ APIs are linked. These figures
describe ELF section sizes, not process RSS.

[Memory layout and measurements](https://github.com/JORN-ST/libtrModern/blob/main/docs/model-memory.md)
· [Cross-platform CI](https://github.com/JORN-ST/libtrModern/actions)

## Selected engineering projects

### [Native Convolution Engine](https://github.com/JORN-ST/native-convolution-engine)
**DSP · C++20 · C11 · C++11 · Rust**

Complex-IQ filtering and FFT convolution with runtime SIMD dispatch,
persistent worker pools, FFT plan reuse, autotuning and numerical
validation.

- Up to **324 million complex samples/s** for a 32-tap C++20 direct FIR
  using AVX2/FMA and four threads.
- **20.7–23.3×** single-thread AVX2/FMA throughput over scalar C++20 FIR
  across the measured filter lengths.

[Benchmark methodology](https://github.com/JORN-ST/native-convolution-engine/blob/main/benchmarks/cloud-2026-12-21.md)
· [Releases](https://github.com/JORN-ST/native-convolution-engine/releases)
· [CI](https://github.com/JORN-ST/native-convolution-engine/actions)

### [GPON ARM64 Simulator](https://github.com/JORN-ST/gpon-arm64-simulator)
**Embedded Linux · C11 · OpenWrt SDK · AArch64**

Offline GPON ONU control-plane model with deterministic provisioning tests,
cross-compilation and QEMU validation for Cortex-A53/A55. It is a
functional model, not an emulator of physical GPON hardware.

[Architecture and limitations](https://github.com/JORN-ST/gpon-arm64-simulator/blob/main/docs/ARCHITECTURE.md)
· [CI](https://github.com/JORN-ST/gpon-arm64-simulator/actions)

### [PocketTranscode](https://github.com/JORN-ST/PocketTranscode)
**Android · C++20 · Kotlin · FFmpeg · Vulkan**

Offline video and audio conversion with hardware-codec detection, CPU SIMD
fallback, optional Vulkan scaling and multithreaded native processing.

[Source and build instructions](https://github.com/JORN-ST/PocketTranscode)
· [Device measurements](https://github.com/JORN-ST/PocketTranscode/blob/main/docs/MOTOROLA.md)
· [Releases](https://github.com/JORN-ST/PocketTranscode/releases)

### [Embedded LTE Gateway Monitor](https://github.com/JORN-ST/embedded-lte-gateway-monitor)
**C++20 · Embedded Linux · REST API · Web UI**

Lightweight Linux service for LTE signal monitoring, with threaded data
acquisition, file-based IPC and a JSON/HTTP diagnostics interface.

[Source and architecture](https://github.com/JORN-ST/embedded-lte-gateway-monitor)
· [CI](https://github.com/JORN-ST/embedded-lte-gateway-monitor/actions)

## Technical toolkit

| Area | Technologies |
|---|---|
| Embedded and systems | C, C++, Embedded Linux, bare-metal firmware, RTOS, VxWorks, QNX |
| CPU architectures | ARM Cortex-M/A, MIPS, STM8, x86-64 |
| Networking and telecom | GPON ONT/ONU, OMCI, TR-069/CWMP, TR-181, SNMP |
| Performance and DSP | AVX2/FMA, SSE2, NEON, FFTW, FIR, multithreading, profiling |
| Hardware and tools | UART, SPI, I²C, Trace32, GCC, Clang, CMake, QEMU, sanitizers, GitHub Actions |

## How I work

- Profile first; validate optimizations against a reference implementation.
- Design for portability, predictable resource use and maintainability.
- Use cross-compilation, automated correctness tests, sanitizers and
  reproducible benchmarks.
- Document architecture, trade-offs, limitations and measurement methods.

I am open to opportunities in **embedded C/C++, telecommunications,
Embedded Linux, systems programming, DSP and performance engineering**.
I am also exploring efficient native AI inference and GPU acceleration.

**Connect:** [LinkedIn](https://www.linkedin.com/in/andrzej-zakrzewski/)
· [GitHub projects](https://github.com/JORN-ST?tab=repositories)

<sub>Benchmark results are specific to their workloads and revisions. The
convolution measurements were taken on a shared Linux x86-64 cloud VM.</sub>
