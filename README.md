# freenet2026-pro-modules

Downloadable Pro module files for FreeNet2026-simple **v1.52 (TEST ONLY)**.
This repo holds module files only — app releases stay in `kamororo/freenet2026-simple` and the in-app updater never consults this repo, so v1.50 users receive nothing from here.

The app fetches `modules.json`, then downloads `<id>/<fileName>` from
`raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main` and
verifies SHA-256 + size before installing (fail closed). Lantern is
hosted as a release asset (tag `modules-v1`) because it is too big
for the GitHub REST APIs.

| module | file | size (bytes) | sha256 | what it adds |
|---|---|---|---|---|
| openvpn | `openvpn/openvpn-1.promod.zip` | 4105933 | `b92d0be928a19d2998d13fc3e4b5a99e220f94df43e3a63c408cc9068bd93f23` | OpenVPN profiles (.ovpn import, TunnelBear, VPNGate) |
| firefox | `firefox/firefox-1.promod.zip` | 28899336 | `051610fb305a5d744647068aa4a07b7602e519261fcdab217adf59b2824da4ae` | Firefox VPN (Mozilla account, sing-box, 50 GB/month) |
| lantern | `lantern/lantern-1.promod.zip` | 68030862 | `78a3a15d3c6edff4d55ba9f4d8844282533f879abcadc2818bb592c798846510` | Lantern (Go core, smart routing) |
| urnetwork | `urnetwork/urnetwork-1.promod.zip` | 16998952 | `227c97636d3f2d46b0be10c0570c985f63709a8f734eb2a92c26358e6d3d987c` | URnetwork (account + recovery phrase, Smart Iran) |
| emergency | `emergency/emergency-1.promod.zip` | 93955 | `9a678a24243c93de5fb67278201bed9e1723164960e9336d500a3592c9bc222c` | Emergency connect (one-tap best config, ping-sorted) |

Total of all 5 modules: 118129038 bytes.
