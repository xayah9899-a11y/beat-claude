# beat claude（打败claude） · Claude 运行保护

**电脑从 Wi-Fi 切到手机热点，Claude 还在跑。你知道它的出口 IP 变了吗？**

beat claude 在 Windows 和 macOS 上检查网络出口。开启受控启动后，它会在启动 Claude 前检查网络，运行中持续复查。发现出口 IP 与预期不一致时，它会关闭受保护的 Claude 进程，并在本机留下原因和时间。

## 客户用了多久？现在有多少账号在用？

最早一批客户从 **2026 年 6 月** 持续使用这套方案到 **12 月**。从 **2026 年 11 月 12 日** 起，我们开始大规模部署。

据团队统计，截至 **2026 年 12 月 28 日**，使用这套方案稳定运行的 Claude 账号包括 **200+ Pro、50+ Max、20+ Ultra**。我自己的电脑也在用这套方案运行 Claude Pro。

以上为实际使用规模，无法据此推算封号率。运行保护能处理检测到的网络异常，不能保证账号永不被封。

**[去商城查看 Pro、Max、Ultra 套餐并咨询客服 ↗](https://www.beatclaude.com/products/8?utm_source=github&utm_medium=referral&utm_campaign=beat_claude&utm_content=readme)**　·　[购买前常见问题](docs/faq.md)

## 出口变了，软件会怎么处理？

假设你在办公室启动了 Claude Desktop，后来电脑切到了手机热点。换网后，软件会重新检查。**如果确认出口 IP 已变化**，你会看到下面的提示。打开「拦截记录」可以查到时间、关闭了哪个程序，以及触发原因。

![受控启动界面示例，出口 IP 变化后 Claude Desktop 已关闭，本机保留一条拦截记录](assets/ended.png)

等网络恢复后，点「只检查网络」就能先看结果，不会打开 Claude。再次点击「启动 Claude」时，软件会重新检查。

## 哪种保护方式适合你？

- **习惯从原来的快捷方式打开 Claude Desktop**，可以选「基础保护」。软件会比对商城检测到的公网 IP 和卡片预设的 IP，检测异常时关闭 Claude。
- **想在启动前就检查网络**，可以选「受控启动」。需要兼容的 Clash / mihomo 环境，开启后要从 beat claude 启动 Claude。
- **还在终端或编辑器里用 Claude Code**，可以单独开启「同时保护 Claude Code」。触发保护时，正在执行的任务也会中断。长任务开始前请先保存工作。

![受保护运行界面示例，当前选择受控启动，Claude Code 可以单独开启保护](assets/active.png)

两张图均由客户端界面组件配合模拟数据生成，用来说明操作过程。上面的账号规模来自团队实际使用统计。

## 购买前先确认

客户端需要商城账号和有效卡片，每张卡绑定一台设备。请先确认所选套餐是否包含客户端授权、环境配置和后续支持。不同套餐的交付内容以商品页和客服确认为准。

**[查看套餐和价格 ↗](https://www.beatclaude.com/products/8?utm_source=github&utm_medium=referral&utm_campaign=beat_claude&utm_content=plans)**　·　[了解权限与数据采集](docs/faq.md#permissions)　·　[已有卡片，下载客户端 ↗](https://www.beatclaude.com/download?utm_source=github&utm_medium=referral&utm_campaign=beat_claude&utm_content=download)

进入商品页，点「联系客服」，可以直接问：

> 我用的是 Windows / macOS，平时用 Claude Desktop / Claude Code，想了解哪款套餐包含桌面端授权，一台电脑怎么配置，换电脑时怎么处理？

本仓库提供产品说明和使用指南，客户端源码未在此发布。beat claude 是独立第三方工具，与 Anthropic 无隶属关系。
