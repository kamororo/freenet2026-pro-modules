# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.70 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

Modules are `.promod.tar.xz` (USTAR tar + xz -6, single stream). 2026-12-14 v1.70 wave 2 audit-fix updates: lantern 9, urnetwork 11, emergency 8, cloudflare 4, v2ray 5, openvpn 13 (force-stop instead of refusals, honest green on traffic proof, dead-button self-heal, winner-memory fixes, secure credential storage, calmer v2ray night background). Catalog: openvpn 13, firefox 12, lantern 9, urnetwork 11, emergency 8, cloudflare 4, v2ray 5, warp 1 (built-in). The app fetches `modules.json`, then downloads `<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and verifies SHA-256 + size before installing (fail closed). The old files are still in the tree for older test builds.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-13.promod.tar.xz` | 2998864 | `c03ee78eff23560fba6bc7d5fff9297887e27d437e765a0c521f245ca161ba01` | OpenVPN profiles (.ovpn import, free account, free-config fetch) |
| firefox | `firefox/firefox-12.promod.tar.xz` | 19444960 | `4d8c39b93ba2e5e034427c06688c8a63b38af853f2bde998518e79e416431572` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-9.promod.tar.xz` | 15037724 | `6fe044d0627fcb3142e3c9efb97ea3ec128bc3f30663ff8f7bd9b9c32833cfc8` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-11.promod.tar.xz` | 11931124 | `7cac1cbb02d4725d649d75302fe0a8677d8651cb71adda63f0f4c1775e615ce3` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-8.promod.tar.xz` | 101944 | `b4f221b80f5a2fc69a8d0993b89f6c122058f1295515424b0fdb278df2331666` | Emergency connect (one-tap best config, ping-sorted) |
| cloudflare | `cloudflare/cloudflare-4.promod.tar.xz` | 183988 | `7335c129fe74d80ac1ba1ee8a2233ee04ac79e6f7e9cc17772cd2e400872093b` | Cloudflare (own-account panel, configs, Telegram proxy) |
| v2ray | `v2ray/v2ray-5.promod.tar.xz` | 389740 | `68491da6f33bdd639984347eb937a94699b65aef3676b3cb18c6e6894245e8e1` | v2ray (config list, free configs, subscriptions, speedtest) |
| warp | `warp/warp-1.promod.tar.xz` | 1780 | `570c9e53b82266eda2dc7c06a232c5b51cb3254db46c0a0bd666f9ec2d60c456` | Built-in WARP section (bundled in app, updatable) |

Total of all modules: 50090124 bytes.
