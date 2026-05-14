# 内置规则集一览

Rover 内置了大量规则集，按来源分为以下几类。在「策略」页面添加规则时选择**规则集**类型即可引用。

## ACL4SSR 规则集

常用的分流规则集，覆盖常见服务和场景：

| 分类 | 规则集示例 | 说明 |
|------|-----------|------|
| AI 服务 | AI, Claude, OpenAi, Gemini | ChatGPT、Claude 等服务 |
| 开发者 | Developer, Github, Docker, JetBrains | 开发相关域名 |
| 流媒体 | Netflix, DisneyPlus, YouTube, Spotify, Bilibili | 视频音乐平台 |
| 社交 | Telegram, Discord, Twitter, Facebook, Instagram | 社交平台 |
| 游戏 | Steam, Epic, Blizzard, Nintendo | 游戏平台 |
| 科技公司 | Google, Apple, Microsoft, Alibaba, ByteDance | 科技公司服务 |
| 国内 | ChinaDomain, ChinaIp, ChinaMedia, ChinaNet | 国内流量 |
| 广告拦截 | BanAD, BanEasyList, BanEasyPrivacy, BanProgramAD | 广告过滤 |
| 代理列表 | ProxyGFWlist, ProxyLite, ProxyMedia | 代理流量分类 |

!!! tip "广告拦截规则集"
    启用 `BanAD` 或 `BanProgramAD` 可以拦截常见广告域名。注意某些网站可能因广告拦截而显示异常，可通过禁用规则或添加白名单解决。

## GeoSite 规则集

基于 v2ray/domain-list-community 的域名规则：

| 分类 | 示例 | 说明 |
|------|------|------|
| 国家/地区 | `geosite:cn` | 中国大陆域名 |
| 国家/地区 | `geosite:geolocation-!cn` | 非中国大陆域名 |
| 服务 | `geosite:google` | Google 服务 |
| 服务 | `geosite:github` | GitHub 服务 |
| 服务 | `geosite:netflix` | Netflix 服务 |

!!! details "GeoSite 与 ACL4SSR 的区别"
    - **GeoSite** — 来自 v2ray 社区，按服务/国家分类的域名列表，更新频率高
    - **ACL4SSR** — 来自 ACL4SSR 项目，按使用场景分类，更适合代理分流

    两者可以混合使用，例如：
    - 用 `GeoSite:cn` 匹配国内域名
    - 用 `ACL4SSR:ProxyGFWlist` 匹配 GFW 列表

## GeoIP 规则集

基于 v2ray/geoip 的 IP 规则：

| 分类 | 示例 | 说明 |
|------|------|------|
| 国家/地区 | `geoip:cn` | 中国大陆 IP |
| 国家/地区 | `geoip:us` | 美国 IP |
| 国家/地区 | `geoip:jp` | 日本 IP |
| 私有地址 | `geoip:private` | 私有网络 IP |

## Clash 规则集

兼容 Clash 格式的远程规则集，支持自定义 URL。

## sing-box 规则集

sing-box 原生 `.srs` 格式的规则集，包括 ACL4SSR 转换后的规则和 GeoIP/GeoSite 规则。

## 使用方式

在「策略」页面添加规则时：

1. 选择规则类型为**规则集**
2. 点击**选择规则集**按钮
3. 浏览内置规则集或输入自定义 URL
4. 选中后保存

!!! tip "搜索规则集"
    内置规则集列表支持关键词搜索。输入服务名称（如 `youtube`）或分类名称（如 `AI`）即可快速筛选。
