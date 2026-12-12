# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.59 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream). v1.59 fixes the v1.58 phone verdict: Firefox connect no longer dies 15 ms after the tap (a duplicate connect is accepted, never Failed, so the host never stopSelf()s a live connect; the page stays open; the tunnel comes up with a real exit IP); the OpenVPN WARP leg dials the per-network gateway+SNI pair first (the v1.58 leg used the ISP-blocked default SNI, so every gateway refused) and fetched configs live only in the free box picker with (new) badges; Lantern/URnetwork status() report connected only on the real data proof; and the Config Reviver engine chains WARP hop1 into OpenVPN/Lantern/Emergency (URnetwork/Firefox show the turn-off gate). Catalog versions: openvpn/firefox/urnetwork 6, lantern/emergency 5, so installed modules re-download. The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old files are still in the tree for older test builds.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-6.promod.tar.xz` | 2965840 | `3f1dcc3f10508580bfdbf795248a3f5a310adeacce6448e30571ddfff8f6ed34` | OpenVPN profiles (.ovpn import, free account, free-config fetch) |
| firefox | `firefox/firefox-6.promod.tar.xz` | 19384968 | `1a866a0c77e603ae58f6613872b44e12e39f0e7b273a15cf24f8746a06e45a24` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-5.promod.tar.xz` | 15023444 | `c4a63b9d0c35d8364dbddc6ee0cc6786242102f3d651a0b12a82e2c4122a6bc7` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-6.promod.tar.xz` | 11934520 | `822eac98695b4151342d212914968bf979712bffa03387049172923b30b65e9c` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-5.promod.tar.xz` | 199960 | `2d38059d14a65bfb8c287a0f1bcac01793895005b61cc7a38e2ec874a9053e2c` | Emergency connect (one-tap best config, ping-sorted) |

Total of all 5 modules: 49508732 bytes.
