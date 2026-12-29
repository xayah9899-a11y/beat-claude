# 为什么浏览器正常，Claude Code 却连接失败？

[返回首页](../../README.md) · [Windows 安装排查](windows.md) · [可复制的自查清单](network-checklist.md)

浏览器能打开 Claude 网页，只说明这个浏览器能访问那个页面。终端可能继承了旧的代理设置，登录授权可能没回到终端，模型请求也可能需要访问另一个服务地址。先记下失败发生在哪一步，再做对应检查。

## 1. Claude Code 打不开、登录失败，还是发消息没反应？

在出现问题的终端中运行，每行单独执行。

```text
claude --version
claude doctor
claude auth status --text
```

- **连版本号都没有**。如果提示找不到命令，先检查安装和 PATH。Windows 用 `Get-Command claude -All`，macOS 用 `type -a claude`。这时还没有发出模型请求。
- **能启动，登录未完成**。如果你用个人 Claude 账号直接登录，运行 `claude auth login`，在浏览器完成授权，再回到原来的终端查一次状态。使用组织网关或云服务商时，按组织提供的认证流程检查。
- **登录正常，发送消息才失败**。新建一个不含项目文件的空目录，在里面运行 `claude`，发送「只回复 OK，不读取文件，不运行命令」。这会产生一次实际请求，可能计入用量。若能返回，回到原项目，确认失败的是模型请求、项目工具还是某个外部服务。

登录状态输出可能含邮箱和组织信息，只需自己核对。命令用途见[官方 CLI 参考](https://code.claude.com/docs/en/cli-reference)。

<a id="proxy"></a>

## 2. Claude Code 代理设置怎么查？比较编辑器和独立终端

一个常见场景是刚打开的 PowerShell 能用，早上就启动的编辑器却一直超时。分别在两个窗口检查变量名，**不要打印整份环境变量或代理地址**。

**Windows PowerShell**

```powershell
Get-ChildItem Env: |
    Where-Object { $_.Name -in @('HTTP_PROXY','HTTPS_PROXY','NO_PROXY','ANTHROPIC_BASE_URL','NODE_EXTRA_CA_CERTS') } |
    Select-Object -ExpandProperty Name
```

**macOS 终端**

```bash
env | cut -d= -f1 | grep -Ei '^(https?_proxy|no_proxy|anthropic_base_url|node_extra_ca_certs)$'
```

没有输出只说明当前进程里没找到这些变量。浏览器仍可能使用系统代理、自动配置或扩展。若两个窗口列出的名称不同，先保存工作，完全退出并重新打开编辑器，再做一次相同的请求。名称一样时，仍需在本机核对值是否一致。

Claude Code 支持 HTTP 和 HTTPS 代理，`NO_PROXY` 会影响哪些目标直连。命令行不直接支持 SOCKS 代理。公司网络有统一配置时，请管理员核对代理和证书，避免自行覆盖组织设置。[官方网络配置说明](https://code.claude.com/docs/en/network-config)

<a id="errors"></a>

## 3. Claude Code 报错排查｜DNS、连接超时、TLS、401、403 和 429

- **`ENOTFOUND` 或域名解析失败**。先看报错里是哪一个主机名。使用官方直连服务时，Windows 可运行 `Resolve-DnsName api.anthropic.com`，macOS 可运行 `nslookup api.anthropic.com`。如果报错指向组织网关，请让管理员核对实际目标。能解析只说明查到了地址。
- **`ETIMEDOUT` 或连接超时**。查看[服务状态页](https://status.claude.com/)中对应时段的记录。若使用直连，在 Windows 上可用 `Test-NetConnection api.anthropic.com -Port 443` 检查 TCP 连通性。它不验证登录、证书或模型权限，也无法模拟经代理转发的请求。
- **证书或 TLS 错误**。先核对系统日期和时间，再向网络管理员确认是否需要组织的受信任证书。保留证书验证，不要在网上随意下载根证书。
- **`401`、`403` 或 `429`**。先看错误来自官方服务、组织网关还是代理。分别核对登录状态、访问权限或用量限制。若响应明确给出重试时间，等到该时间再试。单个状态码不足以判断账号是否被停用。

## 4. Claude Code 突然退出，是封号了吗？

窗口消失本身无法说明账号状态。若看到官方停用通知，请查看[Claude 账号申诉流程](../faq.md#appeal)。若没有明确通知，先确认程序在本机发生了什么。

启用了 beat claude 时，打开「Claude 运行保护」里的「拦截记录」，按时间查有没有对应的关闭动作。若没有，保留终端中第一条错误，再按[官方排障文档](https://code.claude.com/docs/en/troubleshooting)继续排查。

例如，浏览器能用、独立终端能用、编辑器重启后恢复，可以记录为「故障只在原编辑器进程复现，重启后恢复」。没有进一步证据时，不要把原因写成账号异常或出口 IP 变化。

---

[免费领取 beat claude 卡密](../../README.md#free) · [复制群内求助模板](network-checklist.md)
