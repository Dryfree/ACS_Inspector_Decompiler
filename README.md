# ACS Inspector Decompiler

A Python-based decompiler for compiled ACS object files (.o).

## Features

- Decompilation of compiled ACS object files (`.o`) into readable pseudo-ACS source.
- Native P-code disassembly and analysis.
- Control-flow and program-structure reconstruction.
- Variable name inference and data type analysis.
- Multi-object analysis and cross-object correlation.
- Graphical user interface (GUI) and command-line interface (CLI).

## Download

[Win x64](https://github.com/Dryfree/ACS_Inspector_Decompiler/releases/latest)

Standalone Windows executable. Python installation is not required.

## Requirements

- Python 3.12 or newer when running from source.
- Windows x64 for the standalone executable.
- Internet connection for downloading and updating library databases. Local database updates from compiler source ZIP archives are also supported.

## Source repositories

The library databases are built from the following compiler and engine repositories:

- [UZDoom ACC](https://code.idtech.space/uzdoom/acc) — ACC definitions and the native P-code
- [Zandronum](https://github.com/TorrSamaho/zandronum) — Zandronum engine-side ACS definitions.
- [Q-Zandronum](https://github.com/IgeNiaI/Q-Zandronum) — Q-Zandronum-specific ACC definitions.
- [GDCC](https://github.com/DavidPH/GDCC) — GDCC compiler sources.

## Documentation

- [English Documentation](README_EN.md)
- [Документация на русском языке](README_RU.md)

<img width="1920" height="1039" alt="Screenshot45 2019-05-22 at 16 51 50" src="https://github.com/user-attachments/assets/4b410d68-a764-45c1-a38f-012a95ff1f18" />

## License

GNU General Public License v3.0.
See [LICENSE](LICENSE) for details.
