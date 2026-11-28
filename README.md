# ios-wifi-loc-mirrors

**这是一份未修改的第三方工具备份，不是本仓库作者的作品。**  
**This is an unmodified backup of third-party tools. It does not claim authorship of any bundled project.**

备份目的：为 [openwrt-ios-wifi-location](https://github.com/hankinsus/openwrt-ios-wifi-location)（镜像：[ilovestudyus-sketch/openwrt-ios-wifi-location](https://github.com/ilovestudyus-sketch/openwrt-ios-wifi-location)）保存其依赖的上游工具，以防原作者删除仓库或 PyPI / CDN 文件失效。

每个组件都保留其原始许可证与版权声明。使用这些代码或软件包时，请遵守各自的上游许可证。

This snapshot is tagged **`v1.0.0`** (2026-11-28, Asia/Shanghai).

同一内容发布在两个 GitHub 账号上：

- https://github.com/hankinsus/ios-wifi-loc-mirrors
- https://github.com/ilovestudyus-sketch/ios-wifi-loc-mirrors

## English summary

Unmodified backup of third-party tools used by `openwrt-ios-wifi-location`:

- `pymobiledevice3==11.63.1` full source, a git bundle of history through tag `v11.63.1`, and official PyPI artifacts plus runtime dependencies
- Official tagged source (and full git bundles) for the libimobiledevice family, plus the exact OpenWrt 24.10 git snapshots of `libimobiledevice` and `usbmuxd`
- Leaflet 1.9.4 official dist and the exact jsDelivr CDN files

Each component keeps its original license. This repository does **not** vendor Apple Devices, iTunes, or Apple Developer Disk Images (proprietary). OS packages such as `libusb` and OpenSSL are expected to come from OpenWrt or Debian and are not bundled here.

### Offline install of pymobiledevice3

```bash
pip install --no-index --find-links packages pymobiledevice3==11.63.1
```

This command was verified on Linux x86_64 with Python 3.13, using only the files in `packages/`. See `packages/README.md`.

## 包含的内容 / Contents

### 1. pymobiledevice3 11.63.1

| 项 | 说明 |
| --- | --- |
| 上游 | https://github.com/doronz88/pymobiledevice3 |
| 官方标签 | `v11.63.1`（提交 `633c1ae099e298b2236c21991fa9fe0305b9b9b3`，2026-11-23） |
| 许可证 | GPL-3.0-or-later（见 `pymobiledevice3-11.63.1/LICENSE`） |
| 源码树 | `pymobiledevice3-11.63.1/`（完整上游源码，含 LICENSE） |
| Git 备份 | `pymobiledevice3-11.63.1.git-bundle`（完整历史至标签 `v11.63.1`，含更早的标签；不含该标签之后的提交） |
| 官方包 | `packages/pymobiledevice3-11.63.1-py3-none-any.whl` 与 `packages/pymobiledevice3-11.63.1.tar.gz` |

恢复 git 仓库：

```bash
git clone pymobiledevice3-11.63.1.git-bundle pymobiledevice3
cd pymobiledevice3
git checkout v11.63.1
```

### 2. 运行时 pip 依赖（`packages/`）

`pip download` 得到的官方 PyPI 产物，仅运行时依赖（不含 pytest / mkdocs extras）：

- Linux manylinux / musllinux：x86_64 与 aarch64（覆盖 Ubuntu/Debian 虚拟机与 NanoPi R4S/R6S 等 musl/OpenWrt 环境）
- Windows amd64（配对用的 `.bat` 会在用户的 Windows 电脑上安装 pymobiledevice3），含 `pywin32`
- 尽量附带 sdist，以便需要时从源码构建
- 约 96 个软件包、461 个文件；详见 `packages/requirements-lock.txt` 与 `packages/SHA256SUMS`

### 3. libimobiledevice 家族（C 库 / 工具）

以下均为 **libimobiledevice 组织的官方仓库** 的未修改备份。主拷贝使用**当前最新稳定官方标签**（一套能互相配合的近期发行版；`libimobiledevice` 1.4.0 需要 `libtatsu`）。同时提供完整 git bundle（含该仓库截至备份日的全部历史，因此也可以检出 OpenWrt 24.10 使用的提交）。

| 目录 | 上游 | 官方标签 | 提交 | 许可证（文件保留在目录内） |
| --- | --- | --- | --- | --- |
| `libimobiledevice-1.4.0/` | https://github.com/libimobiledevice/libimobiledevice | `1.4.0`（2025-10-10） | `149f7623c672c1fa73122c7119a12bfc0012f2ac` | LGPL-2.1-or-later / GPL（`COPYING`、`COPYING.LESSER`） |
| `libimobiledevice-glue-1.3.3/` | https://github.com/libimobiledevice/libimobiledevice-glue | `1.3.3`（2026-10-05） | `ecc0f1ba4fca96f3d7ef060b6c53f2e0bcfe829f` | LGPL（`COPYING`） |
| `libplist-2.8.1/` | https://github.com/libimobiledevice/libplist | `2.8.1`（2026-11-06） | `678b1a34693b86ae1787fa470dcb7203ffd0ef3f` | LGPL / GPL（`COPYING`、`COPYING.LESSER`） |
| `libusbmuxd-2.1.1/` | https://github.com/libimobiledevice/libusbmuxd | `2.1.1`（2025-06-04） | `adf9c22b9010490e4b55eaeb14731991db1c172c` | LGPL（`COPYING`） |
| `usbmuxd-1.1.1/` | https://github.com/libimobiledevice/usbmuxd | `1.1.1`（2020-06-15，官方最新标签） | `79c8b38d1488a6b07e1e68f39d8caec3f1a45622` | GPL-2.0 / GPL-3（`COPYING.GPLv2`、`COPYING.GPLv3`） |
| `libtatsu-1.1.1/` | https://github.com/libimobiledevice/libtatsu | `1.1.1`（2026-11-11） | `726b6fa32fc86d56c9022b260df2de525a444aea` | LGPL（`COPYING`） |

完整 git bundle（可用 `git clone <file>.git-bundle` 恢复整个仓库）：

- `libimobiledevice.git-bundle`
- `libimobiledevice-glue.git-bundle`
- `libplist.git-bundle`
- `libusbmuxd.git-bundle`
- `usbmuxd.git-bundle`
- `libtatsu.git-bundle`

#### OpenWrt 24.10 实际打包版本

OpenWrt 24.10 并不全部使用上述最新标签：`libimobiledevice` 与 `usbmuxd` 是 git 快照，其余偏旧。为方便对照，本仓库额外放入这两个快照的完整源码树：

| 目录 | 对应 OpenWrt 24.10 | 提交 |
| --- | --- | --- |
| `libimobiledevice-openwrt-24.10-9ccc5222/` | `PKG_SOURCE_DATE:=2024-05-20` | `9ccc52222c287b35e41625cc282fb882544676c6` |
| `usbmuxd-openwrt-24.10-360619c5/` | `PKG_SOURCE_DATE:=2023-10-11` | `360619c5f721f93f0b9d8af1a2df0b926fbcf281` |

OpenWrt 24.10 软件源中的已发布标签版本（源码已包含在对应的 git bundle 中，可用 `git checkout <tag>` 取出）：

- libimobiledevice-glue **1.2.0**
- libplist **2.4.0**
- libusbmuxd **2.1.0**
- 当时的 OpenWrt 24.10 包树中**没有** `libtatsu`（它是较新的 `libimobiledevice` 1.4.0 所需的配套库）

Debian 作为参考（不是本快照的主要基准）：trixie 大致为 libimobiledevice 1.3.0+git、glue 1.3.1、libplist 2.6.0、libusbmuxd 2.1.0、usbmuxd 1.1.1、libtatsu 1.0.3；forky/sid 已接近本仓库使用的最新官方标签。

系统级依赖（libusb、OpenSSL 等）请使用 OpenWrt / Debian 软件源，本仓库不打包。

### 4. Leaflet 1.9.4

见 `leaflet-1.9.4/`。上游 https://github.com/Leaflet/Leaflet 标签 `v1.9.4`，BSD 2-Clause。包含官方 release zip 的 `dist/`，以及 jsDelivr CDN 上与当前 Web UI 相同的文件副本。

## 明确未包含 / Not included

- Apple Devices、iTunes、Apple Developer Disk Images 等专有组件
- macOS 专用 pip 依赖 `ioregistry`
- pytest / mkdocs 文档或测试附加依赖

`packages/` 里的 `developer-disk-image` 只是 PyPI 上的小型辅助包，**不含** Apple 的 Developer Disk Image 文件。

## 许可证索引

详见 [LICENSE-NOTICE.md](LICENSE-NOTICE.md)。本仓库自身没有把这些第三方代码重新授权；备份者不是其作者。
