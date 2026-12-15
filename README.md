# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.82 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream). 2026-12-15: full-app audit fixes waves 1+2 (chain 5, emergency 11, lantern 12, openvpn 16, cloudflare 6, v2ray 7, urnetwork 13; openvpn/v2ray need app vc83). Firefox and warp unchanged. The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old files are still in the tree for older test builds.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-16.promod.tar.xz` | 3044212 | `ebddada548d3d14d1590fd7e906576622e05830eeb0f0b7831ea5606dee0e65d` | OpenVPN profiles (.ovpn import, free account, free-config fetch) |
| firefox | `firefox/firefox-12.promod.tar.xz` | 19444960 | `4d8c39b93ba2e5e034427c06688c8a63b38af853f2bde998518e79e416431572` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-12.promod.tar.xz` | 15040860 | `20f21e66b1261ef7a6f2bd6a28ab6316acf8c21b3b48128bfecef65496f1df0d` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-13.promod.tar.xz` | 11929204 | `26c25eb46682e4d14719698c7d9976310a0ceb4d381f0d0c2a576eb6d875e73b` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-11.promod.tar.xz` | 105484 | `655916e09354d0ecf0d6464006a08c3deaff6db46d2decbc827ab5522ac5994c` | Emergency connect (one-tap best config, ping-sorted) |
| cloudflare | `cloudflare/cloudflare-6.promod.tar.xz` | 185384 | `fa6920c2cb2988afd39fe7da3ac932a7cb70fe6a2a184b15829eddd7bb9bb0f8` | Cloudflare (own-account panel, configs, Telegram proxy) |
| v2ray | `v2ray/v2ray-7.promod.tar.xz` | 391248 | `d27facc9f421f3a4ebfda679b31f1219f0496bd4ce66d5284f9f9ae9ca462eab` | v2ray (config list, free configs, subscriptions, speedtest) |
| chain | `chain/chain-5.promod.tar.xz` | 26156 | `b82a65adf52a3ed6f6071f3da2baaed199b9285cbf252258f0b0dd94dee9a77d` | Psiphon Pro (Psiphon through v2ray, Lantern, OpenVPN or Emergency connect) |
| warp | `warp/warp-5.promod.tar.xz` | 6792 | `d6830224e68a8d88355cf6f1f1c4f433b96b9c61c5ac4694deddf42aaf6c548d` | Built-in WARP section (bundled in app, updatable) |

Total of all modules: 50174300 bytes.
