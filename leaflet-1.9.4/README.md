# Leaflet 1.9.4 (unmodified backup)

Upstream: https://github.com/Leaflet/Leaflet  
Official tag / release: `v1.9.4` (2023-05-18)  
License: BSD 2-Clause (see `LICENSE`)

This directory is a backup of the map library used by the
`openwrt-ios-wifi-location` web UI, which normally loads:

- https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.css
- https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.js

## Layout

- `dist/` — contents of the official GitHub release zip
  (`https://github.com/Leaflet/Leaflet/releases/download/v1.9.4/leaflet.zip`),
  including `leaflet.js`, `leaflet.css`, source maps, and `images/`.
- `leaflet-v1.9.4-official-release.zip` — that official zip, unchanged.
- `cdn-jsdelivr/dist/` — the exact jsDelivr CDN files (including images and
  source maps) for drop-in replacement of the two URLs above.
  `leaflet.css` matches the official release byte-for-byte.
  `leaflet.js` from jsDelivr is 11 bytes smaller than the official release
  file (147552 vs 147563 bytes); keep the CDN copy if you want a bit-exact
  match to the current UI URLs, or use `dist/` for the official release.
- `LICENSE` — from the official `v1.9.4` git tag.

The full Leaflet git history is not bundled here; the official tagged
release plus the exact CDN dist files are what this project needs to run
the map offline.
