# RG35XX H Exporter

`RG35XX H Exporter` is a Godot 4.4 addon that helps configure projects for the Anbernic `RG35XX H` and package exports into a muOS-friendly ports bundle.

## What Is The Plugin

The actual plugin that belongs inside another Godot project is only:

- `addons/rg35xxh_exporter/`

## Features

- applies an RG35XX H-friendly project preset
- installs a baseline handheld input map
- validates a project against the preset
- generates a post-export muOS ports layout with a visible `ROMS/Ports` launcher, payload metadata, controller mapping, and optional runtime copy

## Repository layout

- `addons/rg35xxh_exporter/` - the plugin
- `LICENSE`, `README.md` - repository metadata and documentation

## Installation

1. Copy `addons/rg35xxh_exporter` into your Godot project's `addons/` folder.
2. Open the project in Godot 4.4.1 or later.
3. Enable `RG35XX H Exporter` in `Project Settings -> Plugins`.

## Usage

Use the editor menu `RG35XX H`:

- `Apply Project Preset` sets a 640x480 handheld-friendly baseline
- `Install Input Preset` creates RG35XX H input actions
- `Validate Project` reports obvious issues before export

During RG35XX H export, the addon creates a bundle in the configured package directory containing:

- `ROMS/Ports/<Game>.sh`
- `ports/<payload>/launch.sh`
- `ports/<payload>/port.json`
- `ports/<payload>/manifest.json`
- `ports/<payload>/README.txt`
- `ports/<payload>/rg35xxh.gptk`
- `ports/<payload>/game/<exported artifact>`
- `ports/<payload>/runtime/...` if `rg35xxh/export/runtime_path` is configured and `include_runtime` is enabled

## Added project settings

- `rg35xxh/project/game_name`
- `rg35xxh/export/runtime_path`
- `rg35xxh/export/package_dir`
- `rg35xxh/export/include_runtime`
- `rg35xxh/export/use_gptokeyb`
- `rg35xxh/export/gptokeyb_path`

## Notes

- `.pck` exports require a matching Godot ARM64 runtime binary.
- The generated bundle is meant to be copied onto the muOS SD card roots so the visible launcher appears in the Ports menu.
- The generated `gptokeyb` config is a starter mapping and will often need tuning per game.
- This addon does not embed or distribute third-party runtimes.

