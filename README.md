![beat claude 宣传封面：在 Windows 和 macOS 上原生使用 Claude Desktop 和 Claude Code](assets/social-preview.png)

# beat claude（打败claude）｜在自己的电脑上原生使用 Claude

**在 Windows 或 macOS 上，直接用官方 Claude Desktop 对话，在自己的项目目录里用 Claude Code 写代码。** 日常工作用的还是你熟悉的电脑、终端和编辑器，无需把项目搬到 VPS，也不用每天连远程桌面。

我们提供本机环境配置和运行保护。首次配置时，我们可以按套餐远程协助你检查电脑和网络。配置完成后，你自己在本机使用 Claude，**beat claude 负责启动前检查、运行中监测和异常记录**。

[查看 Pro、Max、Ultra 套餐并咨询客服 ↗](https://www.beatclaude.com/products/8?utm_source=github&utm_medium=referral&utm_campaign=beat_claude&utm_content=readme)　·　[已有卡片，下载客户端 ↗](https://www.beatclaude.com/download?utm_source=github&utm_medium=referral&utm_campaign=beat_claude&utm_content=download)　·　[购买前常见问题](docs/faq.md)

## 原生环境怎么配置？我们提供什么？

以商城列出的 **Pro 一个月套餐**为例，交付内容包括 Claude Pro 账号、beat claude 桌面软件、住宅网络节点和一对一远程环境配置。Max、Ultra 的具体服务和期限请在下单前核对。

1. **先确认你的使用场景。** 你用 Windows 还是 Mac？平时只开桌面端，还是也在终端、编辑器里跑 Claude Code？我们按实际用途确认软件、网络和权限要求。
2. **在你的电脑上完成配置。** 用下单的商城账号登录 beat claude，阅读采集告知并激活卡片。进入「本机检测」，核对实测出口 IP 和卡片预设的 IP，在「环境配置」中查看时区、语言、浏览器等设置。首次「一键应用」前会备份相关设置。
3. **一起验证日常使用流程。** 在「Claude 运行保护」中选择保护方式，确认能启动你要用的客户端，再看一次「拦截记录」，了解遇到异常时如何排查。

## 配置好以后，每天怎么用？

### 用 Claude Desktop 对话

如果你想继续双击原来的桌面图标，选择「基础保护」，保持 beat claude 运行即可。它会定期比对商城检测到的出口 IP，检测异常时会关闭受保护的 Claude。

如果你希望**先检查，再打开 Claude**，选择「受控启动」。在 beat claude 里点击「启动 Claude」，检查通过后会打开本机安装的官方 Claude Desktop。之后就在熟悉的 Claude 窗口里对话、处理文件。受控启动需要兼容的 Clash / mihomo 环境，开启后请从 beat claude 启动桌面端。

![受控启动界面示例，Claude Desktop 正在受保护运行，Claude Code 可单独开启保护](assets/active.png)

### 用 Claude Code 写代码

假设你已经安装并登录 Claude Code，今天想修复本机项目里一个失败的测试。无需打开 Claude Desktop，按下面三步操作即可。

1. 在「Claude 运行保护」中选择「受控启动」，开启「同时保护 Claude Code」。
2. 点击「只用 Claude Code」，等待检查通过。这一步开启保护，不会替你打开终端或选择项目。
3. 打开平时用的终端，进入本机项目目录，运行 `claude`。用编辑器插件的用户也可以回到原来的工作区启动 Claude Code。

现在你可以让 Claude Code 分析测试失败的原因，在原来的编辑器里查看改动，再用项目自己的测试命令验证。**触发保护时，正在执行的 Claude Code 任务也会中断**，长任务开始前请先保存工作。

## 换了 Wi-Fi，正在运行的 Claude 会怎样？

例如你从办公室 Wi-Fi 切到手机热点，beat claude 会重新检查网络。受控运行时，如果确认出口 IP 已变化，它会关闭受保护的 Claude 进程。你可以在「拦截记录」里看到发生时间、被关闭的程序和具体原因。

![出口 IP 变化后，Claude Desktop 已关闭，拦截记录显示原因和时间](assets/ended.png)

网络恢复后，点「只检查网络」可以先看结果。要继续工作，再点「启动 Claude」或「只用 Claude Code」。两张界面图均使用模拟数据演示。

## 这套方案已经用了多久？

最早一批客户从 **2026 年 6 月** 持续使用到 **12 月**。从 **2026 年 11 月 12 日** 起，我们开始大规模部署，我自己也在本机使用 Claude Pro。

据团队统计，截至 **2026 年 12 月 28 日**，使用这套方案稳定运行的账号包括 **200+ Pro、50+ Max、20+ Ultra**。各账号使用时长不同，这组数字不能用于推算封号率。运行保护能处理检测到的网络异常，无法保证账号永不被封。

## 下单前请确认

- **设备与权限**。一张激活卡绑定一台电脑。激活后软件会随系统登录自动启动。Windows 版需要管理员权限，并会停用 Claude Cowork 后台服务。依赖 Cowork 或使用公司电脑的用户，请先确认兼容性。
- **联网与隐私**。原生使用指客户端在本机运行，Claude 仍需联网。beat claude 会定期向商城上报网络和环境诊断信息，详见[权限与数据采集说明](docs/faq.md#permissions)。
- **使用范围**。运行保护针对 Claude Desktop 和可选的 Claude Code。只用浏览器网页版、已有订阅或需要多台设备的用户，建议先向客服确认适用范围和费用。

**[去商城查看套餐和价格，点击「联系客服」 ↗](https://www.beatclaude.com/products/8?utm_source=github&utm_medium=referral&utm_campaign=beat_claude&utm_content=plans)**

咨询时可以直接复制这段话。

> 我用 Windows / macOS，平时用 Claude Desktop / Claude Code，已有 / 还没有 Claude 订阅。想在自己的电脑上原生使用，哪个套餐适合我？是否包含网络、远程配置和后续支持？

本仓库提供产品说明和使用指南，未发布客户端源码。beat claude 是独立第三方工具，与 Anthropic 无隶属关系。
