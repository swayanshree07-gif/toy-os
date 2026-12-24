# TernOS

[![tests](https://github.com/swayanshree07-gif/toy-os/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/swayanshree07-gif/toy-os/actions/workflows/tests.yml)

TernOS is an original hobby operating system for x86-64, written from scratch in C and
assembly. It boots through UEFI and GRUB (Multiboot2) into a higher-half kernel with paging,
preemptive multitasking, ring-3 processes with copy-on-write `fork`/`exec`, a writable FAT16
disk, and a small Unix-like shell with about 45 user programs, including a line editor and a game.
Everything runs in QEMU, and a headless test suite checks every feature automatically.

![TernOS session](docs/media/session.gif)

*A real headless boot (OVMF → GRUB → TernOS), recorded with QEMU `screendump` by
`tools/mkmedia.sh`: the boot log, `ls`/`cat`/`echo >` on the FAT16 disk, a pipe into `wc`,
`ps`, then `/bin/demo` drawing straight to the framebuffer from ring 3.*

### Why it is interesting

TernOS covers the whole path from firmware to a working user space. The kernel sets up its own
CPU tables, memory management, scheduler, drivers and file systems. User programs are ordinary
ELF64 executables that talk to the kernel only through `syscall`. A faulting program is
killed and the kernel keeps running. Files you write to `/disk` are stored on a FAT16 disk
image and survive reboots.

Results:

- `make test` passes three headless boots (APIC, legacy 8259/PIT, and the release ISO) plus
  six crash boots that must panic in a controlled way. Each boot is checked against its serial
  markers and exit code. The full suite takes about 72 s (limit 120 s).
- The suite also runs in-kernel unit tests, a system-call fuzzer (3×100000 hostile calls with
  leak checks), a seeded FAT stress test and a host-side `fsck` of every disk image.
- `/bin/demo` animates at about 30 fps, and the build is warning-free under `-Werror`.
- **Limitations:** UEFI only (no BIOS boot), a single CPU (no SMP), no disk partitions, and
  job control limited to `&`/`fg`/`wait` (no stopping and no `bg`).

![demo](docs/demo.png)

*`/bin/demo` ("tern flight") running from the boot ISO, captured by `make test`.*

### Key features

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

![shell session](docs/demo-console.png)

*A shell session typed by `make demo` (files on the FAT16 disk, a pipe, `ps`, `df`, `uptime`).*

### How it works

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

More detail on the design, the system call table and how-to guides is in
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

### How it is tested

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

### Repository layout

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

## System requirements

- **OS:** Linux on x86-64. Tested on Ubuntu 24.04 LTS. Other distributions work if they
  provide the packages below.
- **CPU / RAM:** any x86-64 machine. Each QEMU guest uses 256 MiB of RAM, so 2 GB of host
  RAM is enough. KVM is not needed (QEMU runs in software emulation).
- **GPU:** none needed.
- **Disk space:** about 400 MB for the `build/` directory after `make test` and `make demo`.
- **Languages:** C11 and x86-64 assembly (compiled with clang; tested with clang 18) and
  Python 3 for the build tools (standard library only).
- **Required packages:**

  | Tool | Used for | Ubuntu package |
  |---|---|---|
  | `clang` | compiling the kernel and user programs (`--target=x86_64-elf`) | `clang` |
  | `ld.lld` (also `ld.lld-23`, `ld.lld-18`) | linking; detected automatically | `lld` |
  | `llvm-nm` or `nm` | the kernel symbol table for backtraces | `llvm` or `binutils` |
  | `python3` | font, initrd, disk image and docs tools | `python3` |
  | `grub-mkstandalone`, `grub-mkrescue` (x86_64-efi) | the UEFI boot binary and the ISO | `grub-common`, `grub-efi-amd64-bin` |
  | `xorriso`, `mtools` | building the ISO | `xorriso`, `mtools` |
  | `qemu-system-x86_64` | running the OS (tested with QEMU 8.2) | `qemu-system-x86` |
  | OVMF UEFI firmware | booting in QEMU | `ovmf` |

  ```sh
  sudo apt update
  sudo apt install make clang lld llvm python3 grub-common grub-efi-amd64-bin \
      xorriso mtools qemu-system-x86 ovmf
  ```

- **Optional tools:**
  - `pnmtopng` (`netpbm`): `make demo` turns its screenshots into PNG files. Without it
    they stay as `.ppm` files.
  - `ffmpeg`, ImageMagick `convert` and the Python package `matplotlib`: only needed to
    recreate the GIF and chart in `docs/media/` (`tools/mkmedia.sh`, `tools/plot_tests.py`).
  - `gdb` and `objdump` for debugging the kernel.

## How to run

1. **Clone the repository.**

   ```sh
   git clone https://github.com/swayanshree07-gif/toy-os.git
   cd toy-os
   ```

2. **Install the tools** listed under [System requirements](#system-requirements), then check
   that the firmware is where the Makefile looks for it (`/usr/share/ovmf/OVMF.fd` or
   `/usr/share/qemu/OVMF.fd`):

   ```sh
   ls /usr/share/ovmf/OVMF.fd /usr/share/qemu/OVMF.fd
   ```

   If OVMF lives somewhere else, add `OVMF=/path/to/OVMF.fd` to every `make` command below.

3. **Build.** This creates `build/ternos.elf`, the UEFI boot binary
   `build/esp/EFI/BOOT/BOOTX64.EFI` and the bootable `build/ternos.iso`.

   ```sh
   make
   ```

   - If you see `clang: command not found` or the link step fails, install `clang` and `lld`.
   - If `grub-mkstandalone` complains about `x86_64-efi`, install `grub-efi-amd64-bin`.
   - If `grub-mkrescue` fails, the error log is printed; usually `xorriso` or `mtools` is missing.

4. **Run.** A QEMU window opens and the serial console appears in your terminal.

   ```sh
   make run
   ```

   You should see OVMF, then GRUB, then the TernOS boot log, followed by the `tsh` shell
   prompt. Type commands in the QEMU window or in the terminal, for example:

   ```sh
   ls /bin
   cat /etc/motd
   echo hello > /disk/hello.txt
   cat /disk/hello.txt | wc
   ps
   demo
   tide
   ted /disk/notes/todo.txt
   poweroff
   ```

   `poweroff` shuts the machine down and QEMU exits.
   - If QEMU says it cannot open the BIOS file, set `OVMF=` as in step 2.
   - If you have no graphical display (for example over SSH), use `make run-headless`
     instead (step 6).

5. **Run the tests.** This boots QEMU headless several times (about 72 s) and checks the serial
   output of each boot.

   ```sh
   make test
   ```

   The run ends with a pass message; any missing marker or wrong exit code makes it fail and
   names the failing boot. If it fails, run `make clean && make test` to rebuild from scratch.

   All 546 checks across 9 headless boots pass — see [full test results](docs/TEST_RESULTS.md).

6. **Other things you can do.**

   ```sh
   make run-iso       # boot build/ternos.iso as a CD-ROM (try `demo`, then `poweroff`)
   make run-headless  # no window, serial on stdout (type commands there), stopped after 60 s
   make demo          # scripted headless demo: ISO boot, shell session, /bin/demo, poweroff;
                      # screenshots in build/demo/ (about 20 s)
   make docs-check    # check docs/ARCHITECTURE.md against the sources
   make fresh-disk    # reset the persistent /disk image used by make run
   make clean         # delete build/
   make help          # list all targets
   ```

   To save a PNG screenshot of a headless boot:

   ```sh
   tools/screenshot.sh build/screen.png
   ```

### The persistent disk

`make run` attaches `build/disk.img` (copied once from `build/userdisk.img`), so files written
to `/disk` survive reboots; `make fresh-disk` resets it. `make disk` rebuilds
`build/userdisk.img` from the files in `disk/`.

`tools/fatimg.py` manages FAT16 images on the host without mtools: `mkfs`, `ls [-R]`, `put`,
`get`, `mkdir`, `rm`, `mv` and `fsck`. For example, to read a file the OS wrote:

```sh
python3 tools/fatimg.py get build/disk.img /notes/todo.txt
```

Note that OVMF stores an `NvVars` file on the first writable FAT disk it finds when booting
the ISO.

### Adding a user program

Put `user/bin/<name>.c` (with `#include "tern.h"` and a `main(int argc, char **argv)`) into
the tree; `make` compiles it, links it with `user/lib` at 0x400000 and packs it into the
initrd as `/bin/<name>`. Floating point / SSE may be used; `printf` supports `%f` / `%.Nf`
(up to 9 decimals) and `%.Ns`. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for
step-by-step guides to adding a program or a system call.
