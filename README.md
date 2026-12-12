# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.63 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream). v1.63 fixes the v1.62 phone verdict: Firefox guardian-pass bounded retries with staged logging, OpenVPN list re-render fix, reviver gate dialog for Firefox/URnetwork, exact feature texts, frameless icons, whole-app night-mode sweep, real Cloudflare icon. Catalog: openvpn 8, firefox 9, lantern 7, urnetwork 8, emergency 7, cloudflare 3, v2ray 4 (all minAppVersion 64). The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old files are still in the tree for older test builds.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-8.promod.tar.xz` | 2990176 | `e225d10998e2cb56474e2eb0f7e02dee2fe2ce0def347b699655a8d1d3b66602` | OpenVPN profiles (.ovpn import, free account, free-config fetch) |
| firefox | `firefox/firefox-9.promod.tar.xz` | 19404976 | `7af5928bc7d70943f80eaa79c4cfcc19bd6e83a12be97de5322768ffd084c994` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-7.promod.tar.xz` | 15034760 | `b84d421ce82e506ff48e021985af639e68f878233055803b46d823977c2c2416` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-8.promod.tar.xz` | 11922256 | `155b7f82bf4b8e087978cdf9c97e863c8eee334638266707587e144885ef3668` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-7.promod.tar.xz` | 99416 | `fb9e6dcfa831ef42650fb764a3c1500dad7329a26176de544eb084ed48f7e7d2` | Emergency connect (one-tap best config, ping-sorted) |
| cloudflare | `cloudflare/cloudflare-3.promod.tar.xz` | 182652 | `739e0e9e20486dbeb4ca95fdb9fe3ea388c26df4b035ee991f6ed64685e912c2` | Cloudflare (own-account panel, configs, Telegram proxy) |
| v2ray | `v2ray/v2ray-4.promod.tar.xz` | 388300 | `2c24c8afee2cbfe3bb88f1c89853c5d8543c492fe8c48cb7697be07471b365a5` | v2ray (config list, free configs, subscriptions, speedtest) |

Total of all 7 modules: 50022536 bytes.
