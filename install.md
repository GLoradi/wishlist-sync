# 手动安装与校验

## 1. 下载与校验

前往 Releases 下载 `wishlist-sync-win64-v0.1.0-beta.1.zip` 与同版本的 `SHA256SUMS`。

在 PowerShell 中核对摘要：

```powershell
Get-FileHash -Algorithm SHA256 .\wishlist-sync-win64-v0.1.0-beta.1.zip
Get-Content .\SHA256SUMS
```

确认 SHA-256 一致后再解压。

## 2. 解压到插件目录

解压到客户端数据目录下的 `plugins/wishlist-sync/`：

```text
<dataDir>/plugins/wishlist-sync/
├─ plugin.json
└─ wishlist-sync.exe
```

确保 `plugin.json` 与 `wishlist-sync.exe` 直接位于该子目录根层级，不要多套一层文件夹。

## 3. 重新扫描

在客户端本地插件页点击重新扫描，识别后按需启用或停用即可。
