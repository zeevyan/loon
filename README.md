# loon

自用 Loon 配置仓库 —— 插件、脚本与订阅地址。

## 目录

| 文件 | 说明 | 类型 |
| --- | --- | --- |
| [`Talkatone-AdBlock.plugin`](Talkatone-AdBlock.plugin) | Talkatone 去广告 | 插件（纯 Rule） |
| [`net-lsp-x.lpx`](net-lsp-x.lpx) | 网络信息 𝕏 | 插件（脚本型） |
| [`net-lsp-x.js`](net-lsp-x.js) | 网络信息 𝕏 对应脚本 | 脚本 |

## 订阅地址

### Talkatone 去广告

拦截 Talkatone（`im.talkme.talkmeim`）内的广告与广告竞价流量：
AdMob / InMobi / Smadex / Smaato / Fyber(InnerActive) / PubMatic /
Amazon APS / PubNative / MobileFuse / Bidswitch 等。

```
https://raw.githubusercontent.com/zeevyan/loon/main/Talkatone-AdBlock.plugin
```

- 纯 `[Rule]` 域名拦截，**不需要 Mitm，不需要装证书**，不依赖任何脚本。
- ⚠️ 副作用：Talkatone 的「看广告领免费分钟数 / 解锁奖励」会一并失效。

### 网络信息 𝕏

显示当前网络、入口节点与落地节点的运营商信息；节点域名可用指定 DNS 解析，
并优先按 `[Host]` 映射解析。

```
https://raw.githubusercontent.com/zeevyan/loon/main/net-lsp-x.lpx
```

- 脚本型插件，长按节点 / 策略组触发。
- `script-path` 指向 jsDelivr **绝对地址**，插件单独导入即可自动拉取脚本，
  不再要求 `.js` 与 `.lpx` 同目录。
- 改完脚本后 jsDelivr 对 `@main` 有约 12 小时缓存。要立刻生效，访问一次
  `https://purge.jsdelivr.net/gh/zeevyan/loon@main/net-lsp-x.js` 刷新缓存。
- 不需要 `[Mitm]` / `[Rewrite]`。

#### 节点域名解析顺序

Loon 解析节点域名是「先查 `[Host]`，再查 DNS」。但脚本运行在沙箱里，
读不到主配置文件，**主配置 `[Host]` 段的映射脚本看不见**，会退化成普通 DNS 解析。
域名一旦被污染，查到的入口 IP 就是错的。

让脚本用上 Host 映射：把主配置 `[Host]` 段里与节点域名相关的行，粘到插件的
「Host 映射」参数里（多条用 `;` 隔开），写法与 Loon 完全一致：

```
node.example.com = 1.2.3.4          命中后直接当 IP 用，不再查 DNS
node.example.com = edge.example.cn  当别名域名继续解析
node.example.com = server:8.8.4.4   用指定 DNS 解析该域名
*.example.com = 1.2.3.4             通配，匹配所有子域名
```

脚本也会尝试从 `$config.getConfig()` 自动读取 `host` 字段（部分 Loon 版本提供）；
读不到时会在日志里写明。参数填写的条目优先级高于自动读取。

完整解析顺序：

1. 节点地址本身是 IP → 直接用
2. 命中「Host 映射」参数 → 按映射走（IP / 别名 / 指定 DNS）
3. `SERVER_DNS`（或 Loon 注入的 server-dns）
4. Loon 默认 DNS（Fake IP 会被丢弃）
5. 第三方 DoH 接口（`DNS=ali/tencent/cf/google`）

## 添加方式

Loon → 配置 → 插件 → 右上角 `+` → 粘贴上面对应的订阅地址。

## 说明

- 所有订阅地址均指向本仓库 `main` 分支的 raw 文件，改动后无需改地址。
- 若自建加速，把 `raw.githubusercontent.com` 替换为对应域名即可。
