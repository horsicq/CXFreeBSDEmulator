# CXFreeBSDEmulator

Run FreeBSD programs (ELF) for i386, amd64, ARMv7 and arm64 on another system, with modeled user-space services: processes, threads, signals, time, files, sockets and kqueue. Static programs run by themselves. Dynamically linked programs use the loader and the libraries of a real FreeBSD system, which you supply.

## Run

```sh
CXFreeBSDEmulator program
CXFreeBSDEmulator --root DIR program arguments
```

`DIR` is a folder with the unpacked FreeBSD system files (`libexec`, `lib`, `usr`). They are in the set `base.txz` of a FreeBSD release. The files are not part of this project.

Use `CXFreeBSDEmulatorTUI` for the terminal interface or `CXFreeBSDEmulatorGUI` for the desktop interface. Use `--workdir` to set the host directory available to guest file operations. The program sees it as `/workdir`. A program can start others, for example a shell with pipelines: `--root DIR DIR/bin/sh`.

Job control works in such a shell: Ctrl+Z stops the program in front, `jobs` lists the stopped ones, `fg` and `bg` let them go on, and Ctrl+C ends the program in front, not the emulator. Close the window or type `exit` to leave the shell; in the terminal interface, Ctrl+] closes the emulator.

## Limits

- At most 64 processes run at once. The machine state cannot be saved while there is more than one.
- Sockets connect only the processes of one emulator run; `socketpair` is not there.
- There are no pseudo-terminals (`script`) and no process list (`ps`, `top`).
- `long double` arithmetic has the precision of `double`.

## Build and package

Initialize the pinned dependencies under `dep/`. The Linux GUI requires GTK 3 development headers.

```sh
git submodule update --init --recursive
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

The maintained layout also works with a sibling `_mylibs/` directory and CXEmulator beside this checkout.

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
