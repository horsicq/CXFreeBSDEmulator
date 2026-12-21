# CXFreeBSDEmulator

Run static FreeBSD i386 ELF32 applications with ELF OSABI 9 and modeled user-space services.

## Run

```sh
CXFreeBSDEmulator program.elf
```

Use `CXFreeBSDEmulatorTUI` for the terminal interface or `CXFreeBSDEmulatorGUI` for the desktop interface. Use `--workdir` to set the host directory available to guest file operations.

## Build and package

Keep the required libraries in a sibling `_mylibs/` directory (`cdisasm`, `xxbyte`, `xxemul`, `xxfclib`, `xxwidgets`, `xxdebugscript`, and `xxdebug`). Keep [CXEmulator](https://github.com/horsicq/CXEmulator) beside this checkout. The Linux GUI requires GTK 3 development headers.

```sh
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
