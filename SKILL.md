---
description: 在 Windows 10/11 上把 Microsoft Edge（任意渠道、任意数量）替换为 ungoogled-chromium，迁移书签与历史并自动设为默认浏览器。
---

# purify-edge

在 **Windows 10 或 Windows 11** 上，把本机**所有** Microsoft Edge（Stable、Beta、Dev、Canary，不论是否系统预装）归并替换为 [ungoogled-chromium](https://github.com/ungoogled-software/ungoogled-chromium-windows)，迁移书签和历史，并把 ungoogled-chromium 自动设为默认浏览器。

不处理 Chrome、Firefox、国产浏览器。

## 适用条件

`[int](Get-CimInstance Win32_OperatingSystem).BuildNumber` 必须 ≥10240。Windows Server 也接受，但要在汇报中注明「服务器版本，功能未验证」。低于 10240 直接拒绝。

Edge 只要存在**任一迹象**即视为需要处理：任一渠道的可执行文件、用户数据目录、注册表卸载键、`winget list` 条目。**不要求系统预装**，多个渠道共存时全部归并。

## 开始前必须告诉用户的三件事

1. **密码迁不了。** Edge 用 v20（App-Bound）加密，密钥绑定 Edge 自身，任何工具都解不开。迁移后需用户自行在原浏览器「设置 → 密码管理器 → 导出 CSV」再导入。不要承诺"一键迁移密码"。
2. **WebView2 不能删。** 它在 `C:\Program Files (x86)\Microsoft\EdgeWebView`，与 Edge 本体是两套独立的组件。删了会使小组件、系统搜索等界面空白。**任何情况下都不允许操作这个路径。**
3. **Windows Update 可能重新安装 Edge。** 清理不是永久的，大版本更新后要复查。

## 流程

### 第 1 步：枚举所有 Edge 渠道

逐个渠道检查，不要只查 Stable：

```powershell
$ErrorActionPreference = 'SilentlyContinue'
$channels = [ordered]@{
  Stable  = @{ Exe="$env:ProgramFiles (x86)\Microsoft\Edge\Application\msedge.exe"; Data="$env:LOCALAPPDATA\Microsoft\Edge\User Data"; Key='HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Microsoft Edge' }
  Beta    = @{ Exe="$env:ProgramFiles (x86)\Microsoft\Edge Beta\Application\msedge.exe"; Data="$env:LOCALAPPDATA\Microsoft\Edge Beta\User Data"; Key='HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Microsoft Edge Beta' }
  Dev     = @{ Exe="$env:ProgramFiles (x86)\Microsoft\Edge Dev\Application\msedge.exe"; Data="$env:LOCALAPPDATA\Microsoft\Edge Dev\User Data"; Key='HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Microsoft Edge Dev' }
  Canary  = @{ Exe="$env:LOCALAPPDATA\Microsoft\Edge SxS\Application\msedge.exe"; Data="$env:LOCALAPPDATA\Microsoft\Edge SxS\User Data"; Key='HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\Microsoft Edge SxS' }
}
$rows = foreach ($name in $channels.Keys) {
  $c = $channels[$name]
  $exe = Test-Path $c.Exe
  $data = Test-Path $c.Data
  $reg = Test-Path $c.Key
  if (-not ($exe -or $data -or $reg)) { continue }
  $profile = Join-Path $c.Data 'Default'
  $bookmarks = Join-Path $profile 'Bookmarks'
  $bm = if (Test-Path $bookmarks) { '{0:N0} KB' -f ((Get-Item $bookmarks).Length / 1KB) } else { '无' }
  $ver = if ($exe) { (Get-Item $c.Exe).VersionInfo.ProductVersion } else { '' }
  [pscustomobject]@{
    渠道=$name
    本体=$(if($exe){'有'}else{'无'})
    数据=$(if($data){'有'}else{'无'})
    注册表=$(if($reg){'有'}else{'无'})
    版本=$ver
    书签=$bm
  }
}
$rows | Format-Table -AutoSize
```

同时查默认浏览器：

```powershell
(Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\Shell\Associations\UrlAssociations\https\UserChoice').ProgId
```

若所有渠道都不存在，拒绝并终止。若只有数据或注册表残留、本体已卸载，进入「残留清理」路径。

### 第 2 步：用户确认

告知：操作不可逆；WebView2 不受影响；书签和历史先备份；密码无法迁移，需自行导出 CSV；**会修改系统默认浏览器**。

### 第 3 步：备份

对每个存在的渠道分别备份：

```powershell
$backupRoot = "$env:USERPROFILE\Documents\purify-edge-backups\$(Get-Date -Format yyyyMMdd-HHmmss)"
foreach ($c in $channels.Values) {
  $profile = Join-Path $c.Data 'Default'
  if (-not (Test-Path $profile)) { continue }
  $dst = Join-Path $backupRoot (Split-Path $c.Data -Leaf)
  New-Item -ItemType Directory -Path $dst -Force
  foreach ($f in @('Bookmarks','History','Login Data')) {
    $src = Join-Path $profile $f
    if (Test-Path $src) { Copy-Item $src (Join-Path $dst $f) -Force }
  }
}
```

先结束 Edge 进程（`msedge`、`msedgewebview2` 除外），提醒用户会关闭其所有 Edge 窗口。**不要结束 `msedgewebview2`**，那是其他应用的 WebView 宿主。

### 第 4 步：安装 ungoogled-chromium

架构：`PROCESSOR_ARCHITEW6432` / `PROCESSOR_ARCHITECTURE`（`AMD64`→x64，`ARM64`→arm64，`x86`→x86）。

取最新正式版：

```powershell
$rel = Invoke-RestMethod 'https://api.github.com/repos/ungoogled-software/ungoogled-chromium-windows/releases?per_page=10' -Headers @{ 'User-Agent'='purify-edge' }
$latest = $rel | Where-Object { -not $_.prerelease } | Sort-Object { [datetime]$_.published_at } -Descending | Select-Object -First 1
$asset = $latest.assets | Where-Object { $_.name -match "_installer_$arch\.exe$" } | Select-Object -First 1
```

下载必须走镜像，直连实测 0 KB/s：

```powershell
$orig = $asset.browser_download_url
$dest = "$env:TEMP\$($asset.name)"
foreach ($mir in @("https://gh-proxy.com/$orig", "https://ghfast.top/$orig")) {
  curl.exe -L --progress-bar -o "$dest" "$mir"
  if ($LASTEXITCODE -eq 0) { break }
}
```

静默安装到用户目录：

```powershell
Start-Process $dest -ArgumentList '/S','/silent','/install',"/dir=`"$env:LOCALAPPDATA\purify-edge\ungoogled-chromium`"" -Wait
```

### 第 5 步：迁移书签和历史

目标目录：`$env:LOCALAPPDATA\purify-edge\ungoogled-chromium\User Data\Default`。多个 Edge 渠道依次合并进同一个目标。

**书签**：
- 用 `ConvertFrom-Json -AsHashtable` 读取（UTF-8 无 BOM）。
- 合并 `bookmark_bar` / `other` / `synced` 三个 root 的 `children`。
- 按 URL 用 `[StringComparer]::OrdinalIgnoreCase` 去重。
- 根节点名不进入路径，否则出现"书签栏/书签栏"嵌套。
- 合并后重编号所有 `id`，重复 id 会让浏览器重置书签栏。
- 写回前备份目标文件。

**历史**：
- 先关 Edge，否则文件锁定。
- 只用 `urls` 表实际存在的列——现代 Chromium **没有** `visit_time` 列。
- `SELECT url, title, last_visit_time, visit_count, typed_count FROM urls WHERE hidden=0`。
- 按 URL 去重后插入；目标库先复制到临时文件操作再回写。
- 没有 `sqlite3.exe` 就如实告知用户历史无法迁移。

**密码**：检查 `password_value` 前 3 字节。`v20` → 明确告知无法迁移，引导导出 CSV；只有 `v10` 且无 `v20` 时才尝试复制。**验证解密成功之前不得声称密码已迁移。**

### 第 6 步：自动设为默认浏览器

这一步分两段，**必须先检查后执行**，因为 Windows 10/11 的 `UserChoice` 带哈希保护：

1. **确认目标 ProgId。** 安装后读取 `HKCU:\Software\Classes` 中匹配 `ChromiumHTM*` 的 ProgId（实际名字带随机后缀，例如 `ChromiumHTM.PRH6LDY4L3ZKFUE7OT6CSZIGNU`）。不要硬编码。

2. **优先使用系统自带的关联设置。** 注册表里的 `Hash` 值由系统写入，直接改 `ProgId` 会被立即重置。能自动完成的路径只有一种：

   ```powershell
   # 打开系统默认应用设置页，让用户在界面上确认（这是 Windows 10/11 唯一被支持的更改方式）
   Start-Process 'ms-settings:defaultapps'
   ```

   如果目标机器上存在 `SetUserFTA.exe`（`Get-Command SetUserFTA` 能找到），可用它批量设置：

   ```powershell
   SetUserFTA.exe http $progId
   SetUserFTA.exe https $progId
   ```

   该工具不随系统附带，也不在 winget 源中，**没有就如实说明"需要用户手动在设置页确认"**，不要尝试直接写带 Hash 的注册表项。

3. **验证结果**：重新读取 `UserChoice` 的 `ProgId`，与目标比对，把实际结果报告给用户（成功/失败，以及失败时打开了设置页）。

### 第 7 步：移除 Edge

仅在安装与迁移都成功后执行。

```powershell
winget uninstall --id Microsoft.Edge --silent --accept-source-agreements
```

对每个存在的渠道分别处理，并删除对应数据目录。删除前必须校验路径：

- 只允许 `$env:LOCALAPPDATA`、`$env:APPDATA`、`Program Files` 之下的路径。
- 路径包含 `EdgeWebView` 或 `EdgeUpdate` 时**拒绝执行**。

注册表只删探测到的具体键，不做 `Microsoft\Edge*` 通配。

安装目录在 `Program Files` 下需要管理员权限，用 `icacls` 授权后删除，或提示用户以管理员身份重开终端。

最后复查默认浏览器，若仍是 `MSEdgeHTM`，告知用户 Edge 已移除但系统关联未更新，需在设置页确认一次。

## 「残留清理」路径

Edge 本体已卸载、只剩数据和注册表时：备份 → 删除数据目录 → 清理注册表 → 按需安装 ungoogled-chromium → 设默认浏览器。不要重复卸载不存在的本体。

## 禁止事项

- 不删除、不修改 `Microsoft\EdgeWebView`、`Microsoft\EdgeUpdate` 的任何内容。
- 不结束 `msedgewebview2` 进程。
- 不在未备份的情况下删除用户数据。
- 不声称密码可以迁移。
- 不做路径通配删除。
- 不直接写带 Hash 的 `UserChoice` 注册表项。
- 用户未确认前不移除任何数据。