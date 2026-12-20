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

1. `README.md` 末尾追加了「备份说明」一节（原内容未改动）；
2. 新增本文件 `BACKUP_NOTICE.md`；
3. 新增 `ORIGINAL_SHA256SUMS.txt`；
4. 新增 `ORIGINAL_ARCHIVE/` 目录，内含原始源码归档及其 SHA256 校验文件。

## 校验方法

```bash
# 1. 校验原始源码归档
cd ORIGINAL_ARCHIVE
sha256sum -c SHA256SUMS.txt

# 2. 校验原始文件（README.md 因追加备份说明会显示 FAILED，其原始 SHA256 见上）
sha256sum -c ORIGINAL_SHA256SUMS.txt
```

## English Notice

This repository is an unofficial, unmodified backup archive of **FLYX 3.12.1** by **kure29** (https://github.com/kure29/flyx), whose original repository has been deleted. All original files are preserved byte-for-byte, except for a backup notice appended to the end of `README.md` and the additional backup metadata files listed above. The original open-source licenses (`LICENSE`, `LICENSE-APACHE`, `NOTICE`) remain in effect. Original source archive SHA256: `ee68ee419fb1fc67c664162c2af2889ce0fd4a0c65e2e1592b41586ca557a23b`.
