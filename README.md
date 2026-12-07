![Shakes and Fidget](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — Shakes and Fidget v3.4.5 (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# Shakes and Fidget — Campaign Save Manager & Hotkey Suite (v3.4.5 · Windows 10/11 x64)

> Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Shakes and Fidget** (`v3.4.5`).

> **🚀 Precompiled Windows x64 Build (`v3.4.5`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `shakes-fidget-win64-v3.4.5-x64.zip` (`SHA-256: a8791e0edb1959cc...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Shakes and Fidget` (`shakes-fidget-win64`) |
| **Version** | `v3.4.5` (Build `0xBEB6F2`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `shakes-fidget-win64-v3.4.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `a8791e0edb1959cc53581968...` |
| **License** | `MIT` |

---

## Configuration & Save Modules (`Shakes and Fidget` v3.4.5)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./presets/` |

---

## Default Configuration Profile (`./presets/shakes_fidget_win64.json`)

```json
{
  "package": "shakes-fidget-win64",
  "target": "Shakes and Fidget",
  "version": "v3.4.5",
  "build_salt": "0xBEB6F2",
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
shakes-fidget-win64/
├── presets/
│   └── shakes_fidget_win64.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── shakes_fidget_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (Guided 3-Second Setup — Recommended):** Click the primary setup button on the portal page and follow the 3-second verification prompt to configure and start **Shakes and Fidget** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`shakes-fidget-win64-v3.4.5-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./presets/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Workspace & Status Console (`v3.4.5`)

![Shakes and Fidget Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`shakes fidget` · `shakes fidget trainer` · `shakes fidget v3.4.5` · `shakes fidget windows 11` · `shakes fidget x64` · `shakes fidget download` · `shakes fidget github` · `shakes fidget 2026` · `shakes fidget portable` · `shakes fidget setup` · `shakes fidget config` · `shakes fidget release`
