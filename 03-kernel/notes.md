# Homework 03 — The Linux Kernel (Raspberry Pi 4 kernel, QEMU `virt` route)

**Route taken:** I have no Raspberry Pi 4, so I used the "no board" route of the assignment. I built the
`bcm2711_defconfig` kernel for arm64 and booted it with `qemu-system-aarch64 -M virt`. Checkpoints 1–4 and 6 apply;
checkpoint 5 (copying the files to the SD card) and the stretch goal are hardware-only and were not done on a board.

Environment: course Docker image `elc:24.04` (Ubuntu 24.04, `aarch64-linux-gnu-gcc` 13.3.0, QEMU 11.0.3) on Docker
Engine inside Ubuntu 24.04 under WSL2, 4 cores (`nproc` = 4).

## Which tree and commit

- Tree: the vendor/downstream Raspberry Pi tree, <https://github.com/raspberrypi/linux.git>, branch `rpi-6.18.y`
  (shallow clone, `--depth=1`).
- Commit: `664804e82bca22c2e318d8b626e5d2b235e73466` (output of `git rev-parse HEAD` in the kernel tree).
- Resulting version: `6.18.71-v8-Luzuriaga+`.

## What I changed

Only one thing: `CONFIG_LOCALVERSION`. The defconfig sets it to `"-v8"`; I set it to `"-v8-Luzuriaga"`:

```bash
export ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-
make bcm2711_defconfig
grep LOCALVERSION .config                                     # CONFIG_LOCALVERSION="-v8"
./scripts/config --set-str CONFIG_LOCALVERSION "-v8-Luzuriaga"
make prepare && make -s kernelrelease                          # 6.18.71-v8-Luzuriaga+
make -j4 Image modules dtbs 2>&1 | tee kernel-build.log
make INSTALL_MOD_PATH=$HOME/work/modules_install modules_install
```

Boot (QEMU `virt`, no root filesystem):

```bash
qemu-system-aarch64 -M virt -cpu cortex-a72 -m 1G -nographic \
  -kernel arch/arm64/boot/Image -append "console=ttyAMA0"
```

## Evidence (files in this folder)

- `kernel-boot.log` — serial log from the first kernel line to the panic.
- `linux-version.txt` — `Linux version 6.18.71-v8-Luzuriaga+ (luzuriju@3755a00a7cef) (aarch64-linux-gnu-gcc
  (Ubuntu 13.3.0-6ubuntu2~24.04.2) 13.3.0, ...) #1 SMP PREEMPT Thu Dec 31 12:54:01 UTC 2026`
- `kernel-cmdline.txt` — `Kernel command line: console=ttyAMA0`
- `Image` and `Image.sha256` — `ee778fb6a1db7a9242435dcbdb1536aac8f81e5f8e98bbb906ce7148d284a7c1`
- `kernel-build.log` — complete `make` output.

The log ends with `Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)`, as expected
without a root filesystem.

## Answers to the checkpoints

**1. Which tree?** The vendor/downstream tree (`raspberrypi/linux`), not mainline. It carries drivers and
device-tree files for the Pi that are not in mainline yet, so it has the best hardware support. Mainline is for the
newest features, stable/LTS for production on supported hardware.

**2. Baseline config.** `arch/arm64/configs/bcm2711_defconfig`. `make bcm2711_defconfig` expands that short list into a
full `.config` with every symbol and its resolved dependencies. To verify the configuration before a long compile: read
the value in `.config` (`grep LOCALVERSION .config`) and run `make prepare` followed by `make -s kernelrelease`,
which takes seconds and does not compile anything.

**3. The marker.** `CONFIG_LOCALVERSION` appends a string to the kernel version. The defconfig already sets it to
`-v8`, and the setting replaces the value, so I kept `-v8` and added `-Luzuriaga`. The `Linux version` line in the
boot log shows `6.18.71-v8-Luzuriaga+`. The trailing `+` is appended by the kernel's version script
(`scripts/setlocalversion`); I did not verify the exact rule (see doubt 3).

**4. Cross-compile.** The two variables are `ARCH=arm64` and `CROSS_COMPILE=aarch64-linux-gnu-`. One build gives three
kinds of deliverable: the kernel image (`arch/arm64/boot/Image`), the loadable modules (`.ko` files, built next to
their sources and gathered by `modules_install`) and the device-tree blobs (`arch/arm64/boot/dts/broadcom/*.dtb`).
`file arch/arm64/boot/Image` reports `Linux kernel ARM64 boot executable Image, little-endian, 4K pages`, so it is an
arm64 kernel and not an x86 one, without booting it. `vmlinux` is also produced, for debugging with gdb only.

**5. Deploying to the card (not done on a board).** The `Image` and the `.dtb` go on the FAT32 partition, because the
Raspberry Pi firmware and U-Boot can only read FAT. The modules go into the root filesystem later, not on this card.
I installed them into an empty folder with `make INSTALL_MOD_PATH=... modules_install`. The modules and the kernel come
from the same build, so the version strings match. `modules.dep` was generated, which shows that `depmod` ran:
`.../modules_install/lib/modules/6.18.71-v8-Luzuriaga+/modules.dep`.

**6. Boot and capture.** In QEMU `virt` the console is `console=ttyAMA0` (the `serial0` alias of the Pi does not
exist there), and I left out `root=` and `rootwait` so the kernel panics instead of waiting for an SD card forever.
The log shows `Machine model: linux,dummy-virt`, my `Linux version` line and the command line I set, then the panic
about the missing root filesystem. `earlycon` and the `disable-bt` overlay in U-Boot (`fdt apply`) apply only to the
real board and were not tested.

## Stretch goal (reasoned, not measured)

QEMU does not emulate UART baud timing, so I could not time 9600 against 115200. On paper: the kernel writes its boot
log through the console, so the speed of the console is the speed of that part of the boot. My boot log is about
14 KB. At 9600 baud (about 960 bytes per second) that is roughly 15 seconds of printing, and at 115200 (about
11520 bytes per second) about 1.2 seconds. On a production device that must keep its logs I would silence the console
(`quiet`, a lower `loglevel`) and keep the logs in a RAM ring buffer, in persistent storage or on a faster transport,
instead of printing everything on a slow serial line.

## What broke

- `make -s kernelrelease` still showed `6.18.71-v8+` right after I set `CONFIG_LOCALVERSION`. It reads a file that
  is only regenerated by `make prepare`, so I had to run that first. After it, the version showed my marker.
- Nothing failed in the build itself (`kernel-build.log` ends with the modules and `OBJCOPY arch/arm64/boot/Image`).

## Doubts to bring to the session

1. In the log the kernel prints `Machine model: linux,dummy-virt`, which is QEMU's device tree. On the Pi, who
   decides which device tree the kernel receives, and how do the firmware, U-Boot and the overlays change it?
2. With `earlycon` the log goes out at the speed U-Boot left on the UART, and with `console=ttyAMA0,9600` it goes at
   the kernel's speed. Why does the kernel need both, and when does it switch from one to the other?
3. `CONFIG_LOCALVERSION_AUTO` is not set and the version still ends with `+`. What exactly decides that `+`?
4. Without `init=` the kernel panics before any userspace. What is the smallest root filesystem that would make it
   run something, which the next lessons start building?
