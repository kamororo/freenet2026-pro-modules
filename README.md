# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.61 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream). v1.61 fixes the v1.60 phone verdict: reviver private WARP builds exactly like main WARP (SNI scan, own identity); OpenVPN gateway leg full dial strategy; Firefox staged libbox load with crash breadcrumb; home config sheets with live ping; Cloudflare method gating. Catalog: openvpn 7, firefox 7, cloudflare 2, v2ray 3 (minAppVersion 62); lantern/urnetwork/emergency unchanged. The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old files are still in the tree for older test builds.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-7.promod.tar.xz` | 2963368 | `0f5906d524856be12be320f98fbb6614da8cdcfd039c2dff63bdf97be1d8eceb` | OpenVPN profiles (.ovpn import, free account, free-config fetch) |
| firefox | `firefox/firefox-7.promod.tar.xz` | 19390848 | `070ae6054fffecb6042f6d998242dc3814e6f8730155d3b82688dc5357fbbeca` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-6.promod.tar.xz` | 15037576 | `fb80de931e0dd739c6e2178b31910239f2a135fb241386ca9929d2c9f60a8c1f` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-7.promod.tar.xz` | 11932744 | `96c5ac72cb47011c98c526849e32710500e8c3a01645c7fab62e59035deae2a2` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-6.promod.tar.xz` | 99268 | `eaa6b2745219138c414355624d38eccbf4bc356ef5c99bf828a47e4d22207673` | Emergency connect (one-tap best config, ping-sorted) |
| cloudflare | `cloudflare/cloudflare-2.promod.tar.xz` | 219760 | `32486067cf98b4d11a8fc5ede4f512175e12ad8616985b613db3e05451afe39a` | Cloudflare (own-account panel, configs, Telegram proxy) |
| v2ray | `v2ray/v2ray-3.promod.tar.xz` | 378476 | `6d8f9d48fbcba8af07d782b6d724c7220b6069cfed5f89c540c55013d8294cb9` | v2ray (config list, free configs, subscriptions, speedtest) |

Total of all 7 modules: 50022040 bytes.
