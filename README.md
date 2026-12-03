# TernOS

TernOS is an original hobby operating system for x86-64, written from scratch in C and
assembly. It boots through UEFI and GRUB (Multiboot2) into a higher-half kernel with paging,
preemptive multitasking, ring-3 processes with copy-on-write `fork`/`exec`, a writable FAT16
disk, and a small Unix-like shell with ~45 user programs, including a line editor and a game.

![TernOS session](docs/media/session.gif)

*A real headless boot (OVMF → GRUB → TernOS), recorded with QEMU `screendump` by
`tools/mkmedia.sh`: the boot log, `ls`/`cat`/`echo >` on the FAT16 disk, a pipe into `wc`,
`ps`, then `/bin/demo` drawing straight to the framebuffer from ring 3.*

![demo](docs/demo.png)

*`/bin/demo` ("tern flight") running from the boot ISO, captured by `make test`.*

![shell session](docs/demo-console.png)

*A shell session typed by `make demo` (files on the FAT16 disk, a pipe, `ps`, `df`, `uptime`).*

## Status

- `make test` passes: three positive headless boots (APIC, legacy 8259/PIT, and the release
  ISO) plus six negative crash boots, each checked against its serial markers and exit code;
  the full suite takes about 72 s (limit 120 s).
- In-kernel unit tests, a system-call fuzzer (3×100000 hostile calls with leak checks), a
  seeded FAT stress test and host-side `fsck` of every disk image all run as part of it.
- `/bin/demo` animates at ~30 fps; builds are warning-free under `-Werror`.
- **Limitations:** UEFI only (no BIOS boot), single CPU (no SMP), no disk partitions, and job
  control limited to `&`/`fg`/`wait` (no stopping or `bg`).

## Features

- **Boot:** OVMF (UEFI) → GRUB 2 → Multiboot2 → 32-bit stub → long mode, higher-half kernel
  at `0xFFFFFFFF80000000`; bootable ISO (`build/ternos.iso`)
- **Console:** COM1 serial + `kprintf`, 1024x768 framebuffer text console with an original
  5x8 bitmap font (`tools/font.txt`)
- **CPU setup:** GDT/TSS (IST stack for double faults), IDT with register dumps, an exception
  fixup table for safe memory probes, symbolised backtraces on every panic
- **Interrupts and timers:** 8259 PIC + PIT, or Local APIC + I/O APIC with a calibrated LAPIC
  timer (cmdline `noapic` falls back); PS/2 keyboard; minimal ACPI (MADT, S5 power-off)
- **Memory:** bitmap physical allocator, 4-level paging with W^X and NX, kernel heap with
  coalescing and corruption detection, demand-paged heap and growable user stacks with guard
  pages, anonymous `mmap`/`munmap`, **copy-on-write `fork`**
- **Scheduling:** preemptive round-robin kernel threads (guarded stacks), wait queues,
  spinlocks, mutexes, semaphores; per-thread FPU/SSE state
- **Processes:** ring-3 address spaces, `syscall`/`sysret`, ELF64 loader with strict
  validation, `fork`/`exec`/`spawn`/`wait`/`waitpid`/`kill`, process groups, fault isolation
  (a faulting process is killed, the kernel continues)
- **Files:** VFS with a RAM file system, initrd (own "TRD" archive with CRC-32), `/dev`
  nodes, pipes, file descriptors with `dup`/`dup2`, POSIX-style `rename`
- **Disk:** PCI enumeration, polled AHCI SATA driver, **writable FAT16** at `/disk` with
  VFAT long names, `mkdir`/`rm`/`mv`; changes persist across reboots
- **TTY:** canonical line discipline on keyboard and serial (Backspace, Ctrl-U/C/D)
- **User framebuffer:** `fbacquire`/`fbblit` system calls let one process own the screen
- **Shell `tsh`:** quoting, redirections (`<`, `>`, `>>`, `2>`), pipelines, background jobs
  (`&`, `jobs`, `fg`, `wait`), `exec`, scripts
- **Programs:** `echo`, `cat`, `ls [-l]`, `cp`, `mv`, `rm`, `mkdir`, `wc`, `grep`, `head`,
  `seq`, `yes`, `tee`, `ps`, `kill`, `mem`, `uptime`, `df`, `sync`, `lspci`, `lsblk`,
  `hexdump`, `poweroff`, `demo`, plus:
  - `ted [FILE]`, an ed-style line editor (e.g. `ted /disk/notes/todo.txt`, then `,n`,
    `$a`, `new item`, `.`, `w`, `q`)
  - `tide [SEED]`, an original game: collect 3 shells and reach the lighthouse before the
    rising tide floods the island (`w a s d` move, `?` hint from a built-in solver, `q` quit)

## Requirements

`clang`, `ld.lld` (any of `ld.lld`, `ld.lld-23`, … is auto-detected), `python3`,
`grub-mkstandalone` / `grub-mkrescue` with the x86_64-efi platform, `xorriso` and `mtools`
(for the ISO), `qemu-system-x86_64`, and OVMF
(default `/usr/share/ovmf/OVMF.fd`; override with `make OVMF=/path/to/OVMF.fd`).

## Build and run

```sh
make          # builds build/ternos.elf, build/esp/EFI/BOOT/BOOTX64.EFI and build/ternos.iso
make run      # boots in a QEMU window, serial on the terminal; the shell starts
make run-iso  # same, but boots build/ternos.iso as a CD-ROM (try `demo`, then `poweroff`)
make run-headless   # no window, serial on stdout (type shell commands there), killed after 60 s
make test     # headless boot tests, checks serial markers
make demo     # scripted headless demo: boot ISO -> shell session -> /bin/demo -> poweroff,
              # PNG screenshots in build/demo/, serial markers + host fsck checked (~20 s)
make help     # lists all targets
```

`make run` attaches `build/disk.img` (copied once from `build/userdisk.img`), so files
written to `/disk` survive reboots; `make fresh-disk` resets it. `tools/screenshot.sh
[out.png]` boots headless and saves a PNG of the screen.

### Disk image tool

`tools/fatimg.py` manages FAT16 superfloppy images without mtools: `mkfs`, `ls [-R]`, `put`,
`get`, `mkdir`, `rm`, `mv` and `fsck`. `make disk` builds `build/userdisk.img` from `disk/`.

```sh
python3 tools/fatimg.py get build/disk.img /notes/todo.txt
```

Note that OVMF stores an `NvVars` file on the first writable FAT disk it finds when booting
the ISO.

### Adding a user program

Drop `user/bin/<name>.c` (with `#include "tern.h"` and a `main(int argc, char **argv)`) into
the tree; `make` compiles it, links it with `user/lib` at 0x400000 and packs it into the
initrd as `/bin/<name>`. Floating point / SSE may be used; `printf` supports `%f` / `%.Nf`
(up to 9 decimals) and `%.Ns`.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the design, memory map, system call
table and step-by-step guides for adding a program or a system call (`make docs-check`
verifies the tables against the sources; `make test` runs it first).

## Architecture

```mermaid
flowchart TB
  subgraph U["Ring 3 (per-process address space)"]
    tsh["tsh shell"] --> progs["cat · ls · echo · wc · ps · ted · demo …"]
    progs --> ulib["user/lib: crt0, ulib, malloc"]
  end
  ulib -- "syscall / sysret" --> sc["proc/syscall.c"]
  subgraph K["Kernel (higher half, ring 0)"]
    sc --> proc["proc: processes, fds, ELF loader, fork"]
    sc --> vfs["fs/vfs: RAM FS tree, pipes, devfs"]
    proc --> sched["sched: preemptive threads, wait queues"]
    proc --> mm["mm: pmm frames · vmm 4-level paging · kmalloc"]
    vfs --> initrd["initrd (TRD archive)"]
    vfs --> fat["fat.c: FAT16 read/write"]
    fat --> ahci["drivers/ahci"]
    sched --> pit["PIT / LAPIC timer IRQ"]
    tty["tty line discipline"] --> vfs
    kbd["PS/2 keyboard IRQ"] --> tty
    con["fb console + serial"]
  end
  pit & kbd --> idt["arch: GDT/TSS, IDT, PIC/APIC"]
  ahci --> disk[("disk image (tools/fatimg.py)")]
```

### Boot pipeline

```mermaid
flowchart LR
  A[OVMF UEFI] --> B[GRUB 2 x86_64-efi] --> C["Multiboot2 → boot.S<br/>32-bit stub"]
  C --> D["long mode +<br/>higher-half jump"] --> E["kmain: serial, mb2 info,<br/>GDT/IDT, pmm, vmm, heap"]
  E --> F["ACPI/APIC, PCI,<br/>AHCI, FAT mount"] --> G["initrd → VFS,<br/>scheduler, keyboard"]
  G --> H["exec /bin/tsh<br/>in ring 3"]
```

Only GRUB's x86_64-efi platform is used, so everything boots through UEFI (OVMF). For
development and test images the build makes a standalone GRUB EFI binary with the kernel in
its memdisk at `build/esp/EFI/BOOT/BOOTX64.EFI`, and QEMU exposes that directory to OVMF as
a FAT disk. Because QEMU's vvfat driver can corrupt files there when OVMF writes `NvVars`,
every boot uses a throwaway copy (`build/boot-esp*`).

### Memory layout

| Virtual address | Contents |
|---|---|
| `0x0000000000000000`–`0x00007FFFFFFFFFFF` | user space, private per process (unmapped in kernel threads): program at `0x400000`, `brk` heap right after it (max 64 MiB, mapped on first touch), stack below `0x7FFFFFFFE000` (16 KiB mapped, grows on demand to 1 MiB, guard page under it) |
| `0xFFFF800000000000` + phys | direct map of physical memory, 0 .. max(4 GiB, top of RAM) |
| `0xFFFFFF0000000000` | kernel dynamic mappings (mm tests below +512 MiB; uncached device MMIO +512 MiB..+1 GiB; thread stacks from +1 GiB, each below a guard page) |
| `0xFFFFFF1000000000` | kernel heap (up to 1 GiB, grows on demand) |
| `0xFFFFFFFF80100000` | kernel image (physical 1 MiB) |

## Tests

![test timings](docs/media/test-times.png)

*Real `make test` run: each bar is one headless QEMU boot under `timeout`, labelled with the
number of serial markers it checked (`tools/plot_tests.py`).*

`make test` boots test images whose kernel command line includes `test`. In test mode the
kernel runs its self-checks, prints `[TEST] ...` markers on COM1 and exits QEMU through the
`isa-debug-exit` device (33 = pass, 35 = panic/fail). `tests/run_tests.sh` checks the exit
status and every regex in `tests/expected.txt` (plus `tests/pass-<image>.txt`) against the
serial log, and fails if the suite takes over 120 s.

<details>
<summary>What the test boots cover</summary>

- **`test` and `test-pic`** (APIC mode and `test kbd noapic`): in-kernel unit tests
  (`KTEST`), an AHCI read check against `build/testdisk.img`, FAT16 read/write tests on a
  writable `build/fatdisk-rw.img` (shared between both boots to prove persistence, verified
  on the host with `fatimg.py get`/`ls -R`/`fsck`). Keys are typed through the QEMU monitor
  (`sendkey`) in stages driven by the serial log: the keyboard test, `/bin/ttytest`, and an
  interactive `tsh` session with Ctrl-C, pipelines and background jobs. `/etc/shtest.sh`
  exercises the shell and programs; `/bin/exectest`, `/bin/killtest`, `/bin/pipetest`,
  `/bin/forktest`, `/bin/fputest` and `/bin/fuzz` check exec, kill, pipes, COW fork, FPU
  state across context switches and system-call robustness, with leak checks.
- **Release ISO** (`-cdrom build/ternos.iso`, normal cmdline): types `demo 90`, takes
  screendumps during and after the animation (checked by `tools/ppmstat.py`), then
  `poweroff`, which must exit QEMU with status 0. Markers are in `tests/iso.txt`; the host
  then extracts a file the shell wrote with `fatimg get` and runs `fatimg fsck`.
- **Negative tests:** each `tests/crash-<name>.txt` boots with `test crash=<name>` and must
  panic with the listed markers: unhandled page fault, double fault on the IST stack, NULL
  read, double `kfree`, kernel stack overflow into a guard page, and a panic backtrace.

</details>

## Repository layout

```mermaid
flowchart LR
  root((toy-os)) --> kernel["kernel/ — arch, drivers, mm, sched, proc, fs, tty"]
  root --> user["user/ — libc-lite + ~45 programs in bin/"]
  root --> boot["boot/ — grub.cfg template"]
  root --> initrd["initrd/ — files packed into the boot archive"]
  root --> tools["tools/ — font, initrd, FAT image, symbols, demo + media scripts"]
  root --> tests["tests/ — headless QEMU runner + expected markers"]
  root --> docs["docs/ — ARCHITECTURE.md, screenshots, media/"]
```

```
kernel/arch/x86_64/   boot.S (Multiboot2 header, long-mode switch), GDT/TSS, IDT + isr.S stubs,
                      switch.S (context switch), usermode.S (iretq to ring 3, syscall entry), acpi.c (RSDP/XSDT/MADT), apic.c (LAPIC, I/O APIC)
kernel/drivers/       serial, framebuffer, text console (with a
                      shadow buffer), fbdev.c (user framebuffer access), irq.c
                      (PIC/APIC selection), PIC, PIT, PS/2 keyboard, PCI, ahci.c
kernel/tty/           tty.c: console input line discipline
kernel/lib/           string functions, kprintf, ksyms.c (symbols, backtraces), ktest.c
kernel/selftest/      KTEST unit tests
kernel/sched/         sched.c (threads, scheduler, wait queues), sync.c (locks), self-tests
kernel/proc/          proc.c (processes, process tree, reaper, fds, argv, ring-3 entry, user
                      faults), elf.c (ELF64 loader), syscall.c, self-tests
kernel/user/          blobs.S: flat ring-3 test programs for the low-level ring-3 tests
kernel/fs/            initrd.c (TRD archive parser, CRC-32), vfs.c (VFS tree + RAM FS,
                      open files, rename), devfs.c (/dev nodes), pipe.c, fat.c (FAT16), self-tests
kernel/mm/            pmm.c (frames), vmm.c (page tables), heap.c (kmalloc), mm_selftest.c
kernel/main.c         kmain and boot-time self-tests
kernel/multiboot2.c   boot information parser
boot/grub.cfg         GRUB config template (@CMDLINE@ filled in by make)
initrd/               files packed into the initrd image (etc/motd, etc/shtest.sh, etc/exectest.sh)
user/                 user space: linker.ld, lib/ (crt0, tern.h, ulib.c, malloc.c), bin/ (programs)
tools/                checkdocs.py (docs vs. code check), font source + generator, mksyms.py (symbol table), mkinitrd.py, screenshot
                      script, ppmstat.py (screenshot checks)
docs/                 ARCHITECTURE.md (design, memory map, syscalls, how-tos), screenshots,
                      media/ (GIF + chart made by tools/mkmedia.sh and tools/plot_tests.py)
tests/                headless test runner and expected markers
```
