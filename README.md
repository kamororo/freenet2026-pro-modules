# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.60 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream). v1.60 fixes the v1.59 phone verdict: module downloads no longer hang (stall watchdog + auto-retry with Range resume, tap-to-cancel, clean restart after a zero-progress attempt — host side); the v2ray page spacing matches the source (insets were triple-counted) and its icon is the real official v2rayNG icon; Lantern logs when it connects via the Config Reviver engine. Catalog: lantern 6, v2ray 2 (minAppVersion 61); the other five modules are unchanged. The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old files are still in the tree for older test builds.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-6.promod.tar.xz` | 2965840 | `3f1dcc3f10508580bfdbf795248a3f5a310adeacce6448e30571ddfff8f6ed34` | OpenVPN profiles (.ovpn import, free account, free-config fetch) |
| firefox | `firefox/firefox-6.promod.tar.xz` | 19384968 | `1a866a0c77e603ae58f6613872b44e12e39f0e7b273a15cf24f8746a06e45a24` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-6.promod.tar.xz` | 15037576 | `fb80de931e0dd739c6e2178b31910239f2a135fb241386ca9929d2c9f60a8c1f` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-7.promod.tar.xz` | 11932744 | `96c5ac72cb47011c98c526849e32710500e8c3a01645c7fab62e59035deae2a2` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-6.promod.tar.xz` | 99268 | `eaa6b2745219138c414355624d38eccbf4bc356ef5c99bf828a47e4d22207673` | Emergency connect (one-tap best config, ping-sorted) |
| cloudflare | `cloudflare/cloudflare-1.promod.tar.xz` | 218376 | `f8a4cecbe76dbce0c7189d7260a2d313dc26a6b2c8f01b89d3104e8f3b71b472` | Cloudflare (own-account panel, configs, Telegram proxy) |
| v2ray | `v2ray/v2ray-2.promod.tar.xz` | 378076 | `91f680514e94c4852d62edb322f495447020c0546a843267a9dac012137c0e54` | v2ray (config list, free configs, subscriptions, speedtest) |

Total of all 7 modules: 50016848 bytes.
