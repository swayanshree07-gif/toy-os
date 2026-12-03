# TernOS test results

**Date:** 2026-12-03

## Environment

| Item | Value |
|---|---|
| OS | Ubuntu 24.04.5 LTS, Linux 7.0.0-42-generic |
| CPU | 13th Gen Intel Core i5-13450HX |
| RAM | 15 GiB |
| GPU / driver | NVIDIA GeForce RTX 5050 Laptop GPU, driver 595.99.02 (not used by the tests) |
| Compilers | gcc 13.3.0, clang 18.1.3, GNU ld 2.42 |
| Emulator | QEMU 8.2.2 (`-machine q35 -m 256M`, OVMF firmware) |
| Other | GRUB 2.12, GNU Make 4.3, Python 3.12.3 |

## Summary

| Suite / check | Command | Passed | Failed | Skipped | Duration | Status |
|---|---|---|---|---|---|---|
| Build (warning-free, `-Werror`) | `timeout 600 make -j8 all` | 1 | 0 | 0 | 0.05 s (up to date) | ✅ |
| Docs consistency | `make docs-check` (part of `make test`) | 1 | 0 | 0 | <1 s | ✅ |
| Boot `test` (APIC timer) | `timeout 300 make test` | 253 | 0 | 0 | 18.1 s | ✅ |
| Boot `test-pic` (8259 PIC + PIT) | 〃 | 248 | 0 | 0 | 18.0 s | ✅ |
| Boot `iso` (release ISO, shell, demo, host fsck) | 〃 | 17 | 0 | 0 | 14.4 s | ✅ |
| Crash: double fault | 〃 | 5 | 0 | 0 | 1.6 s | ✅ |
| Crash: double kfree | 〃 | 3 | 0 | 0 | 1.8 s | ✅ |
| Crash: null pointer read | 〃 | 6 | 0 | 0 | 1.8 s | ✅ |
| Crash: deliberate panic | 〃 | 3 | 0 | 0 | 7.2 s | ✅ |
| Crash: kernel write page fault | 〃 | 6 | 0 | 0 | 1.6 s | ✅ |
| Crash: kernel stack overflow | 〃 | 5 | 0 | 0 | 7.3 s | ✅ |
| **Total `make test`** | | **546** | **0** | **0** | **73.0 s** (budget 120 s; 1 m 13 s wall) | ✅ |

Each boot runs under `timeout` with `-display none -no-reboot`; each "passed" is one serial marker
regex or exit-code check. `make test` printed `ALL TESTS PASSED`. No suite was skipped and no GPU
work was required.

![test timings](media/test-times.png)

## Key metrics (from this run's serial logs)

| Metric | Value |
|---|---|
| `/bin/demo` animation (ISO boot) | 90 frames in 2970 ms = **30.3 fps** |
| Syscall fuzzer | 3 × 100000 hostile calls, heap consistent, no leaked frames/nodes/pipes; one round: 87 899 calls in 250 ms |
| Usable memory reported | 249 MiB of 256 MiB guest RAM; 62 857 free frames (245 MiB) after PMM test |
| Kernel heap stress | 4000 random ops, fully coalesced, 448 KiB mapped |
| Timer accuracy | 50 ticks in 499 ms; `sleep_ms(120)` → 120 ms |
| Scheduler | 3 busy threads 12/12/10 ticks, 17 preemptions |
| Pipes | 108 894 bytes through a pipe, 3-stage pipeline |

## Raw output

- [build.txt](test-results/build.txt) — build
- [make-test.txt](test-results/make-test.txt) — full `make test` output (every check)
- [serial-test-apic.txt](test-results/serial-test-apic.txt) — serial console of the main test boot
