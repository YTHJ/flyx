# FLYX 3.12.1 原版源码备份说明

本仓库是对已删除开源项目 **FLYX**（`https://github.com/kure29/flyx`）3.12.1 版本源码的非官方原样备份存档。

## 原项目信息

| 项目 | 内容 |
| --- | --- |
| 原项目名称 | FLYX |
| 原作者 | kure29（https://github.com/kure29） |
| 原项目地址 | https://github.com/kure29/flyx （原仓库已删除） |
| 原项目许可证 | GPLv3 / Apache 2.0（详见原仓库内的 `LICENSE`、`LICENSE-APACHE`、`NOTICE`，均原样保留） |
| 备份版本 | 3.12.1 |
| 备份日期 | 2026-12-20 |
| 备份性质 | 非官方、非营利的开源源码存档，与原作者无关 |

> 原项目 `NOTICE` 中列明的上游项目与版权归属（FLVX、flux-panel、DB-IP、Twemoji 等）均随原文件完整保留，未做任何改动。

## 原文件与 SHA256

- 官方源码归档：`ORIGINAL_ARCHIVE/flyx-3.12.1-source.tar.gz`
- 源码归档 SHA256：`ee68ee419fb1fc67c664162c2af2889ce0fd4a0c65e2e1592b41586ca557a23b`
- 全部原文件逐文件 SHA256 清单：`ORIGINAL_SHA256SUMS.txt`（共 1546 个原始文件）
- `ORIGINAL_SHA256SUMS.txt` 自身的 SHA256：`a2e064b30611dbbd9316cfeb006b1606bd35d7dded99eef68fffb68da4ba2008`
- 原 `README.md` 的 SHA256：`3aedc1e966747496022711a58c9da7567280fc47060fee2b5e36316b2ebc8beb`
- 原始符号链接：`skills/flvx-api -> flyx-api`（已保留）

## 改动说明

除以下内容外，原项目所有文件均逐字节保持原样：

1. 删除原 `README.md` 中的「## ⭐ 支持项目（USDT）」整节（含 @AEFSX 致谢及 BNB / TRC20 / Polygon 打赏地址，系备份方移除，不属于原项目功能与代码）；
2. 在 `README.md` 末尾追加了「备份说明」一节；
3. 新增本文件 `BACKUP_NOTICE.md`；
4. 新增 `ORIGINAL_SHA256SUMS.txt`；
5. 新增 `ORIGINAL_ARCHIVE/` 目录，内含原始源码归档及其 SHA256 校验文件。

## 新增的 GitHub Releases 与 Packages

除仓库文件外，备份方还按原项目发布流程补充了以下内容：

### Releases（标签 `3.12.1`）

- `install.sh`、`panel_install.sh`：节点 / 面板安装脚本（仅 `REPO` 指向 `YTHJ/flyx`，并固定版本 `3.12.1`）；
- `docker-compose-v4.yml`、`docker-compose-v6.yml`：Compose 配置（镜像指向 `ghcr.io/ythj/...:3.12.1`）；
- `gost-amd64`、`gost-arm64` 及 `.sha256` 校验文件：原版 gost 二进制；
- `flyx-3.12.1-source.tar.gz`：原始源码归档副本。

### Packages（GHCR，原版镜像，多架构 linux/amd64 + linux/arm64）

镜像内容（镜像 ID / 层摘要）与原版完全一致，仅命名空间由 `kure29` 改为 `ythj`：

- `ghcr.io/ythj/flyx-panel-backend:3.12.1`（及 `:latest`）
- `ghcr.io/ythj/flyx-panel-frontend:3.12.1`（及 `:latest`）
- `ghcr.io/ythj/flyx-agent:3.12.1`（及 `:latest`）
- 兼容别名：`ghcr.io/ythj/flux-panel-backend`、`ghcr.io/ythj/vite-frontend`、`ghcr.io/ythj/flux-agent`（`3.12.1` 及 `:latest`）

## 校验方法

```bash
# 1. 校验原始源码归档
cd ORIGINAL_ARCHIVE
sha256sum -c SHA256SUMS.txt

# 2. 校验原始文件（README.md 因追加备份说明会显示 FAILED，其原始 SHA256 见上）
sha256sum -c ORIGINAL_SHA256SUMS.txt
```

## English Notice

This repository is an unofficial, unmodified backup archive of **FLYX 3.12.1** by **kure29** (https://github.com/kure29/flyx), whose original repository has been deleted. All original files are preserved byte-for-byte, except for the removal of the "支持项目（USDT）" donation section from `README.md`, a backup notice appended to the end of `README.md`, and the additional backup metadata files listed above. The original open-source licenses (`LICENSE`, `LICENSE-APACHE`, `NOTICE`) remain in effect. Original source archive SHA256: `ee68ee419fb1fc67c664162c2af2889ce0fd4a0c65e2e1592b41586ca557a23b`.
