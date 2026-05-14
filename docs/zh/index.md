# Rover

基于 [sing-box](https://sing-box.sagernet.org/) 内核的新一代代理客户端，简洁、强大、易用。

<div class="grid cards" markdown>

-   :material-rocket-launch:{ .lg .middle } __快速上手__

    ---

    5 步开始使用 Rover，从安装到代理上网

    [:octicons-arrow-right-24: 开始](guide/index.md)

-   :material-download:{ .lg .middle } __安装与更新__

    ---

    系统要求、安装步骤、更新方法

    [:octicons-arrow-right-24: 查看](guide/install.md)

-   :material-view-dashboard:{ .lg .middle } __看板__

    ---

    一键启动内核、系统代理、TUN 模式

    [:octicons-arrow-right-24: 了解](guide/dashboard.md)

-   :material-shield-check:{ .lg .middle } __DNS 防泄漏__

    ---

    配置 DNS 策略，防止 DNS 查询泄露

    [:octicons-arrow-right-24: 配置](guide/dns-policies.md)

</div>

## 核心特性

| 特性 | 说明 |
|------|------|
| **看板控制中心** | 一键启动内核、系统代理、TUN 模式，实时查看流量与网络状态 |
| **智能分流** | 基于域名、IP、进程名、规则集的多维度流量分流策略 |
| **DNS 防泄漏** | 支持 DoH/DoT/UDP/TCP 多协议，内置并发解析与 Bootstrap 机制 |
| **规则集管理** | 支持 Clash / sing-box / GeoIP / GeoSite 远程规则集及本地自定义规则 |
| **预设模板** | 内置三套分流模板，一键导入即可使用 |

## 文档导航

- **使用指南** — [快速上手](guide/index.md)、[安装](guide/install.md)、[看板](guide/dashboard.md)、[订阅](guide/profiles.md)、[代理](guide/proxies.md)、[策略](guide/policies.md)、[DNS 策略](guide/dns-policies.md)、[规则集](guide/rule-providers.md)、[连接](guide/connections.md)、[日志](guide/logs.md)、[设置](guide/settings.md)
- **进阶** — [架构概览](advanced/index.md)、[DNS 系统详解](advanced/dns-architecture.md)、[配置生成流程](advanced/config-generation.md)、[规则条件参考](advanced/rule-reference.md)、[内置规则集](advanced/builtin-rulesets.md)、[预设模板](advanced/templates.md)、[系统服务](advanced/roverservice.md)、[Rover DNS](advanced/rover-dns.md)、[典型场景](advanced/scenarios.md)、[常见问题](advanced/faq.md)
