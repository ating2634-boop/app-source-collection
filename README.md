# 应用源码合集归档（私有）

本仓库用于保存从网盘下载的两份归档文件。体积较大的 `合集.zip` 已切成小于 2 GiB 的分卷，和 `yuankong.7z` 一起放在 Release 附件中，不进入 Git 历史。

仓库为 **私有**。归档内可能含有配置文件（例如 `.env`）以及其他敏感路径，请勿公开，也不要把解压后的内容推到公开仓库。

## 文件

| 文件 | 大小（字节） | 说明 |
| --- | ---: | --- |
| `合集.zip` | 19,547,987,711 | 主归档。Release 中以 10 个分卷提供 |
| `yuankong.7z` | 1,151,572,011 | 第二份归档，未切分 |

GitHub Release 附件名不支持中文，因此分卷在 Release 里的文件名是 `heji.zip.part00` … `heji.zip.part09`（内容与本地 `合集.zip.partNN` 完全相同）。合并后请存为 `合集.zip`。

分卷大小：

| 分卷（Release 文件名） | 大小（字节） |
| --- | ---: |
| `heji.zip.part00` … `heji.zip.part08` | 各 1,992,294,400 |
| `heji.zip.part09` | 1,617,338,111 |
| 10 个分卷合计 | 19,547,987,711（与原文件一致） |

完整校验和见 [SHA256SUMS](./SHA256SUMS)。

- `合集.zip` SHA256：`02a51ce5d4e9a6183c5abbd495ac898e0d265b21d412153b36808ee14f37401f`
- `yuankong.7z` SHA256：`06b17f2334f9a3d119bddcaad1f0a5b203beecafcc3a98eb201adb07dab9ab29`

## `合集.zip` 内容概要（未解压，仅列出目录）

完整文件列表见 [heji-zip-listing.txt](./heji-zip-listing.txt)。

- 条目：145,545（文件 121,112，目录 24,433）
- 压缩后合计（中央目录）：19,499,267,035 字节
- 未压缩合计：30,607,113,176 字节（约 28.51 GiB）
- 顶层只有一个目录：`合集/`

`合集/` 下的二级目录（按未压缩大小）：

| 二级目录 | 文件数 | 未压缩大小 |
| --- | ---: | ---: |
| `合集旧` | 11,443 | 22,449,093,342 |
| `41364` | 28,446 | 3,550,222,008 |
| `iOS-Source-Full` | 4,734 | 1,381,937,745 |
| `青鸟IPA源码_含包和构建器_20261029` | 19,917 | 1,154,696,529 |
| `财神源码` | 34,935 | 1,119,299,755 |
| `ios 完整源码` | 5 | 613,876,638 |
| `肯德基二开13-18` | 10,601 | 281,153,005 |
| `41370` | 430 | 54,459,530 |
| `__MACOSX` | 10,601 | 2,374,624 |

未压缩体积主要来自目录里的嵌套压缩包（`.zip` / `.gz` / `.tgz` / `.7z` / `.rar` 等），以及源码、图片和二进制文件。

## `yuankong.7z` 内容

当前环境没有已安装的 7z 列表工具，**未列出包内文件**（按要求未新装软件，也未解压）。

## 合并与校验

先从本仓库对应 Release 下载全部 `heji.zip.part*` 和 `yuankong.7z`，与 `SHA256SUMS` 放在同一目录。

### macOS / Linux

```bash
# 可选：先校验分卷
sha256sum -c SHA256SUMS --ignore-missing

cat heji.zip.part* > 合集.zip
# 等价于按序号显式拼接：
# cat heji.zip.part00 heji.zip.part01 heji.zip.part02 heji.zip.part03 heji.zip.part04 \
#     heji.zip.part05 heji.zip.part06 heji.zip.part07 heji.zip.part08 heji.zip.part09 > 合集.zip

sha256sum 合集.zip
# 应为 02a51ce5d4e9a6183c5abbd495ac898e0d265b21d412153b36808ee14f37401f

sha256sum yuankong.7z
# 应为 06b17f2334f9a3d119bddcaad1f0a5b203beecafcc3a98eb201adb07dab9ab29
```

macOS 若没有 `sha256sum`，可用：

```bash
shasum -a 256 合集.zip yuankong.7z
```

### Windows（命令提示符）

```bat
copy /b heji.zip.part00+heji.zip.part01+heji.zip.part02+heji.zip.part03+heji.zip.part04+heji.zip.part05+heji.zip.part06+heji.zip.part07+heji.zip.part08+heji.zip.part09 合集.zip

certutil -hashfile 合集.zip SHA256
certutil -hashfile yuankong.7z SHA256
```

## 附件位置

二进制文件在 Release 标签 `v1` 中，不在 Git 仓库文件树里。
