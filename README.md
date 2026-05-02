# Akash's YASB Setup

A clean and modular **YASB** configuration for Windows built around a Catppuccin-inspired palette, Komorebi integration, a compact top bar, system widgets, media controls, traffic monitoring, and a polished custom stylesheet.

This repository is meant to be a personal daily-driver YASB setup. It separates behavior into `config.yaml` and appearance into `styles.css`, making it easier to tweak widgets, layout, colors, spacing, and popup menus without rewriting the entire setup.

> [!NOTE]
> This setup is currently tailored for Windows because it integrates with Komorebi, uses Windows-style application paths, and includes commands such as `Taskmgr` and `cmd /c`. It can still serve as a design reference for future customization.

## Preview

## Preview

![YASB Bar](./yasbbar.png)


## Features

- Top-aligned primary YASB bar with animation, blur, and full-width layout.
- Komorebi integration with start, stop, and reload commands.
- Taskbar-style app area with workspace controls.
- Clock, media, CPU, memory, weather, battery, volume, notifications, and power menu widgets.
- Traffic and Cava widgets for network and audio visualization.
- Catppuccin-inspired styling with rounded widgets, transparent surfaces, and compact spacing.
- Separate YAML and CSS structure for easier maintenance.
- Popup menus for calendar, audio, weather, home, traffic, and power actions.

## Repository Structure

```text
.
├── config.yaml
├── styles.css
├── README.md
├── .gitignore
└── yasbbar.png
```

## Core Files

### `config.yaml`
This file defines the full YASB behavior. It controls bar placement, widgets, widget order, commands, callbacks, blur settings, dimensions, popup alignment, and integration with Komorebi.

### `styles.css`
This file controls the visual identity of the setup. It defines the Catppuccin-like palette, typography, widget backgrounds, hover states, popup styling, taskbar appearance, calendar layout, traffic widget styling, and other visual adjustments.

### `README.md`
This file documents the setup, installation process, structure, customization points, and usage notes so the configuration can be shared or revisited later.

### `.gitignore`
This file prevents logs, backup files, cache files, and editor metadata from being committed to the repository.

## Widget Layout

The main bar is divided into three sections:

- Left: `home`, `taskbar`, `traffic`, `cava`
- Center: `clock`
- Right: `media`, `cpu`, `memory`, `weather`, `battery`, `volume`, `notifications`, `power_menu`

This gives the bar a balanced layout with launcher and workspace-style controls on the left, time in the center, and live system information plus actions on the right.

## Included Widgets

| Widget | Purpose |
|---|---|
| `home` | Opens quick paths and system menu entries |
| `taskbar` | Shows running applications in a taskbar-like layout |
| `traffic` | Displays download and upload speed |
| `cava` | Shows audio visualizer bars |
| `clock` | Displays time and opens calendar |
| `media` | Shows current media information and playback controls |
| `cpu` | Shows CPU load and histogram |
| `memory` | Shows RAM usage |
| `weather` | Displays local weather for Bishnupur, Bankura |
| `battery` | Shows battery level and charging state |
| `volume` | Opens audio menu and toggles mute |
| `notifications` | Displays notification count |
| `power_menu` | Opens shutdown, restart, sign out, hibernate, and sleep actions |

## How the Configuration Works

The setup is split into two layers.

The first layer is `config.yaml`, which defines what YASB should render and how widgets behave. This includes the widget order, update intervals, callbacks, popup directions, labels, icons, and command actions.

The second layer is `styles.css`, which defines how everything looks. It styles the bar background, widget containers, hover effects, taskbar buttons, power menu, traffic menu, weather card, home menu, volume slider, and other UI surfaces.

This separation makes the setup easier to maintain. Functional edits go into YAML, while visual edits stay in CSS.

## Installation

### Requirements

Before using this setup, install:

- YASB
- Komorebi if you want tiling window manager integration
- A Nerd Font, especially one compatible with the glyphs used in the config
- The applications referenced in widget commands, such as Task Manager access and media sources
- Internet access for the weather widget API

### Setup Steps

1. Install YASB on Windows.
2. Locate your YASB configuration directory.
3. Copy `config.yaml` into the YASB config location.
4. Copy `styles.css` into the same YASB config location.
5. Restart YASB or reload the configuration.
6. If you use Komorebi, make sure `komorebic` is installed and available in `PATH`.

## About the Code

### Bar configuration
The `bars` section defines a single `primary-bar` that is enabled on all screens. It is aligned at the top, spans the full width, has a height of 32, and uses animation and blur effects for a smoother appearance.

### Komorebi commands
The `komorebi` block defines start, stop, and reload commands. These allow YASB to work alongside Komorebi and help keep the tiling workflow integrated with the bar.

### Widget definitions
Each widget is declared under `widgets` with a `type` and an `options` block. The options control labels, alternate labels, callbacks, update intervals, icons, menu behavior, padding, and popup appearance.

### CPU and memory
The CPU widget includes histogram bars and a right-click shortcut to Task Manager. The memory widget shows percentage usage by default and a more detailed alternate label when toggled.

### Clock and calendar
The clock widget shows live time and can toggle a calendar popup. The calendar styling in CSS uses transparent and Catppuccin-toned surfaces for a softer floating look.

### Weather
The weather widget is configured for `Bishnupur, Bankura` and uses a popup card layout. The API key is currently written directly inside `config.yaml`, which is convenient for personal use but should be treated carefully before publishing the repository publicly.

### Media and audio
The media widget supports thumbnails, title display, and playback controls. The volume widget opens an audio menu and supports mute toggling with left and right click callbacks.

### Taskbar and home menu
The taskbar widget is styled to resemble a compact custom dock. The home widget opens a launcher-style menu with shortcuts such as Home, Downloads, Documents, and Pictures.

### Traffic and Cava
The traffic widget provides live network speed information and a popup menu. The Cava widget adds an audio-reactive visual element that helps the bar feel more dynamic.

## Customization

### Change colors
Edit the `:root` block in `styles.css`. This is where the full color palette is stored.

### Change widget order
Edit the `bars.primary-bar.widgets` section in `config.yaml`.

### Change popup appearance
Adjust the widget-specific menu and card settings in `config.yaml`, then refine the matching classes in `styles.css`.

### Change fonts
Update the global `font-family` rule in `styles.css`.

### Change widget spacing
Edit `.widget`, `.widget-container`, and individual widget CSS blocks in `styles.css`.

### Add or remove widgets
Update both `config.yaml` and `styles.css` if the new widget needs custom styling.

## Security note

Your current weather widget contains a visible API key in `config.yaml`. If this repository will be public, it is safer to regenerate that key or move to a private workflow before publishing.

## Recommended `.gitignore`

Use this `.gitignore` in the repository root:

```gitignore
# Logs
*.log
yasb.log*
logs/

# Backup files
*.backup
*.bak
*.old
*.orig
*.tmp
*~

# Editor settings
.vscode/
.idea/

# Windows junk
Thumbs.db
Desktop.ini

# Python cache
__pycache__/
*.pyc
```

## Troubleshooting

### Icons do not render correctly
Install and enable a Nerd Font that contains the glyphs used by the widgets.

### Komorebi widgets do not behave as expected
Make sure `komorebic` is installed correctly and available in `PATH`.

### Weather does not update
Check the API key, internet connection, and location format.

### Media widget stays empty
Make sure a supported media session is active in Windows.

### The bar does not reload properly
Restart YASB fully and confirm there are no syntax issues in `config.yaml` or invalid selectors in `styles.css`.

## What to commit

These files are enough for sharing the actual setup:

- `config.yaml`
- `styles.css`
- `README.md`
- `.gitignore`
- `yasbbar.png` or `screenshots/yasbbar.png`

Avoid committing logs, backups, temporary files, or machine-specific junk.