# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.56 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream). v1.56 fixes what the phone proved broken in v1.55: Lantern + URnetwork exec their cores from nativeLibraryDir (SELinux error=13 from filesDir is gone; the two .so files now ship in the host APK), OpenVPN fetched configs connect through the WARP leg + loopback HTTP proxy (never direct) with auto-filled free credentials and no credentials dialog, Firefox login/signup only through the in-app WebView sheet (native sign-in + CAPTCHA pre-solve removed; empty cards fixed), top insets on all 5 module pages, and the real official brand icons; module version is "3". The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old `.promod.zip` / `-2` files are still in the tree for the v1.55 test build.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-3.promod.tar.xz` | 2955980 | `0f471c2bc5928ef80be5fdd28fb0ec13cebf5d19c1c582cd715e8048098812bb` | OpenVPN profiles (.ovpn import, free account, free-config fetch) |
| firefox | `firefox/firefox-3.promod.tar.xz` | 19425776 | `c79ece8f105bd247cbc01c90961ddfc5afdb3e984de9e6498fa04421d62a9ec2` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-3.promod.tar.xz` | 57196 | `f7928479c26d10cf99033f41d952770bfc0b3c980b6b2b86edb542d7fc5120d0` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-3.promod.tar.xz` | 120044 | `bc4721ef663572b13e926b695768060303ee17fed332b9a90630a87099463374` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-3.promod.tar.xz` | 198660 | `31005a55a088bab959bd8a68f355753fc4a017bd800999f6955a73bf8f8787b8` | Emergency connect (one-tap best config, ping-sorted) |

Total of all 5 modules: 22757656 bytes.
