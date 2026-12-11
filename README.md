# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.58 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream). v1.58 fixes what the phone proved broken in v1.57: OpenVPN loads its own per-loader copy of libovpn3.so (the shared .so was "already opened by ClassLoader" on every second attempt, and the WARP leg never ran because the load aborted first) and surfaces the real connect error instead of silently doing nothing; Firefox SHOWS the FxA confirmation page visibly in-sheet (v1.57 hid it behind a failure card) with a confirmation watcher, and native sign-in is deleted entirely; URnetwork launches its Go core through an LD_PRELOAD argv shim so flag.Parse sees -state/-account (the linker64 prefix made Go stop parsing at the core path). Lantern and Emergency are unchanged (version "4"). Catalog version is "5" for the three fixed modules so installed v4 modules re-download. The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old `.promod.zip` / `-4` files are still in the tree for the v1.57 test build.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-5.promod.tar.xz` | 2962604 | `38e755ff4811c1216521fea820aec759882f9d63b437024a2c3724dabaaf8dd7` | OpenVPN profiles (.ovpn import, free account, free-config fetch) |
| firefox | `firefox/firefox-5.promod.tar.xz` | 19384864 | `ff78d64fa97a82d0a08ef8fcb6918edbbf373ed58bdd46f4e644429d9ba7211e` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-4.promod.tar.xz` | 15017728 | `d628bb90866dc22e2ebc4b1e3e18af3a26e21961f0642ffb305fe3df1f845e20` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-5.promod.tar.xz` | 11932520 | `b1a6a7ce25208ff0c5ded7c36f03ec38b04a522211c97f9bb37f6fd590ef4a12` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-4.promod.tar.xz` | 198640 | `b3166f39d96bbb48dfddcf1b8015737f8bac4524111a761ac8bbbc12dab17c2c` | Emergency connect (one-tap best config, ping-sorted) |

Total of all 5 modules: 49496356 bytes.
