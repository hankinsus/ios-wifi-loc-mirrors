# License and upstream notice

This repository is an **unmodified backup** of third-party tools for
`openwrt-ios-wifi-location`. Nothing in this tree is claimed as original
work of the backup maintainers. Every bundled project keeps the license
and copyright files shipped by its upstream authors.

If you use, distribute, or build from these files, you must follow the
corresponding upstream license.

## pymobiledevice3

- Upstream: https://github.com/doronz88/pymobiledevice3
- Version / tag: 11.63.1 / `v11.63.1` (`633c1ae099e298b2236c21991fa9fe0305b9b9b3`)
- License: GPL-3.0-or-later
- Files: `pymobiledevice3-11.63.1/LICENSE`
- Official PyPI artifacts also sit in `packages/`

Runtime Python dependencies in `packages/` are official PyPI files. Each
wheel or sdist carries its own license in the usual package metadata /
`LICENSE` files inside the archive. Notable examples include
`cryptography`, `Pillow`, `av` (PyAV), `qh3`, `fastapi`, and `pywin32`.

## libimobiledevice project family

All of these come from https://github.com/libimobiledevice :

| Project | Tag (this snapshot) | License files in the source tree |
| --- | --- | --- |
| libimobiledevice | 1.4.0 | `COPYING`, `COPYING.LESSER` (LGPL-2.1-or-later / GPL) |
| libimobiledevice-glue | 1.3.3 | `COPYING` (LGPL) |
| libplist | 2.8.1 | `COPYING`, `COPYING.LESSER` |
| libusbmuxd | 2.1.1 | `COPYING` (LGPL) |
| usbmuxd | 1.1.1 | `COPYING.GPLv2`, `COPYING.GPLv3` |
| libtatsu | 1.1.1 | `COPYING` (LGPL) |

Additional untagged source trees used by OpenWrt 24.10:

- `libimobiledevice-openwrt-24.10-9ccc5222/` (same licenses as libimobiledevice)
- `usbmuxd-openwrt-24.10-360619c5/` (same licenses as usbmuxd)

Full git history for each official repository is also stored as a
`*.git-bundle` next to these trees.

## Leaflet

- Upstream: https://github.com/Leaflet/Leaflet
- Tag: `v1.9.4`
- License: BSD 2-Clause (`leaflet-1.9.4/LICENSE`)
- Copyright: Volodymyr Agafonkin; CloudMade (see the LICENSE file)

## Restore a git bundle

```bash
git clone libimobiledevice.git-bundle libimobiledevice
cd libimobiledevice
git checkout 1.4.0
```

The same pattern works for the other `*.git-bundle` files and for
`pymobiledevice3-11.63.1.git-bundle` (checkout `v11.63.1`).
