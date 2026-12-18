# ntfile

`nt` 客户端发布产物仓库：提供各平台安装包的下载入口、版本索引与完整性校验信息。

> 本仓库只保存文本索引，不存放二进制安装包。安装包本体通过 [GitHub Releases](https://github.com/xiezilong/ntfile/releases) 附件分发。

## 下载最新版

前往 [最新版本页面](https://github.com/xiezilong/ntfile/releases/latest) 下载对应平台安装包。

当前最新版的精确文件名与校验值以 [`release/manifest.json`](release/manifest.json) 的 `releases[0]` 为准。也可以使用不带版本号的 latest 直链（将 `<文件名>` 替换为索引中的实际文件名）：

```
https://github.com/xiezilong/ntfile/releases/latest/download/<文件名>
```

历史版本（归档、回滚、复现问题）使用固定版本链接：

```
https://github.com/xiezilong/ntfile/releases/download/v<版本号>/<文件名>
```

## 目录说明

| 路径 | 说明 |
|---|---|
| `release/manifest.json` | 机器可读索引：当前可下载版本及已下架版本历史 |
| `release/SHA256SUMS` | 当前可下载附件的 SHA256 校验值，可用 `sha256sum -c` 校验 |
| `release/README.md` | 发布索引与下载规则说明 |

## 校验安装包

下载安装包后，可在仓库根目录执行：

```bash
sha256sum -c release/SHA256SUMS
```

Windows PowerShell 等价写法：

```powershell
Get-FileHash -Algorithm SHA256 <安装包路径>
```

将输出与 `release/manifest.json` 中对应条目的 `sha256` 比对即可。

## 版本号规则

客户端安装包使用四段版本号 `MAJOR.MINOR.PATCH.BUILD`：

- `MAJOR`：不兼容变更（协议/数据不兼容、需重新登录、交互范式重做）
- `MINOR`：新增功能模块
- `PATCH`：缺陷修复、界面、文案、性能与构建配置调整
- `BUILD`：全局递增构建号，每次对外发布递增，不随前三段重置

安装包命名格式：`nt-<四段版本号>-<YYYYMMDD>-<平台>-setup.exe`，Release tag 为 `v<四段版本号>`。

## 版本保留

GitHub 上默认保留最近 8 个 Release；更早的版本会连同 tag 一起下架，并在 `release/manifest.json` 的 `history` 中保留版本号与 SHA256 记录。

## 说明

- Release 附件中的 `Source code (zip/tar.gz)` 由 GitHub 自动生成，仅是本仓库文本索引的归档，不包含客户端源码。
- 本仓库内容由发布流程自动更新，请勿手动修改索引文件。
