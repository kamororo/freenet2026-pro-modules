# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.57 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream). v1.57 fixes what the phone proved broken in v1.56: Lantern + URnetwork exec their cores through /system/bin/linker64 from the module lib dir (the v1.56 host-APK bundling made the APK 82.8 MB, which the user rejected — the two .so files are back in their modules only), OpenVPN gets a tap-only pill toggle (the native Switch swallowed taps and drags never connected) and raises the WARP leg on demand at connect time (no saved gateway required), Firefox's page is rebuilt to the source layout (green buttons, header, pill-toggle connect box, collapsed options, quota bar + reset date), and Emergency is unchanged; module version is "4". The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old `.promod.zip` / `-2` / `-3` files are still in the tree for the v1.55/v1.56 test builds.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-4.promod.tar.xz` | 2960032 | `a8f5aa7fe80681f3430d68f05bc45a7fb06d6c9db5f9924750e462e2d0eaf880` | OpenVPN profiles (.ovpn import, free account, free-config fetch) |
| firefox | `firefox/firefox-4.promod.tar.xz` | 19425336 | `9e863d86a0529824ac706d2525644bfd0a6ff7418e19879904fb4d5d5302d380` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-4.promod.tar.xz` | 15017728 | `d628bb90866dc22e2ebc4b1e3e18af3a26e21961f0642ffb305fe3df1f845e20` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-4.promod.tar.xz` | 11929880 | `409f5482df7116b3f036e14eb4cbddef6b57cbc04c4fc7341c769315dc3d3a1f` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-4.promod.tar.xz` | 198640 | `b3166f39d96bbb48dfddcf1b8015737f8bac4524111a761ac8bbbc12dab17c2c` | Emergency connect (one-tap best config, ping-sorted) |

Total of all 5 modules: 49531616 bytes.
