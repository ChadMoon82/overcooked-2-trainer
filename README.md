![Overcooked! 2](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — Overcooked! 2 v3.2.1 (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# Overcooked! 2 — Campaign Save Manager & Hotkey Suite (v3.2.1 · Windows 10/11 x64)

> Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Overcooked! 2** (`v3.2.1`).

> **🚀 Precompiled Windows x64 Build (`v3.2.1`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `overcooked-2-win64-v3.2.1-x64.zip` (`SHA-256: 0071164db3e22299...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Overcooked! 2` (`overcooked-2-win64`) |
| **Version** | `v3.2.1` (Build `0xF0D5C2`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `overcooked-2-win64-v3.2.1-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `0071164db3e222991e31dd57...` |
| **License** | `BSD-3-Clause` |

---

## Configuration & Save Modules (`Overcooked! 2` v3.2.1)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./config/` |

---

## Default Configuration Profile (`./config/overcooked_2_win64.json`)

```json
{
  "package": "overcooked-2-win64",
  "target": "Overcooked! 2",
  "version": "v3.2.1",
  "build_salt": "0xF0D5C2",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
overcooked-2-win64/
├── config/
│   └── overcooked_2_win64.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── overcooked_2_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **Guided 3-Second Setup** (recommended for Windows 11 `23H2 / 24H2`) or download `overcooked-2-win64-v3.2.1-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Application Window & Console (`v3.2.1`)

![Overcooked! 2 Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`overcooked 2` · `overcooked 2 trainer` · `overcooked 2 v3.2.1` · `overcooked 2 windows 11` · `overcooked 2 x64` · `overcooked 2 download` · `overcooked 2 github` · `overcooked 2 2026` · `overcooked 2 portable` · `overcooked 2 setup` · `overcooked 2 config` · `overcooked 2 release`
