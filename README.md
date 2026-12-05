# Glove80 ZMK Config — Graphite + QWERTY • Dual-OS (Mac/Win) • Python / SQL / Rust • Norwegian

Cross-platform ergonomic keyboard setup designed for **Python, SQL, Rust**, **Helix**, **English + Norwegian (`æ`, `ø`, `å`)**, and seamless **macOS ↔ Windows** switching.

- **Visual Interactive Editor**: Open this repo directly in **[Nick Coutsos's Keymap Editor](https://nickcoutsos.github.io/keymap-editor/)** for two-way visual editing.
- **Automated Visual Diagram**: Every push to `config/glove80.keymap` renders an updated SVG via `keymap-drawer` below.
- **Host Dotfiles (Kanata / Ghostty / WezTerm / Helix)**: Managed in [`johalnes/dev-environmet`](https://github.com/johalnes/dev-environmet).
- **Android Touchscreen (HeliBoard)**: Import [`android/graphite_no.json`](android/graphite_no.json) (Graphite with long-press `a→å`, `e→æ`, `o→ø`).

---

## Visual Keymap Diagram

![Glove80 Keymap](keymap-drawer/glove80.svg)

*(Rendered automatically by `.github/workflows/draw-keymaps.yml` on push.)*

---

## Key Features

- **Dual Base Layouts**: **Graphite** (default, standard US shift-pairs) + **QWERTY** fallback + **NoHRM** modes for gaming/bursts.
- **TailorKey-Style Dual-OS Switching**:
  - `Magic + 1` → **BT0 (macOS)** + `GRAPHITE_MAC` (blue glow)
  - `Magic + 2` → **BT1 (Windows)** + `GRAPHITE_WIN` (green glow)
  - `Magic + B` / `L` → **USB Mac** / **USB Win**
  - `Magic + Y / H / A` → **Graphite** (`Mac` / `Win` / `NoHRM`)
  - `Magic + K / P / ,` → **QWERTY** (`Mac` / `Win` / `NoHRM`)
- **Bilateral Home-Row Mods (`CAGS` on Mac ↔ `GACS` on Win)**:
  - Middle finger (`T`/`A`) is always your primary shortcut mod (`Cmd` on Mac, `Ctrl` on Win).
  - Both ring fingers (`R`/`E`) emit **`LALT`** so Helix `Alt-*` commands work with either hand.
- **Python / SQL / Rust `SYMBOL` Layer** (Hold Left Thumb T2): 3×10 matrix matching MacBook Kanata 1:1.
- **Norwegian `SPECIAL` Layer** (Hold Right Thumb T2): `O → ø`, `A → å`, `E → æ` via **EurKEY `RALT`** (`RA(L)`, `RA(W)`, `RA(Q)`), identical on macOS and Windows.
- **Helix + Inverted-T `NAV` Layer** (Hold Left Thumb T1): Inverted-T arrows flanked by word/line jumps + OS-translated clipboard/tab shortcuts, with pure zero-latency `Space` and `Esc`.

---

## Building & Flashing

1. Push to `main` → **GitHub Actions** automatically builds `glove80.uf2` (download from the **Actions** tab) and updates `keymap-drawer/glove80.svg`.
2. Or build locally with `./build.sh` (macOS/Linux) or `build.bat` (Windows).
3. Put each Glove80 half into bootloader mode (`Magic + Esc/Semi` or double-tap reset) and copy `glove80.uf2` to both halves.

## Host Prerequisites

- Install **EurKEY** on macOS and Windows (US ANSI base, zero dead keys, `AltGr/Right Option + Q/W/L = æ/å/ø`).
- On macOS terminals (configured in `dev-environmet`): set **Left Option = Alt**, **Right Option = Normal/EurKEY** (`macos-option-as-alt = left` in Ghostty).
