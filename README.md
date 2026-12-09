# Claude 使用与账号风险指南

一份独立整理的 Claude 使用指南和两次账号停用后的复盘。覆盖地区与资格、登录和服务故障、账号申诉，以及获授权网络中的连接诊断。

## 先按现象判断

| 现象 | 先做什么 |
| --- | --- |
| 开始使用或订阅前 | 按实际所在地核对 [Anthropic 支持地区政策](https://www.anthropic.com/legal/supported-regions) 和 [Claude Pro 订阅说明](https://support.claude.com/en/articles/8325609-how-do-i-sign-up-for-the-pro-plan)。 |
| 页面打不开、登录失败或请求卡住 | 查看 [Claude 服务状态](https://status.claude.com/)，记录发生时间、错误和使用的客户端。登录问题参考 [Claude 登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)。如果只在一条获授权的网络上重现，再做网络诊断。 |
| 页面或邮件明确提示账号停用 | 保存平台通知、发生时间和受影响的功能。按 [官方申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) 登录受影响的账号并使用申诉入口。其他账号访问或订阅问题查看 [支持渠道](https://support.claude.com/en/articles/9015913-how-to-get-support)。 |

日常使用时核对适用的 [使用政策](https://www.anthropic.com/legal/aup) 和 [消费者服务条款](https://www.anthropic.com/legal/consumer-terms)。提交申诉时，描述你看到的通知、时间线和已经做的排查。凭证、验证码和身份材料留在官方要求的流程中。

## 两次停用带来的误判

我原以为两次停用发生在不同的网络出口上，后来重新核对时间线，发现两次使用的是同一出口。这修正了对当时条件的描述。交接记录没有能归因到该出口的官方个案结论，两个案例也不足以估计某种网络配置的停用风险。

另一次故障里，我把约 0.05 MB/s 的传输速度归咎于线路限速。自管终端的速度对照和 SSH 日志让我把排查转向实际网络路径。后续改动后的传输数据和复测步骤见 [MTU 黑洞案例](skills/network-egress-audit/references/mtu-blackhole.md)。

## 用 Skill 复核

导入 [Skill 目录](skills/network-egress-audit) 后，可以这样问：

> 用 $network-egress-audit 帮我判断 Claude 登录失败更像服务故障、账号状态异常，还是本地连接问题。

- [Skill 定义](skills/network-egress-audit/SKILL.md)用于判断症状、查官方入口，以及按需检查 DNS、WebRTC、IPv4/IPv6 和路径 MTU。
- [巡检清单](examples/checklist.md)用于记录获授权网络的预期行为、实测和回滚结果。

网络检查解释具体请求的连通性和路由行为。账号处理原因以 Anthropic 的通知或申诉回复为准。

## 许可证

[MIT](LICENSE)
