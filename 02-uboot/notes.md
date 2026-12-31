# Homework 02 — U-Boot build from source (Raspberry Pi 4, QEMU route)

**Route taken:** no Raspberry Pi 4 on hand, so I used the QEMU route (`qemu-system-aarch64 -M raspi4b`).
Part 1 was done exactly as written; for Part 2 the SD card is a file (`card.img`) attached to QEMU.
Environment: course Docker image `elc:24.04` (Ubuntu 24.04, `aarch64-linux-gnu-gcc` 13.3.0, QEMU 11.0.3),
running on Docker Engine inside Ubuntu 24.04 under WSL2.

## Commands used

Part 1 — build:

```bash
git clone --depth=1 --branch v2026.10 https://github.com/u-boot/u-boot.git
cd u-boot
make O=build rpi_arm64_defconfig
export CROSS_COMPILE=aarch64-linux-gnu-
export ARCH=arm64
make O=build -j$(nproc) 2>&1 | tee ../uboot-build.log      # exit status 0
mkdir -p ~/work/boot && cp build/u-boot.bin ~/work/boot/   # 940848 bytes
```

Part 2 — firmware, `config.txt`, card image, boot:

```bash
git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
cp firmware/boot/start4.elf firmware/boot/fixup4.dat firmware/boot/bcm2711-rpi-4-b.dtb \
   firmware/boot/overlays/disable-bt.dtbo boot/
cat > boot/config.txt <<'EOF'
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
EOF
truncate -s 256M card.img
parted -s card.img mklabel msdos mkpart primary fat32 1MiB 100%
mkfs.vfat -F 32 --offset 2048 card.img 261120
mmd -i card.img@@1M ::/overlays
mcopy -i card.img@@1M boot/start4.elf boot/fixup4.dat boot/bcm2711-rpi-4-b.dtb boot/u-boot.bin boot/config.txt ::/
mcopy -i card.img@@1M boot/disable-bt.dtbo ::/overlays/
qemu-system-aarch64 -M raspi4b -kernel u-boot/build/u-boot.bin \
  -dtb u-boot/build/arch/arm/dts/bcm2711-rpi-4-b.dtb \
  -drive if=sd,file=card.img,format=raw \
  -display none -serial null -serial mon:stdio
```

The serial log is in `serial-boot.log` (an identical copy is kept as `serial-log.txt`). It goes from the start of U-Boot to the `U-Boot>` prompt. At the prompt:
`fatls mmc 0:1` lists `overlays/`, `start4.elf`, `fixup4.dat`, `bcm2711-rpi-4-b.dtb`, `u-boot.bin`
and `config.txt`; `mmc list` shows `mmc@7e300000: 0 (SD)` and `mmc@7e340000: 1`.

## Answers

**1.1 Full clone vs shallow, single-branch clone.**
A full clone downloads the whole history and every branch and tag. It is large and slow, but it lets you
`git log`/`bisect`/`blame`, switch between versions offline, and prepare patches against upstream. A clone with
`--depth=1 --branch v2026.10` downloads only the files of one release. It is much faster and smaller, and it is
enough to build a known version, but you cannot browse history or check out other versions without fetching
more. For a homework that only builds a fixed release the shallow clone is the right choice. A full clone
matters when developing or debugging U-Boot itself. I build the release tag, not `master`, so the result is
reproducible.

**1.2 Board architecture and `defconfig`.**
`doc/board/broadcom/raspberrypi.rst` lists the Raspberry Pi 4B in two groups: 32-bit (`rpi_4_32b_defconfig`) and
64-bit (`rpi_4_defconfig` and `rpi_arm64_defconfig`). The Pi 4 has 64-bit ARM cores (AArch64). I used
**`rpi_arm64_defconfig`**, which uses the device tree provided by the firmware instead of an embedded one, so
the same U-Boot binary can boot several boards (3b, 3b+, 4b, 400, CM3/CM4, Zero 2 W).

**1.3 Toolchain.**
A 64-bit board needs the ARM64 cross toolchain, prefix `aarch64-linux-gnu-` (it is already in the course image).
The 32-bit ARM toolchain would produce code the 64-bit cores cannot run in AArch64 mode.

**1.6 DTB filename pattern.**
`<soc>-rpi-<model>-<variant>.dtb`. For the Pi 4 it is `bcm2711-rpi-4-b.dtb` (SoC BCM2711, model 4, variant B).
For a Raspberry Pi 2 Model B it is `bcm2836-rpi-2-b.dtb`.

**2.2 Which firmware files the Pi 4 needs and which it skips.**
Needed: `start4.elf` and `fixup4.dat` (GPU firmware and its fixup file), `bcm2711-rpi-4-b.dtb` (from the
firmware repo, not the U-Boot build) and `overlays/disable-bt.dtbo`. Skipped: `bootcode.bin`. On the Pi 1/2/3 the
first boot stage is loaded from the SD card as `bootcode.bin`; on the Pi 4 that stage lives in the board's
on-board EEPROM, so no file is needed on the card. The `start*.elf` name differs across models because the GPU
firmware is specific to the GPU/SoC generation: `start.elf` and `fixup.dat` for Pi 1/2/3, `start4.elf` and
`fixup4.dat` for the Pi 4, and they must be used as a matching pair.

**Files never used in the QEMU route.**
QEMU does not run the Raspberry Pi GPU firmware. U-Boot is loaded straight with `-kernel`, and the device tree is
given with `-dtb` (the one from the U-Boot build). So `start4.elf`, `fixup4.dat`, `config.txt`, the firmware
`bcm2711-rpi-4-b.dtb` and `disable-bt.dtbo` are on the card but never executed or interpreted. Only a real board
tests them. U-Boot only reads the card to list the files (`fatls`).

## What I observed and what broke

- The MMC order in the log is `mmc@7e300000: 0, mmc@7e340000: 1`. This is what the task says happens with the
  `.dtb` from the U-Boot build, and it is the right one for QEMU. On a real card I would use the firmware `.dtb`.
- With no key pressed, U-Boot tries to autoboot and prints `Card did not respond to voltage select!`,
  `EFI boot manager: Cannot load any image` and `Boot failed`, then drops to `U-Boot>`. The task describes this
  as expected. `Unable to read "uboot.env"` is expected as well, because no environment has been saved on the card.
- QEMU printed `warning: bcm2711 dtc: ... has been disabled!` for PCIe, RNG, thermal and ethernet (not emulated),
  so `Net: No ethernet found` and `DRAM: 960 MiB` differ from a real Pi 4.
- Setup issues: Docker Desktop asked for a commercial license (company size), so I installed Docker Engine inside
  the WSL Ubuntu instead. The red lines during `docker build` (`debconf: delaying package configuration`,
  `mkvenv: ...`) were informational output, not errors.
- Raspberry Pi 5: U-Boot v2026.10 has no `defconfig` or device tree for it in
  `doc/board/broadcom/raspberrypi.rst`, so this assignment targets the Pi 4. Trying the Pi 5 on hardware is a
  separate experiment.

## Doubts to bring to the session

1. **Which device tree does U-Boot really see on a real board?** `rpi_arm64_defconfig` uses the device tree
   provided by the firmware, and the task says the firmware `.dtb` makes the SD card `mmc 0`, while the one from
   the U-Boot build gave `mmc@7e300000: 0, mmc@7e340000: 1` in my QEMU log. What exactly does the GPU firmware
   change in the `.dtb` (overlays, memory, `bootargs`) before handing it to U-Boot, and how does that change the
   MMC numbering?
2. **Memory size.** My QEMU run reports `DRAM: 960 MiB`, while the expected log of a real Pi 4 shows `3.9 GiB`.
   Where does U-Boot get the RAM size from on the real board: the device tree, the firmware, or U-Boot itself?
3. **`saveenv` in QEMU.** The log has `Unable to read "uboot.env" from mmc0:1`. Does `saveenv` work with the
   QEMU card image, and where does the environment end up (a `uboot.env` file on the FAT partition)? I did not
   test it.
4. **What can I only test on the board?** `start4.elf`, `fixup4.dat`, `config.txt` and the `disable-bt` overlay are
   never used by QEMU. How can I check on the real hardware that `disable-bt` takes effect and that U-Boot and
   the kernel can share one UART console?
5. **Raspberry Pi 5.** `doc/board/broadcom/raspberrypi.rst` in v2026.10 lists no Pi 5. What would be needed to
   boot U-Boot on it (a different SoC and boot flow), and is it worth trying with the same `rpi_arm64_defconfig`?
