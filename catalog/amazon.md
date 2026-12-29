# Amazon

Amazon 把可能用于训练的抓取，与搜索、用户触发访问分成三个名称。

## Amazonbot {#amazonbot}

| 字段 | 值 |
| --- | --- |
| 名称 | Amazonbot |
| 类型 | 爬虫 |
| 运营方 | Amazon |
| 训练 | 可能 |
| 其他用途 | 改进 Amazon 的产品和服务 |
| 结论 | 禁止 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Amazon 说明，Amazonbot 用于改进产品和服务，帮助向顾客提供更准确的信息，并且可能用于训练 Amazon 的 AI 模型。搜索体验由 Amzn-SearchBot 负责，用户提问时的即时抓取由 Amzn-User 负责；这两个名称都写明不用于生成式模型训练。

禁止 Amazonbot 是为了拒绝它已经写明的训练可能。Amazon 的原文同时写了改进产品，因此这一禁止不只作用于训练。三个名称的设置相互独立。

Amazon 还说明，这些爬虫可能使用最长 30 天前的 robots.txt 缓存，并且把页面上的 noarchive 理解为不要将该页用于模型训练。

### 依据

- https://developer.amazon.com/docs/amazonbot/amazonbot

## Amzn-SearchBot {#amzn-searchbot}

| 字段 | 值 |
| --- | --- |
| 名称 | Amzn-SearchBot |
| 类型 | 爬虫 |
| 运营方 | Amazon |
| 训练 | 否 |
| 其他用途 | Amazon 产品中的搜索体验，例如 Alexa |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

允许 Amzn-SearchBot 后，内容可以出现在 Alexa 等搜索体验中。Amazon 写明，它不为生成式模型训练抓取内容。若 robots.txt 没有点名 Amzn-SearchBot，但允许了其他搜索爬虫，它会按那些搜索爬虫的规则抓取。

### 依据

- https://developer.amazon.com/docs/amazonbot/amazonbot

## Amzn-User {#amzn-user}

| 字段 | 值 |
| --- | --- |
| 名称 | Amzn-User |
| 类型 | 爬虫 |
| 运营方 | Amazon |
| 训练 | 否 |
| 其他用途 | 用户提问时获取即时信息 |
| 结论 | 放行 |
| 遵守 robots.txt | 可能不适用 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

顾客向 Alexa 提问且需要最新信息时，Amzn-User 可能即时抓取网页。Amazon 写明，它不为生成式模型训练抓取内容，并且因为访问可由用户发起，可能不会遵守全部 robots.txt 规则。

### 依据

- https://developer.amazon.com/docs/amazonbot/amazonbot
