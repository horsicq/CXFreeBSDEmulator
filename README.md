# CXFreeBSDEmulator

Run statically linked FreeBSD programs (ELF OSABI 9) for i386, amd64, ARMv7 and arm64 with modeled user-space services: threads, signals, time, files, sockets and kqueue. Dynamically linked programs, which need `ld-elf.so.1`, do not run yet.

## Run

```sh
CXFreeBSDEmulator program.elf
```

Use `CXFreeBSDEmulatorTUI` for the terminal interface or `CXFreeBSDEmulatorGUI` for the desktop interface. Use `--workdir` to set the host directory available to guest file operations.

## Build and package

Initialize the pinned dependencies under `dep/`. The Linux GUI requires GTK 3 development headers.

```sh
git submodule update --init --recursive
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

The maintained layout also works with a sibling `_mylibs/` directory and CXEmulator beside this checkout.

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
