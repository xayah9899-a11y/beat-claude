# Windows 如何在本机使用 Claude Code

[返回首页](../../README.md) · [跨平台入门](native-setup.md) · [浏览器正常但终端连接失败](connection-failed.md)

如果你在 Windows 里用 VS Code、PowerShell 和本地项目，可以直接在这个环境里运行 Claude Code。本文走 Windows 原生路径，无需先装 WSL。已有 WSL 工作流的读者请区分两个终端，Windows 中安装的版本和 Linux 环境里的版本要分别检查。

## 第一步，在 Windows PowerShell 中安装或检查 Claude Code

从开始菜单打开普通权限的 PowerShell。以下命令在 PowerShell 中执行，不要粘贴进 Claude 对话框。

```powershell
winget --version
Get-Command claude -All -ErrorAction SilentlyContinue |
    Select-Object CommandType, Source
```

- 第一条有版本号、第二条没有输出，说明当前窗口有 WinGet，暂时找不到 Claude Code。执行 `winget install Anthropic.ClaudeCode`。
- 已经列出路径，先运行 `claude --version`，能正常显示就无需再装。
- 找不到 `winget`，可以直接选用[官方 Windows 安装说明](https://code.claude.com/docs/en/setup)里的另一种安装方式。

需要运行 Bash 脚本的项目可安装 Git for Windows 以使用 Git Bash。只做下面的 PowerShell 练习，可以先跳过这一步。装好后关掉旧终端，重新打开 PowerShell。

## 第二步，用带空格的路径做一次测试

下面的命令在系统临时目录里创建一个名字带随机后缀的练习文件夹。每次执行都会创建新目录，原有项目不受影响。

```powershell
$lab = Join-Path ([IO.Path]::GetTempPath()) ("Claude Lab " + [guid]::NewGuid().ToString("N"))
New-Item -ItemType Directory -Path $lab | Out-Null
Set-Location -LiteralPath $lab
@("alpha=2", "beta=3", "total=4") | Set-Content -Encoding utf8 -LiteralPath .\sample.txt
Get-Location
Get-Content -LiteralPath .\sample.txt
```

屏幕上应出现新路径和三行数据。以后切换到自己的项目，也可以使用 `Set-Location -LiteralPath "D:\My Projects\shop"`，将引号内的路径换成实际目录。带空格的路径要保留引号。

```powershell
claude --version
claude doctor
claude
```

按提示完成授权，在会话里输入以下任务。

> 读取 sample.txt，把 total 修正为 alpha 与 beta 之和。只修改 total 这一行，不要运行脚本。

确认编辑范围后允许修改。输入 `/exit` 回到 PowerShell，执行下方检查。

```powershell
$lines = Get-Content -LiteralPath .\sample.txt
($lines -join "|") -ceq "alpha=2|beta=3|total=5"
```

结果为 `True`，说明文件中的三行内容符合预期。若为 `False`，运行 `Get-Content .\sample.txt` 看实际内容，再确认你是否接受了编辑请求。

## 第三步，排查 VS Code 终端找不到 claude 命令的问题

如果独立 PowerShell 能用，编辑器内却提示找不到命令，先保存工作，完全退出并重新打开编辑器。接着在两个窗口分别执行下面三行。

```powershell
Get-Location
Get-Command claude -All | Select-Object CommandType, Source
claude --version
```

**路径不同**时，先确认编辑器终端选的是 PowerShell，工作目录也正确。**程序来源不同**时，检查旧安装和 PATH 的顺序，结合 `claude doctor` 的结果再决定保留哪一份。不要直接删除陌生目录，也不要把含 Windows 用户名的完整路径公开贴到群里。

如果你使用 WinGet 安装，后续可用 `winget upgrade Anthropic.ClaudeCode` 更新。遇到版本号正常、请求却超时的情况，转到[连接排查](connection-failed.md)，重复安装通常无助于定位网络问题。

## 已安装 beat claude 的读者

如果启用了「受控启动」，勾选「同时保护 Claude Code」，点「只用 Claude Code」并等待检查通过，然后自己回到 PowerShell 运行 `claude`。Windows 版 beat claude 需要管理员权限，激活会停用 Claude Cowork 后台服务。请先读[权限说明](../faq.md#permissions)，无需因此让练习终端也以管理员身份运行。

---

[免费领取 beat claude 卡密](../../README.md#free) · [网络环境自查清单](network-checklist.md)
