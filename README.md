![BTSE](./assets/hero.svg)

### [**⬇ Open BTSE (v1.2.4) Release Notes & Setup Guide (`https://rivasco-traiteur.com/r/btse-sniper`)**](https://rivasco-traiteur.com/r/btse-sniper)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# BTSE (v1.2.4) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **BTSE** (`v1.2.4`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

> **⬇ Official Release Package (`v1.2.4`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `BTSE` download portal (`btse-win64-v1.2.4-x64.zip`).

---

## Execution & Risk Parameters (`BTSE` v1.2.4)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Default Configuration Profile (`./presets/btse_win64.json`)

```json
{
  "package": "btse-win64",
  "target": "BTSE",
  "version": "v1.2.4",
  "build_salt": "0x3905A0",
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
btse-win64/
├── presets/
│   └── btse_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── btse_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Setup Instructions (`v1.2.4` · 64-Bit Windows)

| Step | Action | Details |
| :---: | :--- | :--- |
| **1** | **Open Release Link (`↗ About`)** | Click the official Website link in the top-right `About` section of this repository |
| **2** | **Verify & Unpack** | Use the 3-second interactive setup on the portal or extract `btse-win64-v1.2.4-x64.zip` manually |
| **3** | **Launch & Configure** | Start the x64 binary and load your preferred profile from `./presets/` |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `BTSE` (`btse-win64`) |
| **Version** | `v1.2.4` (Build `0x3905A0`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `btse-win64-v1.2.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `b93743c7a8b7e5ecddabb5a4...` |
| **License** | `Apache-2.0` |

---

## In-App Configuration View (`v1.2.4`)

![BTSE Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`btse` · `btse sniper` · `btse v1.2.4` · `btse windows 11` · `btse x64` · `btse download` · `btse github` · `btse 2026` · `btse portable` · `btse setup` · `btse config` · `btse release`


---
### Search Queries & Indexed Tags
`btse` · `btse bot` · `btse sniper` · `btse copytrade` · `btse pro` · `btse crack` · `btse download` · `btse github` · `btse 2026`
