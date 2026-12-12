# 代理客户端 IPv6 设置对照表

按平台、客户端和运行模式找对应行。表格摘自第 42 期文章，默认行为和设置入口沿用原文。修改后按原文的浏览器与命令行步骤重新检测。 [第 42 期原文](https://lukevoidx.com/articles/ipv6-leak-check-and-fix)

| 平台 | 软件 | 默认会不会漏 | 要怎么设 |
|---|---|---|---|
| Windows | v2rayN（Tun 模式） | 不漏：「严格路由」默认开，把 IPv6 挡掉 | 设置 → 参数设置 → Tun 模式设置 →「严格路由」保持打开；「启用 IPv6」保持关闭 |
| Windows | Clash Verge Rev（Tun 模式） | 不漏：「IPv6」默认开，IPv6 进隧道 | 设置 → Clash 设置 →「IPv6」保持打开（实测：关掉会漏） |
| Windows | v2rayN、Clash 只开系统代理 | 浏览器不漏；不认系统代理的程序会直接出去 | 想整台电脑都管住，改开 Tun |
| 安卓 | v2rayNG、Clash Meta for Android、FlClash 等（VPN 模式） | 不漏：VPN 没接管 IPv6，系统直接挡掉 | 不用改。v2rayNG「启用 IPv6」开或关都不漏，节点不支持 IPv6 就保持默认关闭 |
| iPhone | 小火箭（Shadowrocket） | 不漏 | 保持默认；照 DNS 那期视频在「配置 → 通用」关掉「启用 IPv6」的，也不用改回 |
| Mac | 小火箭 | 不漏（实测：IPv6 走节点） | 保持默认 |
| Mac | Clash Verge Rev（Tun 模式） | 不漏：「IPv6」默认开，IPv6 进隧道 | 跟 Windows 一样，「IPv6」保持打开 |
| Mac | v2rayN（Tun 模式） | 可能漏：Mac 上「严格路由」挡不住 IPv6 | 开 Tun 时输入「系统的 sudo 密码」（就是 Mac 登录密码）；设置 → 参数设置 → Tun 模式设置 → 打开「启用 IPv6」，让 IPv6 进隧道 |
| 家里网络 | 旁路由 | 主路由开着 IPv6 就会漏：IPv6 由主路由直接发给设备，不经过旁路由 | 在发 IPv6 的主路由或光猫上关掉 IPv6，设备断开 Wi-Fi 再重连 |
| 家里网络 | 软路由当主路由：PassWall 2 | 可能漏：「IPv6 透明代理」默认关 | 节点支持 IPv6：打开「IPv6 透明代理」；不支持：LAN 的 RA、DHCPv6、NDP 三项改「已禁用」 |
| 家里网络 | 软路由当主路由：OpenClash | 可能漏：「IPv6 流量代理」默认关 | 节点支持 IPv6：插件设置 → IPv6 设置 → 打开「IPv6 流量代理」；不支持：同上，让软路由不发 IPv6 |
| 各平台 | 机场专用魔法 App、VPN App | 不确定，大多不开源 | 先测；漏了换成上面这些主流软件，订阅一般能直接导入 |
| 各平台 | Chrome 浏览器 | 开了「使用安全 DNS」又选了指定服务商时，可能绕开魔法自己查地址 | 设置 → 搜索 DNS →「使用安全 DNS」关掉 |

修好以后，回到上面的两步再测一次。界面文字以 2026 年 12 月的版本为准，软件更新后可能有出入。

**表格依据**：v2rayN、Clash Verge Rev、v2rayNG、OpenClash 的默认值来自各自的开源代码（v2rayN `ConfigItems.cs`、Clash Verge Rev `config/clash.rs`、v2rayNG `CoreVpnService.kt`、OpenClash `settings.lua`），安卓的挡法见 Android `VpnService.Builder.allowFamily` 文档；Mac 上严格路由不挡 IPv6，是因为 sing-tun 只在 Linux、Windows 实现了严格路由。Windows 两行来自观众 Windows 实机录屏，Mac 小火箭为 Mac 实测。学术参考：南加州大学 Cho、Heidemann 的研究（arXiv 2512.19698），只支持 IPv4 的 VPN 访客中，有 5%～57% 暴露了原生 IPv6。
