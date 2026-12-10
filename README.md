# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.51 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

The app fetches `modules.json`, then downloads `<id>/<fileName>` from
`raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and
verifies SHA-256 + size before installing (fail closed).

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-1.promod.zip` | 4105933 | `c7cf5303e0e8b11361eeea6b8ca588ae54d0f3341fb42fcb9c2e1185ced0dbb5` | OpenVPN profiles (.ovpn import, TunnelBear, VPNGate) |
| firefox | `firefox/firefox-1.promod.zip` | 28899337 | `d212bc9307ea2cc2cdabcbcfe4717090d0f56e02a85a5130bfb645616b622513` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-1.promod.zip` | 68030862 | `d4fae7358557d8d7fb2483dd73ed1f5b03d24fd95a15ce310b7929ef4055c5b5` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-1.promod.zip` | 16998952 | `67d8b1bb6ff322e2490fd3308f33c32e22067e69ef454f51ce5acbd7c86c6333` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-1.promod.zip` | 93955 | `d45b0b0f06e2ac3b45b0d4825da5de0d457a33218d637f1232e088742100ba96` | Emergency connect (one-tap best config, ping-sorted) |

Total of all 5 modules: 118129039 bytes.
