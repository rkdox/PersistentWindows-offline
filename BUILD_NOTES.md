# PersistentWindows 离线加固版源码说明

本源码包基于官方 `kangyu-california/PersistentWindows` `master` 分支修改，默认禁用在线版本检查与后台自动下载升级包行为，保留原有全部核心窗口记忆与还原功能。

## 修改清单

1. `Ninjacrab.PersistentWindows.Solution/SystrayShell/Program.cs`
   - 默认值从 `bool check_upgrade = true;` 改为 `bool check_upgrade = false;`（保持 `bool auto_upgrade = false;`）。
   - 新增 CLI 参数 `-check_upgrade=1`，如需手动开启更新检查仍可显式传入。
2. `Ninjacrab.PersistentWindows.Solution/SystrayShell/SystrayForm.cs`
   - 默认值从 `private bool upgradeNoticeOn = true;` 改为 `private bool upgradeNoticeOn = false;`。
   - 初始化改为 `upgradeNoticeOn = enable_upgrade_notice && !File.Exists(Program.DisableUpgradeNotice);`，确保未显式开启时绝不触发后台 `WebClient` 请求。
   - 修复首次创建禁用标记文件时 `File.Create(...)` 未立即释放句柄的小问题（补加 `.Dispose()`）。
3. `Ninjacrab.PersistentWindows.Solution/auto_start_pw_aux.ps1`
   - 默认计划任务启动参数从 `$arguments = "-splash=0"` 改为 `$arguments = "-splash=0 -check_upgrade=0"`。
4. `.github/workflows/build-windows.yml`
   - 新增 GitHub Actions Windows 云编译工作流（`windows-latest` + `nuget restore` + `msbuild Release`），自动打包 zip 并生成 `SHA256SUMS.txt`。

## 编译方法

### 方式一：GitHub Actions 云编译（推荐，无需本地装 VS）
1. 在 GitHub 创建一个私有或公开仓库，将本压缩包解压后的全部文件（含 `.github/workflows/build-windows.yml`）推送到 `main` 或 `master` 分支。
2. 进入仓库 **Actions** 页面，等待 `Build PersistentWindows (Offline Hardened)` 运行完成（也可手动点击 **Run workflow**）。
3. 在构建详情页 **Artifacts** 下载 `PersistentWindows-offline-patched`（内含编译好的 `PersistentWindows-offline-patched.zip` 与 `SHA256SUMS.txt`）。

### 方式二：Windows 本地 Visual Studio / MSBuild 编译
确保已安装 **.NET Framework 4.5 Targeting Pack** 与 **NuGet CLI**（或直接用 Visual Studio 2022 打开 `.sln`）：

```powershell
nuget restore Ninjacrab.PersistentWindows.Solution\Ninjacrab.PersistentWindows.Solution.sln
msbuild Ninjacrab.PersistentWindows.Solution\Ninjacrab.PersistentWindows.Solution.sln /p:Configuration=Release /p:Platform="Any CPU" /t:Rebuild
```

编译产物位于 `Ninjacrab.PersistentWindows.Solution\SystrayShell\bin\Release\`。
