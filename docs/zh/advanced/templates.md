# 预设模板

Rover 内置了三套预设分流模板，可以在「策略」页面点击**导入** → **预设模板**一键导入。

!!! info "模板会同时导入策略规则和 DNS 策略"
    每套预设模板包含完整的策略规则 + DNS 策略配置，导入后无需额外配置 DNS。

## 国外代理+其余直连

适合仅需访问少量国外网站的用户。

- **DNS 策略**：统一使用本地 DNS 解析，简洁高效
- **流量分配**：仅已知国外站点（GFW 列表、海外媒体等）走代理，其余全部直连
- **最终出站**：直连

!!! details "规则概览"
    ```
    策略规则:
      1. rule_set: [ProxyGFWlist] → 代理
      2. rule_set: [geosite-cn] → 直连
      3. rule_set: [geoip-cn] → 直连
      final → 直连

    DNS 规则:
      1. rule_set: [geosite-cn] → dns_direct_out
      2. rule_set: [geosite-geolocation-!cn] → dns_proxy_out
      final → dns_direct_out
    ```

!!! tip "适用场景"
    日常上网为主，偶尔访问国外网站。最大限度保障国内访问速度与稳定性。

## 国内直连+其余代理

适合需要全局代理的用户。

- **DNS 策略**：国内域名使用本地 DNS 解析；国外域名使用 Google DoT 经代理解析
- **流量分配**：国内域名及 IP 直连，其余所有未匹配流量均走代理
- **最终出站**：代理

!!! details "规则概览"
    ```
    策略规则:
      1. rule_set: [geosite-cn] → 直连
      2. rule_set: [geoip-cn] → 直连
      3. rule_set: [LocalAreaNetwork] → 直连
      final → 代理

    DNS 规则:
      1. rule_set: [geosite-cn] → dns_direct_out
      2. domain_suffix: [".google.com", ".youtube.com"] → dns_proxy_out
      final → dns_proxy_out (8.8.8.8 via proxy)
    ```

!!! tip "适用场景"
    需要全局代理保障隐私与访问能力，仅国内流量直连保证速度。

## 全能分流平衡方案

兼顾速度与隐私的全能方案。

- **DNS 策略**：国内使用阿里云 UDP 快速解析；国外使用 Google DoT 加密并开启 FakeIP 模式
- **流量分配**：自动识别内网、国内域名及 IP 直连；国外目标自动调度至代理服务器
- **特性**：集成 DNS 劫持、流量嗅探与独立缓存

!!! details "规则概览"
    ```
    策略规则:
      1. rule_set: [LocalAreaNetwork] → 直连
      2. rule_set: [geosite-cn] → 直连
      3. rule_set: [geoip-cn] → 直连
      4. rule_set: [ProxyGFWlist] → 代理
      5. rule_set: [ProxyLite] → 代理
      final → 代理

    DNS 规则:
      国内 → dns_direct_out (223.5.5.5, UDP)
      国外 → dns_proxy_out (Google DoT, FakeIP)
      final → dns_proxy_out
    ```

!!! tip "适用场景"
    日常使用推荐方案，自动处理国内外分流，兼顾隐私安全与访问速度。

## 自定义模板

导入模板后，你可以自由修改规则：

- 删除不需要的规则
- 添加自定义规则
- 调整规则顺序
- 修改最终出站
- 修改 DNS 策略

模板只是起点，所有规则都可以按需调整。

!!! warning "修改模板后不会再自动更新"
    导入模板等同于添加自定义规则，后续修改需要手动操作。如果想恢复初始模板，重新导入即可（会覆盖当前规则）。
