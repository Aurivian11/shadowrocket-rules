# Shadowrocket 分流配置 · 分开版

在 `AI` 和 `谷歌` 中分别选节点。Gemini 跟随海外 AI，YouTube 跟随 Google。国内 AI 继续直连。

**[🚀 一键导入小火箭 · 分开版](https://lowertop.github.io/Shadowrocket-First/redirect.html?url=shadowrocket://config/add/https://raw.githubusercontent.com/Aurivian11/shadowrocket-rules/main/%E5%88%86%E5%BC%80%E7%89%88.conf)**　·　[查看配置](./%E5%88%86%E5%BC%80%E7%89%88.conf)　·　[配置直链](https://raw.githubusercontent.com/Aurivian11/shadowrocket-rules/main/%E5%88%86%E5%BC%80%E7%89%88.conf)　·　[切换到合并版](https://github.com/Aurivian11/shadowrocket-rules-merged)

<p align="center">
  <a href="./assets/import.png"><img src="./assets/import.png" width="244" height="244" alt="Shadowrocket 分开版导入二维码"></a><br>
  <strong>扫码导入分开版</strong> · <a href="./assets/import.png">查看大图</a>
</p>

## 如何导入

1. 先在 Shadowrocket 添加自己的节点或订阅。这份配置不提供节点。
2. 在 iPhone 或 iPad 的 Safari 中点击上方「一键导入」，通过 LOWERTOP 跳转页打开 Shadowrocket。回到「配置」页，确认已选用 `分开版.conf`，将首页「全局路由」设为「配置」。
3. 打开代理分组，分别为 `AI`、`谷歌` 选节点。两组初始都选 `PROXY`，跟随首页节点。需要不同出口时，请手动选择不同节点。

如果浏览器没有唤起小火箭，在「配置」页点右上角「＋」，粘贴下面的地址下载。已导入旧版时，请重新下载主配置并更新远程规则集。两版各引用 33 份规则集和 3 份域名集。

```text
https://raw.githubusercontent.com/Aurivian11/shadowrocket-rules/main/%E5%88%86%E5%BC%80%E7%89%88.conf
```

<details>
<summary>查看导入地址与跳转说明</summary>

按钮通过 [LOWERTOP 跳转页](https://github.com/LOWERTOP/Shadowrocket-First/blob/main/redirect.html) 打开小火箭。二维码直接使用下方的导入地址，不经过跳转页。

```text
shadowrocket://config/add/https://raw.githubusercontent.com/Aurivian11/shadowrocket-rules/main/%E5%88%86%E5%BC%80%E7%89%88.conf
```

</details>

## 两个版本怎么选

想把视频流量和 AI 请求分开，选这个版本。如果希望连 Google 登录和共享资源也与 Gemini 同出口，可用[合并版](https://github.com/Aurivian11/shadowrocket-rules-merged)。

| 服务 | 分开版（本仓库） | [合并版](https://github.com/Aurivian11/shadowrocket-rules-merged) |
| --- | --- | --- |
| ChatGPT、Claude、Grok、Copilot | `AI` | `AI与谷歌` |
| Gemini、AI Studio、NotebookLM、Antigravity | `AI` | `AI与谷歌` |
| Google 搜索、账号、Gmail、地图、Drive、Play、Meet | `谷歌` | `AI与谷歌` |
| YouTube、YouTube Music、视频和缩略图 | `谷歌` | `AI与谷歌` |
| DeepSeek、豆包、Kimi、千问、智谱、元宝、MiniMax | `DIRECT` | `DIRECT` |
| 节点选择 | 两组分别选节点 | 选 1 个节点 |

例如，`gemini.google.com` 和 `generativelanguage.googleapis.com` 走 `AI`，`accounts.google.com`、`www.gstatic.com` 和 `maps.googleapis.com` 走 `谷歌`。同一页面可能同时请求两组域名。

## 其他分流规则

两版的以下规则相同。配置自上而下匹配，首条命中生效。`DIRECT` 使用本地网络，`PROXY` 使用首页选中的代理。

| 服务 | 去向 | 默认选择 |
| --- | --- | --- |
| Binance、OKX、Bybit、Gate、TradingView、富途、长桥、老虎等 | `交易所` | `PROXY` |
| TikTok 及其专用视频 CDN | `TikTok` | `PROXY` |
| App Store、iCloud 和 Apple 常规服务 | `苹果服务` | `DIRECT` |
| 哔哩哔哩、短链及相关音视频域名 | `哔哩哔哩` | `DIRECT` |
| 微信、抖音、百度、网易云音乐、豆瓣、微博、知乎、小红书、已列出的银行域名及局域网 | 直连 | `DIRECT` |
| Netflix、Disney+、HBO、Spotify、Telegram、X、Facebook、PayPal、Amazon、GitHub、Microsoft、Sony 和游戏规则集 | 默认代理 | `PROXY` |
| 其余请求 | 按顺序匹配 Global、China、AI 语音地址，再判断地区 | 剩余中国大陆 IP 直连，最后由 `FINAL,PROXY` 处理 |

### 容易混淆的几种情况

- **国内 AI** 按实际访问的域名判断。Kimi、千问等已列出的 `.com` 和 `.ai` 入口也直连。通过第三方平台调用国内模型时，流量跟随平台域名。
- **AI 兼容规则** 中的 Siri、Apple 智能中继、Bing 首页和部分共享验证服务走 `AI`。GitHub Copilot 专用接口优先于普通 GitHub 规则。共享主机上的其他请求也可能命中相同策略。
- **富途资讯** 的 `news.futunn.com` 单独走 `PROXY`，其余命中交易规则的请求走 `交易所`。
- **直连解析失败** 时不切换到代理。此设置作用于所有直连域名。访问失败时可先检查本地 DNS。

## 规则来源与维护

两个版本共用本仓库的 [AI.list](./AI.list) 和 [Trading.list](./Trading.list)。主配置还引用 [blackmatrix7 的 Shadowrocket 规则](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Shadowrocket) 和 [Sukka 的 AI 地址集](https://ruleset.skk.moe/List/ip/ai.conf)。只需导入本页的 `.conf`，无需逐个添加列表。

添加 Google AI 接口时，请放在 `DOMAIN-SUFFIX,googleapis.com,谷歌` 之前。国内 AI 直连规则也应排在通用 AI 规则之前。Apple、Global 和 China 各有一份 `DOMAIN-SET` 和一份 `RULE-SET`，更新时应保留配对。

如遇错分，可在 Shadowrocket 连接记录中核对目标域名、命中规则和实际策略。反馈时只需提供版本、域名和预期去向，请勿附带订阅地址、密钥或完整请求参数。
