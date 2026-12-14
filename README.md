# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.79 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream). 2026-12-15: new chain 1 section (combine two sections, chain 1 first hop + chain 2 through it) and chain-support updates emergency 9, v2ray 6, openvpn 14, lantern 10, cloudflare 5. Firefox, URnetwork and warp unchanged. The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old files are still in the tree for older test builds.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-14.promod.tar.xz` | 3000012 | `371c2a5b34b7e2eee2c474d02e6cbde0780163398d5d55c1830fb11c1c3b40e2` | OpenVPN profiles (.ovpn import, free account, free-config fetch) |
| firefox | `firefox/firefox-12.promod.tar.xz` | 19444960 | `4d8c39b93ba2e5e034427c06688c8a63b38af853f2bde998518e79e416431572` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-10.promod.tar.xz` | 15027588 | `0c25180f09e33cefa56dbeffc4880ab7bb195d324dc71adc4aa6c50ec5b53c49` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-11.promod.tar.xz` | 11931124 | `7cac1cbb02d4725d649d75302fe0a8677d8651cb71adda63f0f4c1775e615ce3` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-9.promod.tar.xz` | 102116 | `7386e1308e2b5f197455735d404dd4e9452e668c5fc30d41588284f3ff67d9e7` | Emergency connect (one-tap best config, ping-sorted) |
| cloudflare | `cloudflare/cloudflare-5.promod.tar.xz` | 184220 | `d8f7230b30c8fb7a4584ff30fe3e17b7a0f24509e860d03cf5d85148309f1098` | Cloudflare (own-account panel, configs, Telegram proxy) |
| v2ray | `v2ray/v2ray-6.promod.tar.xz` | 389936 | `169714545d7ca5e48e5bacdc8c98587ab2338e002a239aac189eb434a6445d2c` | v2ray (config list, free configs, subscriptions, speedtest) |
| chain | `chain/chain-1.promod.tar.xz` | 21796 | `e72744318e6852e5e032f3f816d349f1378054175ce303dfd3b80d9da1235645` | Chain connect (combine two sections: chain 1 first hop, chain 2 through it) |
| warp | `warp/warp-5.promod.tar.xz` | 6792 | `d6830224e68a8d88355cf6f1f1c4f433b96b9c61c5ac4694deddf42aaf6c548d` | Built-in WARP section (bundled in app, updatable) |

Total of all modules: 50108544 bytes.
