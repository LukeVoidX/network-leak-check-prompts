# 网络泄漏检测提示词

三段可直接复制给 Claude Code、Codex 的中文提示词，用于在代理开启时排查 IPv6、DNS 和 WebRTC 泄漏。适合已经在使用代理、想检查真实 IP 或 DNS 查询有没有绕开代理的人。

| 检查项 | 提示词 | 原文 | 视频 |
| --- | --- | --- | --- |
| IPv6 | [复制提示词](prompts/ipv6.md) | [IPv6 泄漏检查与修复](https://lukevoidx.com/articles/ipv6-leak-check-and-fix) | [YouTube](https://youtu.be/ao0LP_wLebM) |
| DNS | [复制提示词](prompts/dns.md) | [DNS 泄漏防护指南](https://lukevoidx.com/articles/dns-leak-protection-guide) | [YouTube](https://www.youtube.com/watch?v=gRpViKi23jQ) |
| WebRTC | [复制提示词](prompts/webrtc.md) | [WebRTC 泄漏防护指南](https://lukevoidx.com/articles/webrtc-leak-protection-guide) | [YouTube](https://www.youtube.com/watch?v=ONd_rAYLji0) |

三段提示词均逐字摘自 [第 42 期文章](https://lukevoidx.com/articles/ipv6-leak-check-and-fix)。原理和手动操作演示见上表及 [LukeVoidX 的 YouTube 频道](https://www.youtube.com/@lukevoidx)。

## 怎么用

1. 保持代理开启。打开对应的提示词文件，用代码块右上角的复制按钮复制全文，粘贴到 Claude Code、Codex 或其他 AI 助手。只能聊天的助手也可以用，按它给出的步骤手动操作即可。
2. 三种都想查时，把三段放在同一条消息里，并在最前面加上下面这句。
3. 告诉助手你用的设备和软件。让它先检测、列出修改计划，等你确认后再执行，最后重新检测。每项修改都应记录原值和恢复方法。手机、路由器、浏览器和代理软件中的开关按提示手动操作。

> 下面三段任务请按 IPv6 → DNS → WebRTC 的顺序处理，每完成一段向我汇报后再开始下一段。

## 使用限制

- 检测使用 BrowserLeaks 的 [IPv6](https://browserleaks.com/ip)、[DNS](https://browserleaks.com/dns) 和 [WebRTC](https://browserleaks.com/webrtc) 页面，电脑上还会用到系统自带命令。
- 优先在代理软件里解决问题，最后才考虑关闭 IPv6。
- WebRTC 保护可能影响网页版视频会议，例如腾讯会议和飞书网页版。提示词包含临时取消保护的方法。
- 软件或浏览器更新后，界面文字可能变化。按你实际看到的界面向助手说明。

## 手动排查资料

- [代理客户端 IPv6 设置对照表](docs/ipv6-client-matrix.md)按平台和运行模式查默认行为及设置入口。
- [DNS 与 WebRTC 手动复测清单](docs/dns-webrtc-retest.md)修改设置后逐台设备、逐个浏览器复测。

## 许可证

本仓库收录的三段提示词、README 及手动排查资料采用 [CC BY 4.0](LICENSE)。分享或改编时，请注明作者 LukeVoidX、保留原文链接，并标明所做的修改。
