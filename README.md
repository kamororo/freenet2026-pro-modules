# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.55 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream). v1.55 REBUILDS all 5 module dexes for parity with the v2.36 source (OpenVPN/Firefox/Lantern/URnetwork/Emergency engines, log mirrors, page layouts); module version is "2". The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old `.promod.zip` files are still in the tree for the v1.52/v1.53/v1.54 test builds.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-2.promod.tar.xz` | 3008544 | `024bc34c03d737a65bc6bdc6b1b500bdee6d2b36866d4cbf4876945cbc591b8c` | OpenVPN profiles (.ovpn import, TunnelBear, VPNGate) |
| firefox | `firefox/firefox-2.promod.tar.xz` | 19385408 | `aabb90eece673309f0a975c0ef4a8e9ed56fd17025f6f3e71813e4708a02c58a` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-2.promod.tar.xz` | 15050996 | `0b75b21218655722df6500b2e4cfd30ec4d2c467827aeb16359884af3ecffa05` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-2.promod.tar.xz` | 11965828 | `17b9d4723396e86bb81451eaba469688252d4829945e8b20895a2f6591eab468` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-2.promod.tar.xz` | 98424 | `664d7fcb15d5245bdd7206824dea0d1e4eea13d89d101ca8339fe29259d6b9db` | Emergency connect (one-tap best config, ping-sorted) |

Total of all 5 modules: 49509200 bytes.
