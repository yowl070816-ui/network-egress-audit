# Network Egress Audit · 网络出口巡检

一个可复用的 Agent Skill，用于在自有或获授权的网络中核查 DNS、WebRTC、IPv4/IPv6 出口和路径 MTU。

## 从一次误判说起

最初的症状是网页打不开。后来，网页能开了，大文件和 SSH 却依然间歇卡住。我原以为约 0.05 MB/s 是线路的带宽上限，但服务器自身下载更快，SSH 日志也指向需要继续排查的链路阶段。多项配置调整后，5 MB 样本的速度从 0.04–0.05 MB/s 提升到 0.61–0.97 MB/s。案例保留了原始记录里的矛盾和证据缺口，读者可以用自己的链路复测。

## 使用

将 [network-egress-audit](skills/network-egress-audit) 整个目录导入支持 Agent Skills 的工具。示例提问：

> 用 $network-egress-audit 排查我的自管隧道。为什么网页能打开，大文件却经常卡住？

| 文件 | 用途 |
| --- | --- |
| [Skill 定义](skills/network-egress-audit/SKILL.md) | 从预期路径到实际观察，逐项检查出口、解析、媒体和传输 |
| [MTU 黑洞案例](skills/network-egress-audit/references/mtu-blackhole.md) | 看当初如何误判，按步骤复测并判断证据支持什么 |
| [巡检清单](examples/checklist.md) | 记录上线前后、故障切换前后的结果 |

先记录各地址族与应用的预期路径。每次只改一项配置，再用原条件复测。每条结论应能追溯到具体设备、时间、配置和测试端点。账号状态由平台独立判断，单次网络检查只说明相应的测试路径。

## 许可证

[MIT](LICENSE)
