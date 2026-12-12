# Cyberpunk‑2077

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-e11d48?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-9333ea?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-1d4ed8?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0369a1?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

---

## Overview

Welcome to the **Cyberpunk‑2077** repository – a community‑driven hub for developers, modders, and fans who want to explore, extend, and contribute to the vibrant world of Night City. This repository contains a curated collection of tools, scripts, configuration files, and documentation that facilitate a deeper interaction with the game’s assets, engine, and modding ecosystem.

Our goal is to provide a clean, well‑structured, and maintainable codebase that anyone can clone, configure, and start using right away. Whether you are a seasoned programmer looking to build custom gameplay mechanics, an artist aiming to create new visual assets, or simply a player who wants to tweak the experience safely, you will find everything you need here.

All contributions are governed by the **MIT License**, and we encourage open collaboration through pull requests, issue tracking, and community discussion. Please read the sections below carefully to understand the repository layout, key capabilities, and best practices for setting up your development environment.

---

## Key Features

- **Comprehensive Asset Pipeline** – Scripts for extracting, converting, and re‑packing textures, models, and audio files while preserving original quality and metadata.
- **Modding Framework** – A flexible plugin architecture that allows you to inject custom logic, new UI elements, and gameplay tweaks without modifying the base binaries.
- **Configuration Management** – Centralized JSON/YAML configuration files for easy toggling of graphics settings, control bindings, and gameplay parameters.
- **Automated Build System** – CMake‑based build scripts that compile native modules for Windows, Linux, and macOS, with optional support for cross‑compilation.
- **Testing Suite** – Unit and integration tests written with Google Test and Python’s pytest, ensuring that changes do not break existing functionality.
- **Documentation Generator** – Doxygen and MkDocs pipelines that produce up‑to‑date API references and user guides directly from source comments.
- **Performance Profiling** – Tools for measuring frame‑time, CPU/GPU usage, and memory consumption, complete with sample scripts for generating visual reports.
- **Localization Support** – Scripts to extract, edit, and re‑integrate language packs, making it straightforward to add or improve translations.
- **Community Templates** – Ready‑made starter projects for common mod types (e.g., vehicle mods, weapon skins, quest extensions) to accelerate development.

---

## Configuration

### Directory Structure

```
Cyberpunk-2077/
├── assets/ # Raw and processed game assets
│ ├── textures/
│ ├── models/
│ └── audio/
├── build/ # Build artifacts (generated)
├── config/ # Global configuration files
│ ├── graphics.yaml
│ ├── controls.json
│ └── gameplay.toml
├── docs/ # Markdown and generated documentation
├── scripts/ # Helper scripts (Python, PowerShell, Bash)
│ ├── extract_assets.py
│ ├── pack_assets.py
│ └── profile_perf.sh
├── src/ # Source code for plugins and tools
│ ├── core/
│ ├── plugins/
│ └── utils/
├── tests/ # Test suite
│ ├── cpp/
│ └── python/
├── .gitignore
├── CMakeLists.txt
└── README.md
```

### Global Settings

All configuration files live under the `config/` folder. The repository ships with sensible defaults, but you are encouraged to create a personal `config/local.yaml` that overrides any setting without affecting the shared defaults.

**graphics.yaml** – Controls resolution, anti‑aliasing, ray‑tracing options, and post‑processing effects. Example snippet:

```yaml
resolution:
 width: 1920
 height: 1080
fullscreen: true
ray_tracing:
 enabled: true
 quality: high
post_processing:
 bloom: true
 motion_blur: false
```

**controls.json** – Maps actions to keyboard, mouse, or gamepad inputs. The file follows the standard schema used by the game engine, making it easy to import directly.

**gameplay.toml** – Adjusts gameplay parameters such as enemy spawn rates, loot rarity, and experience scaling. Use this file to experiment with difficulty curves or to create custom challenge modes.

### Environment Variables

The build system respects a few environment variables that simplify cross‑platform development:

| Variable | Description | Default |
|----------|-------------|---------|
| `CP2077_ROOT` | Path to the installed game directory (required for asset extraction) | *none* |
| `CP2077_BUILD_TYPE` | Build configuration (`Debug`, `Release`, `RelWithDebInfo`) | `Release` |
| `CP2077_TOOLCHAIN` | Path to a custom compiler toolchain (e.g., clang‑14) | System default |
| `CP2077_PROFILE` | Enables performance profiling hooks when set to `1` | `0` |

Set these variables in your shell or IDE before invoking the build scripts.

---

## Usage Steps

Below is a step‑by‑step guide to get you from a fresh clone to a working development environment.

### 1. Clone the Repository

```bash
git clone https://github.com/your‑org/Cyberpunk-2077.git
cd Cyberpunk-2077
```

### 2. Install Prerequisites

| Tool | Minimum Version | Installation Hint |
|------|----------------|-------------------|
| CMake | 3.20 | `sudo apt-get install cmake` (Linux) or use the official installer (Windows/macOS) |
| Git | 2.30 | Already installed on most systems |
| Python | 3.9 | `python -m pip install -r requirements.txt` |
| Visual Studio 2022 (or MSVC) | 17.0 | Required for Windows native builds |
| GCC/Clang | 11.0 | For Linux/macOS builds |
| Doxygen | 1.9.5 | Optional, for API docs |
| MkDocs | 1.5 | Optional, for site generation |

All Python dependencies are listed in `requirements.txt`.

### 3. Configure the Project

Copy the example configuration files to a personal workspace:

```bash
cp config/graphics.yaml config/local.yaml
cp config/controls.json config/local.json
```

Edit `config/local.yaml` to match your hardware and preferences.

### 4. Build the Core Libraries

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=$CP2077_BUILD_TYPE -DCMAKE_TOOLCHAIN_FILE=$CP2077_TOOLCHAIN
cmake --build . --config $CP2077_BUILD_TYPE
```

The build will produce the core dynamic libraries under `build/lib/`.

### 5. Run the Asset Extraction Scripts

Make sure `CP2077_ROOT` points to your installed game folder. Then execute:

```bash
python scripts/extract_assets.py --source $CP2077_ROOT --dest assets/
```

The script will unpack textures, models, and audio into the `assets/` directory while preserving folder hierarchy.

### 6. Create or Load a Plugin

Navigate to the `src/plugins/` folder and copy one of the starter templates:

```bash
cp -r src/plugins/template_weapon_mod src/plugins/my_custom_weapon
```

Open the newly created folder, edit `CMakeLists.txt` to set your plugin name, and implement your custom logic in `src/plugins/my_custom_weapon/plugin.cpp`.

Re‑run the CMake build from step 4; the plugin will be compiled into `build/plugins/`.

### 7. Deploy the Plugin

Copy the resulting `.dll` (Windows) or `.so` (Linux/macOS) file into the game’s `mods/` directory:

```bash
cp build/plugins/my_custom_weapon.* "$CP2077_ROOT/mods/"
```

Launch the game; the new plugin should be automatically detected and loaded.

### 8. Run Tests

```bash
cd tests
ctest -C $CP2077_BUILD_TYPE
```

All unit and integration tests must pass before opening a pull request.

### 9. Generate Documentation

If you have Doxygen installed:

```bash
doxygen Doxyfile
```

For the MkDocs site:

```bash
mkdocs build
```

The generated HTML files will be placed under `site/`.

---
