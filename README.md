# C/C++ Systems & Performance Engineer

Electronics and telecommunications engineer with around 10 years of C programming experience. My focus is embedded Linux, native software, DSP and CPU performance engineering. I am exploring native AI inference and heterogeneous computing.

## Featured project — [Native Convolution Engine 2.0](https://github.com/JORN-ST/native-convolution-engine)

[![CI](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/ci.yml)
[![Performance Regression](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/performance-regression.yml/badge.svg?branch=main)](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/performance-regression.yml)
[![CPU Compatibility](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/cpu-compatibility.yml/badge.svg?branch=main)](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/cpu-compatibility.yml)
[![CodeQL](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/codeql.yml)
[![Android NDK](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/android-ndk.yml/badge.svg?branch=main)](https://github.com/JORN-ST/native-convolution-engine/actions/workflows/android-ndk.yml)

An open-source experimental engine for complex-IQ FIR and FFT convolution, with numerical verification against an FP64 reference.

| Implementation | Source |
|---|---|
| C++20 | [main](https://github.com/JORN-ST/native-convolution-engine/tree/main) |
| C11 | [c11](https://github.com/JORN-ST/native-convolution-engine/tree/c11) |
| C++11 | [cpp11](https://github.com/JORN-ST/native-convolution-engine/tree/cpp11) |
| Rust | [rust](https://github.com/JORN-ST/native-convolution-engine/tree/rust) |

- Runtime CPU dispatch: AVX2/FMA, SSE2, NEON and scalar in the C/C++ variants.
- FFTW overlap-save and overlap-add, persistent worker pools and reusable FFT plans in the C/C++ implementations.
- Empirical autotuning, numerical tests, CPU compatibility and performance regression checks.
- Linux, Windows and Android NDK validation; see live workflow badges for current status.

## Selected benchmark results

**Cloud benchmark, 21 December 2026:** C++20 direct AVX2/FMA FIR achieved 20.7–23.3× scalar throughput at one thread on the measured workloads. The best median configuration reached 324.04 million complex samples/s (32 taps, four threads).

**QEMU portability, 22 December 2026:** 4,680/4,680 numerical configurations and 44/44 functional checks passed across C11, C++11 and C++20 on emulated ARM and MIPS targets.

**Android NDK:** 360 numerical checks passed on Android 14 x86-64 emulators. Emulated results are not physical-device throughput measurements.

[Cloud benchmark](https://github.com/JORN-ST/native-convolution-engine/blob/main/benchmarks/cloud-2026-12-21.md) · [QEMU report (PDF, Polish)](https://github.com/JORN-ST/native-convolution-engine/blob/main/docs/benchmarks/NCE-QEMU-ARM-MIPS-raport.pdf) · [Android benchmark](https://github.com/JORN-ST/native-convolution-engine/blob/main/benchmarks/android-ndk-2026-12-22.md) · [CI history](https://github.com/JORN-ST/native-convolution-engine/actions)

Results are workload- and revision-specific. The engine is an experimental benchmark, not yet a production streaming library.

## Technical focus

| Area | Technologies |
|---|---|
| Native software | C, C++, CMake, GCC, Clang |
| Embedded systems | Embedded Linux, RTOS, ARM, device interfaces |
| Telecommunications | GPON, LTE, complex IQ, DSP |
| Performance | SIMD, FFT, multithreading, profiling, benchmarking |
| Engineering quality | Git, GitHub Actions, CTest, sanitizers, CodeQL |
| Current learning | Rust, PyTorch, LibTorch, native AI inference |

## Next steps

Reusable C++ API and C ABI, streaming DSP, reproducible latency and throughput measurements, and exploratory ML framework integration.

[Project documentation and roadmap](https://github.com/JORN-ST/native-convolution-engine)
