# Meta

Meta 当前文档列出五个名称。训练相关的是 Meta-ExternalAgent。链接预览使用 facebookexternalhit。

## Meta-ExternalAgent {#meta-externalagent}

| 字段 | 值 |
| --- | --- |
| 名称 | Meta-ExternalAgent |
| 类型 | 爬虫 |
| 运营方 | Meta |
| 训练 | 是 |
| 其他用途 | 直接索引内容以改进产品 |
| 结论 | 禁止 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Meta 说明，Meta-ExternalAgent 用于训练基础模型，或直接索引内容以改进产品。在 Meta 的 AI 产品中引用并链接到网站，由 Meta-WebIndexer 负责。禁止 Meta-ExternalAgent 是为了拒绝已经写明的训练用途；它也可能影响 Meta 所说的产品内直接索引。日志和 robots.txt 中的名称大小写可能写成 meta-externalagent，匹配时按不区分大小写处理。

### 依据

- https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers

## Meta-WebIndexer {#meta-webindexer}

| 字段 | 值 |
| --- | --- |
| 名称 | Meta-WebIndexer |
| 类型 | 爬虫 |
| 运营方 | Meta |
| 训练 | 否 |
| 其他用途 | 改进 Meta AI 搜索结果 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Meta 说明，Meta-WebIndexer 用于提高 AI 搜索结果的质量。允许它，有助于 Meta 的 AI 产品引用并链接到站点内容。当前文档没有把它写成训练爬虫。

### 依据

- https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers

## Meta-ExternalFetcher {#meta-externalfetcher}

| 字段 | 值 |
| --- | --- |
| 名称 | Meta-ExternalFetcher |
| 类型 | 爬虫 |
| 运营方 | Meta |
| 训练 | 否 |
| 其他用途 | 按用户请求抓取单个链接 |
| 结论 | 放行 |
| 遵守 robots.txt | 可能不适用 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Meta-ExternalFetcher 在用户请求时抓取单个链接，并支持评估和改进代理式能力。Meta 说明，因为它执行的是用户要求的抓取，所以可能绕过 robots.txt。

### 依据

- https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers

## Meta-ExternalAds {#meta-externalads}

| 字段 | 值 |
| --- | --- |
| 名称 | Meta-ExternalAds |
| 类型 | 爬虫 |
| 运营方 | Meta |
| 训练 | 否 |
| 其他用途 | 改进广告和其他业务产品 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Meta 说明，Meta-ExternalAds 用于改进广告和其他业务相关产品。当前文档没有把它写成训练爬虫。它和负责训练的 Meta-ExternalAgent 是不同名称。

### 依据

- https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers

## facebookexternalhit {#facebookexternalhit}

| 字段 | 值 |
| --- | --- |
| 名称 | facebookexternalhit |
| 类型 | 爬虫 |
| 运营方 | Meta |
| 训练 | 否 |
| 其他用途 | 链接预览 |
| 结论 | 放行 |
| 遵守 robots.txt | 可能不适用 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

facebookexternalhit 在链接被分享到 Facebook、Instagram 或 Messenger 等应用时，读取页面的标题、说明和缩略图。Meta 说明，它在做安全或完整性检查时可能绕过 robots.txt。禁止它会影响分享链接时的预览。

### 依据

- https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers

## FacebookBot {#facebookbot}

| 字段 | 值 |
| --- | --- |
| 名称 | FacebookBot |
| 类型 | 爬虫 |
| 运营方 | Meta |
| 训练 | 可能 |
| 其他用途 | 旧文档称用于语音识别相关的语言模型 |
| 结论 | 可疑 |
| 遵守 robots.txt | 未说明 |
| 证据 | 社区记载 |
| 核对日期 | 2026-12-29 |

### 释义

2026-12-29 查阅的 Meta 爬虫页不再列出 FacebookBot。第三方根据已撤下的旧文档，把它描述为抓取公开页面、用于改进语音识别语言模型的爬虫。当前若要控制 Meta 的基础模型训练，应对准 Meta-ExternalAgent。是否额外禁止 FacebookBot，可以按个人情况决定。

### 依据

- https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers
- https://github.com/ai-robots-txt/ai.robots.txt
