# Andre-ZCODE

### C/C++ Systems & Performance Engineer

Electronics and telecommunications engineer with around 10 years of C programming experience. I build and investigate native software, embedded Linux systems, DSP workloads and CPU performance. My current focus is native AI inference and heterogeneous computing.

- **Core:** C, C++, CMake, Linux, embedded systems
- **Performance:** SIMD, AVX2/FMA, SSE2, NEON, FFT, multithreading, profiling
- **Domains:** DSP, complex-IQ signal processing, telecommunications
- **Exploring:** Rust, PyTorch, LibTorch and native AI inference

---

## Featured work

### [Native Convolution Engine 2.0](https://github.com/JORN-ST/native-convolution-engine)

An experimental native engine for complex-IQ FIR and FFT convolution, with numerical verification against an FP64 reference.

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

## Engineering interests

| Area | Technologies and topics |
|---|---|
| Native development | C, C++, CMake, GCC, Clang |
| Embedded systems | Embedded Linux, RTOS, ARM, device interfaces |
| Telecommunications | GPON, LTE, complex IQ, DSP |
| Performance engineering | SIMD, FFT, multithreading, profiling, benchmarking |
| Quality and automation | Git, GitHub Actions, CTest, sanitizers, CodeQL |
| Current learning | Rust, PyTorch, LibTorch, native AI inference |

## Current direction

Building a reusable C++ API and C ABI, exploring streaming DSP, improving reproducible latency and throughput measurements, and investigating ML framework integration.

---

[Explore my repositories](https://github.com/JORN-ST?tab=repositories) · [View the main project](https://github.com/JORN-ST/native-convolution-engine)
