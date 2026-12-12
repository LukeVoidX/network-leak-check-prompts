# DNS 与 WebRTC 手动复测清单

保持代理开启。修改前先记录检测结果和设置原值，修改后回到同一个检测页面对照。DNS 按设备复测，WebRTC 按浏览器复测。

## DNS

- [ ] 在电脑和手机上分别打开 [BrowserLeaks DNS](https://browserleaks.com/dns)，等检测完成。
- [ ] 查看「Your DNS Servers」里的 ISP 和国家，确认修改前出现的中国运营商已经消失。
- [ ] 如需交叉验证，在修改前后分别查看 [ipleak.net](https://ipleak.net/) 或 [DNSLeakTest.com](https://dnsleaktest.com/)。
- [ ] 如果仍出现中国运营商，记下哪台设备、哪一层仍在漏，按记录恢复设置。

原文与步骤见 [DNS 泄漏防护指南](https://lukevoidx.com/articles/dns-leak-protection-guide)及 [DNS 提示词](../prompts/dns.md)。

## WebRTC

- [ ] 在每个改过设置的浏览器中打开 [BrowserLeaks WebRTC](https://browserleaks.com/webrtc)，用 Ctrl+F5 或 Cmd+Shift+R 强制刷新。
- [ ] 查看「Your WebRTC IP」里的「Public IP Address」，确认真实的国内公网 IP 已消失。「Local IP Address」里的内网地址或 `.local` 名称可以略过。
- [ ] 如需交叉验证，在 [ippure.com](https://ippure.com/) 刷新并再次运行 WebRTC 详细检测，确认服务器没有再次检测到此前暴露的真实 IP。
- [ ] 如果仍显示真实公网 IP，记下浏览器，并按记录恢复设置。
- [ ] 如果保护影响网页版视频会议，按对应浏览器的原文步骤临时关闭保护，会后恢复。

原文与步骤见 [WebRTC 泄漏防护指南](https://lukevoidx.com/articles/webrtc-leak-protection-guide)及 [WebRTC 提示词](../prompts/webrtc.md)。
