# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.54 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream) since v1.54 — same payloads as the v1.52 `.promod.zip` files, repacked for a smaller download. The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old `.promod.zip` files are still in the tree for the v1.52/v1.53 test builds.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-1.promod.tar.xz` | 2965184 | `ebb3ad97221c26a9c5d8667a5f391d3ca5fa01047da1dc916236f77b210bec10` | OpenVPN profiles (.ovpn import, TunnelBear, VPNGate) |
| firefox | `firefox/firefox-1.promod.tar.xz` | 19384304 | `78e7110a172ba9f0e70f1cba2259a73477516a79d9c2f9fc8d05032f2f39c01c` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-1.promod.tar.xz` | 15033056 | `c2fab83d8fe23ba9c78d534eff608ffb733c7d6c7d84e53568dbf50daa32296f` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-1.promod.tar.xz` | 11960776 | `9f8b5923c199d198712f5eab37edba6927d796ed349686d209dd173fc55fb364` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-1.promod.tar.xz` | 90208 | `be8384d2b4949b628357b2fb65993eb22323df1af28b2e8b546bfbe8d3fdd425` | Emergency connect (one-tap best config, ping-sorted) |

Total of all 5 modules: 49433528 bytes.
