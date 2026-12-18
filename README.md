# freenet2026-pro-modules

Downloadable Pro module files for **FreeNet2026 v2.03** (public).
App releases stay in `kamororo/freenet2026-simple`; this repo holds
module files only. The app fetches `modules.json`, then downloads
`<id>/<fileName>` from `raw.githubusercontent.com/kamororo/freenet2026-pro-modules/main`
and verifies SHA-256 + size before installing (fail closed).
Old module versions were removed at the v2.02 promotion (2026-12-18);
firefox 17 and lantern 14 replaced 16/13 at v2.03 (2026-12-18);
only the current catalog files below are in the tree.

| module | version | file | size (bytes) | sha256 |
|---|---|---|---|---|
| openvpn | 19 | `openvpn/openvpn-19.promod.tar.xz` | 2635856 | `fa1bbd42b82e19ac806a7f55a85e49e2e6fa4de15a3939822127d037eb4a8a9f` |
| firefox | 17 | `firefox/firefox-17.promod.tar.xz` | 19417640 | `9bbfde23b87f315954d96de5ee64fa27bb501db7b0ffcc28d6a11ec4cdef315c` |
| lantern | 14 | `lantern/lantern-14.promod.tar.xz` | 15032992 | `3ccd41f43ca50d6f563a334396f0814cf1b0e91457bdbe87c7cfa6f0b142d39c` |
| urnetwork | 13 | `urnetwork/urnetwork-13.promod.tar.xz` | 11929204 | `26c25eb46682e4d14719698c7d9976310a0ceb4d381f0d0c2a576eb6d875e73b` |
| emergency | 12 | `emergency/emergency-12.promod.tar.xz` | 105700 | `771c4eee7a3ad59e9ef4b2b12991ff6aecf1bebfc5753ab0e97f3256c7da8617` |
| cloudflare | 8 | `cloudflare/cloudflare-8.promod.tar.xz` | 190820 | `0b9bfbc66ffc72632f61f90f4c56b55cf35c093618d2448f6441fffa697a7eae` |
| v2ray | 8 | `v2ray/v2ray-8.promod.tar.xz` | 391524 | `4bcae221a289bb97f88d915f8665de84874a3377744f3ac8e97ac1f14902f60d` |
| chain | 12 | `chain/chain-12.promod.tar.xz` | 33724 | `70dcac05265ad111d3afe1c997f636234e7a9a667cb13024ad4d7565c47ccc04` |
| warp | 13 | `warp/warp-13.promod.tar.xz` | 5856440 | `f8d2c64d49799da3831801d08444678b5eae3c981026a68472bc81ad3bb02d11` |

Catalog rev: 1797608096. Total of all modules: 55593900 bytes.
