# Homework 01 — Cross-compiled C application and shared library

## Toolchain used

- Bootlin pre-built toolchain `aarch64--glibc--stable-2024.05-1` (GCC 13.3.0, glibc), downloaded from
  <https://toolchains.bootlin.com/downloads/releases/toolchains/aarch64/tarballs/aarch64--glibc--stable-2024.05-1.tar.xz>
  and extracted to `$HOME/toolchains/`.
- Prefix: `aarch64-linux-` (selected through `CROSS_COMPILE`).
- Host: x86_64 Linux.

## Build command

```bash
export PATH="$HOME/toolchains/aarch64--glibc--stable-2024.05-1/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-
cd 01-toolchain
make clean && make
```

The `Makefile` takes the compiler from `CROSS_COMPILE` (`CC := $(CROSS_COMPILE)gcc`), so it also works with
`aarch64-linux-gnu-`. The full ordered list of commands is in `commands.txt`; the complete log of a clean
build is in `build.log`; `file` and `readelf` results are in `verification.txt`.

## Runtime-loader choice: `$ORIGIN` RPATH

`hello` is linked with `-Wl,-rpath,'$ORIGIN'`. The dynamic loader therefore looks for `libmessage.so` in the
same directory as the executable, so the two files can be copied to any directory on the target and run
without setting `LD_LIBRARY_PATH` and without any absolute host path baked in.

I chose this over `LD_LIBRARY_PATH` because it makes the binary self-contained: nothing has to be exported
before running it, and nothing can be forgotten. `readelf -d hello` shows `Library rpath: [$ORIGIN]` (this
toolchain emits the old-style `RPATH` tag rather than `RUNPATH`; for this use case both work the same way).

Linking with `-lmessage` (build time, searched with `-L.`) and finding the library at run time (`$ORIGIN`)
are separate steps, and both are handled.

## Answers

**Which compiler option produces position-independent code, and why is it used for shared-library objects?**
`-fPIC`. A shared library is mapped at a different address in each process, so its code cannot assume fixed
addresses. Position-independent code reaches data and functions through relative addressing and the
GOT/PLT, so the same code pages can be loaded anywhere and shared between processes.

**Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?**
The compiler targets the AArch64 instruction set and the AArch64 ABI, not x86_64. The binary also asks for
the AArch64 dynamic loader (`/lib/ld-linux-aarch64.so.1`) and AArch64 libraries. An x86_64 CPU cannot
execute those instructions, and the x86_64 kernel and loader would not accept the file.

**Which `NEEDED` entry in `hello` records its dependency on the library?**
`Shared library: [libmessage.so]` (`readelf -d hello`). It also needs `libc.so.6`.

**Where is `print_message` undefined, and where is it defined?**
Undefined (`UND`) in the dynamic symbol table of `hello`; defined (a `FUNC GLOBAL` with a real address) in
`libmessage.so`.

**Which library supplies the C output routine used by `message.c`?**
`libc.so.6` (glibc). `libmessage.so` has `puts@GLIBC_2.17` undefined and lists `libc.so.6` as `NEEDED`.
(The compiler turned `puts("...")` into a call to `puts`.)

**How will the runtime dynamic loader find `libmessage.so` after the files are copied elsewhere?**
Through the `$ORIGIN` RPATH recorded in `hello`: it searches the directory that contains the executable.

## Notes and problems solved

- Recipes in the `Makefile` are not hidden, so the full compiler and linker commands appear in `build.log`.
- `-MMD -MP` generate `.d` files so objects are rebuilt when `message.h` changes. `make clean` removes the
  executable, the library, the objects and the `.d` files.
- The optional run on ARM64 hardware was not done (no board available), as allowed by the assignment.
