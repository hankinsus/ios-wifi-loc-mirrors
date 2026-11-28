# packages/ — offline PyPI artifacts

This directory is an unmodified backup of official PyPI wheels and source
distributions needed to install `pymobiledevice3==11.63.1` and its runtime
dependencies (no pytest / mkdocs extras).

## Offline install (verified)

On a machine with Python 3.10–3.13 (Linux x86_64 / aarch64, or Windows amd64):

```bash
pip install --no-index --find-links packages pymobiledevice3==11.63.1
```

That command was verified on Linux x86_64, Python 3.13, using only the files
in this directory (no network).

`requirements-lock.txt` lists every package version actually present here.
Some packages appear at more than one version because the Linux and Windows
resolvers (and different Python versions) picked different compatible
releases. pip will choose a file that matches the current interpreter and
platform.

`SHA256SUMS` can be checked with `sha256sum -c SHA256SUMS` (run it inside
this directory).

## What is included

- Official `pymobiledevice3-11.63.1-py3-none-any.whl` and
  `pymobiledevice3-11.63.1.tar.gz` from PyPI
- Runtime dependency wheels for:
  - Linux manylinux x86_64 and aarch64
  - Linux musllinux x86_64 and aarch64 (useful on musl / OpenWrt)
  - Windows amd64 (`win_amd64`), including `pywin32`
- Source distributions (sdists) where PyPI publishes them
- `sslpsk-pmd3==1.2.2` for Python &lt; 3.13

## Notes

- Python 3.9 is declared by pymobiledevice3, but current runtime pins such as
  `typer>=0.25` (Python ≥ 3.10) did not resolve a complete 3.9 set.
- The macOS-only dependency `ioregistry` is not included.
- `developer-disk-image` here is only the small PyPI helper package. It does
  **not** contain Apple Developer Disk Images (those are proprietary and are
  not vendored in this repository).
- 32-bit Windows (`win32`) is not included: some binary deps (notably `av`)
  have no `win32` wheels.
