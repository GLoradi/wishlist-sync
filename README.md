<div align="center">

# wishlist-sync

**社区愿望单与关注列表本地同步插件**

单一功能扩展：将社区账号的关注列表与愿望单同步至本地，配合主程序与 Steam 库及愿望单做差集对比。

[![Version](https://img.shields.io/badge/version-0.1.0--beta.1-10b981?style=flat-square)](./CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0ea5e9?style=flat-square)](../../releases)
[![Topic](https://img.shields.io/badge/topic-holdexar--plugin-6366f1?style=flat-square)](https://github.com/topics/holdexar-plugin)

[功能说明](#功能说明) · [快速安装](#快速安装) · [更新日志](./CHANGELOG.md) · [手动安装与校验](./install.md)

</div>

---

## 功能说明

- **关注与愿望单同步（`wishlist`）**：支持按账号 ID 或扫码登录拉取关注列表与愿望单，自动提取对应的 Steam AppID。
- **昵称检索与身份解析**：支持按昵称搜索账号并解析头像与公开资料。
- **纯本地按需执行**：独立单文件可执行程序，按用户操作触发，不常驻后台、不经云端中转。

## 快速安装

在支持 `holdexar-plugin` 话题发现的客户端插件页搜索本仓库名称并点击安装（自动拉取最新 Release 并校验 `SHA256SUMS`）。

如需手动下载解压或核对摘要，请见 **[install.md](./install.md)**。

## 说明

- 当前通过 Releases 分发预编译 Windows x64 压缩包与 `SHA256SUMS` 校验文件。
- 预发布测试版本采用 SemVer 后缀标注（如 `0.1.0-beta.1`）。
- 仅建议用于个人自用与低频查询。
