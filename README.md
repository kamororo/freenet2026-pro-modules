# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.68 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream). 2026-12-14 per-section updates: openvpn 10 (disconnect stays on page, force-stop on tap, fetch through in-app connection, themed dialogs), firefox 12 (chosen exit country honoured, options fixed, themed dialogs), lantern 8 + urnetwork 9 (themed dialogs). Catalog: openvpn 10, firefox 12, lantern 8, urnetwork 9, emergency 7, cloudflare 3, v2ray 4, warp 1 (built-in). The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old files are still in the tree for older test builds.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-10.promod.tar.xz` | 2993292 | `268300f36d7225f98df275f63dacd11ab0125c029339209801d1a8c22bafbaf8` | OpenVPN profiles (.ovpn import, free account, free-config fetch) |
| firefox | `firefox/firefox-12.promod.tar.xz` | 19444960 | `4d8c39b93ba2e5e034427c06688c8a63b38af853f2bde998518e79e416431572` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-8.promod.tar.xz` | 15022216 | `86b14e66e9faa2e457d50c2f7a158d6b0fc8692779d248fe292515377113d759` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-9.promod.tar.xz` | 11934640 | `ea2700ab15f0dcb34ccbcb73908483e32eeb3e57949ab280cc970444d01ebda7` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-7.promod.tar.xz` | 99416 | `fb9e6dcfa831ef42650fb764a3c1500dad7329a26176de544eb084ed48f7e7d2` | Emergency connect (one-tap best config, ping-sorted) |
| cloudflare | `cloudflare/cloudflare-3.promod.tar.xz` | 182652 | `739e0e9e20486dbeb4ca95fdb9fe3ea388c26df4b035ee991f6ed64685e912c2` | Cloudflare (own-account panel, configs, Telegram proxy) |
| v2ray | `v2ray/v2ray-4.promod.tar.xz` | 388300 | `2c24c8afee2cbfe3bb88f1c89853c5d8543c492fe8c48cb7697be07471b365a5` | v2ray (config list, free configs, subscriptions, speedtest) |
| warp | `warp/warp-1.promod.tar.xz` | 1780 | `570c9e53b82266eda2dc7c06a232c5b51cb3254db46c0a0bd666f9ec2d60c456` | Built-in WARP section (bundled in app, updatable) |

Total of all modules: 50067256 bytes.
