# release/ —— 安装包发布索引

本目录**只放文本索引**，不放二进制。安装包本体通过 **GitHub Releases 附件**分发，
这里的三个文件负责回答“有哪些版本、在哪下载、哈希是多少”。

## 文件

| 文件 | 内容 |
|---|---|
| `manifest.json` | 机器可读索引：当前可下载的版本列表 + 已下架版本的历史记录 |
| `SHA256SUMS` | 所有**当前可下载**附件的 SHA256（`<hash>  <文件名>`，`sha256sum -c` 可直接校验） |
| `README.md` | 本说明 |

## 下载地址

两种写法，**日常用 latest 别名**（链接里不含版本号段）：

```
# 最新版：永远指向最近一次稳定发布
https://github.com/xiezilong/ntfile/releases/latest/download/<文件名>

# 指定版本：归档、回滚、复现问题时用
https://github.com/xiezilong/ntfile/releases/download/v<四段版本号>/<文件名>
```

例：`https://github.com/xiezilong/ntfile/releases/latest/download/nt-0.1.0.1-20261215-win-x64-setup.exe`

两点说明：

- latest 别名里的 `<文件名>` 本身带版本与日期，**每次发版会变**；当前的确切文件名以
  `manifest.json` 的 `releases[0].assets` 为准。
- 指定版本那条路径里的 `v<四段版本号>` 是 GitHub Releases 的固定路由，无法省略；
  想要“路径里没有版本”只能用 latest 别名。
- Assets 里自动出现的 `Source code (zip/tar.gz)` 是 GitHub 对 tag 打的**本仓库**归档，
  不是客户端源码，且无法删除或隐藏，忽略即可。

## 版本号

格式 `MAJOR.MINOR.PATCH.BUILD`（PC / 桌面端）：

- `MAJOR`：破坏性变更（协议或数据不兼容、需重新登录、交互范式重做）
- `MINOR`：新增功能模块
- `PATCH`：缺陷修复、UI、文案、性能、构建配置
- `BUILD`：**全局自增构建号**，每次对外发布构建 +1，不随前三位升降而重置；
  仅升 `MAJOR` 或显式重置时归 1。beta 等预发布版本同样占号

多位同时变化时取最高位、其余清零，且只 +1 一次。
每段上限 65535，超过 65000 需提前规划；到顶则升 `MAJOR` 并把 `BUILD` 归 1。

文件名 `nt-<四段版本号>-<构建日期 YYYYMMDD>-<平台>-setup.exe`，Release tag 为 `v<四段版本号>`。

## 保留策略

默认在 GitHub 上保留最近 **8 个** Release，更早的连同 tag 一起删除，
对应条目从 `manifest.json` 的 `releases` 移入 `history`（只保留 tag、version、sha256、removed_at），
避免索引里出现死链。

## 维护方式

本目录文件由发布流程自动生成并提交，**请勿手动修改**。发布流程会完成以下工作：

1. 计算安装包 SHA256 并上传为 GitHub Release 附件；
2. 更新 `manifest.json` 与 `SHA256SUMS`；
3. 按保留策略清理超出数量上限的历史版本。
