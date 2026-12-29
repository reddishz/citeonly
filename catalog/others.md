# 其他运营方

这里收录本版已经核对、但不必单独成文件的运营方。每个名称仍是独立的一节。

## Perplexity

### PerplexityBot {#perplexitybot}

| 字段 | 值 |
| --- | --- |
| 名称 | PerplexityBot |
| 类型 | 爬虫 |
| 运营方 | Perplexity |
| 训练 | 否 |
| 其他用途 | Perplexity 搜索结果中的展示和链接 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

Perplexity 说明，PerplexityBot 用于在搜索结果中展示并链接网站，并且不用于为基础模型抓取内容。希望被引用时，应放行这个名称。

#### 依据

- https://docs.perplexity.ai/docs/resources/perplexity-crawlers

### Perplexity-User {#perplexity-user}

| 字段 | 值 |
| --- | --- |
| 名称 | Perplexity-User |
| 类型 | 爬虫 |
| 运营方 | Perplexity |
| 训练 | 否 |
| 其他用途 | 用户提问时访问页面并给出链接 |
| 结论 | 放行 |
| 遵守 robots.txt | 否 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

用户向 Perplexity 提问时，Perplexity-User 可能访问页面，以便给出回答并附上来源链接。Perplexity 说明，它不用于全网抓取，也不收集训练基础模型的内容；因为访问由用户发起，它通常忽略 robots.txt。

#### 依据

- https://docs.perplexity.ai/docs/resources/perplexity-crawlers

## Mistral AI

### MistralAI-Training {#mistralai-training}

| 字段 | 值 |
| --- | --- |
| 名称 | MistralAI-Training |
| 类型 | 爬虫 |
| 运营方 | Mistral AI |
| 训练 | 是 |
| 其他用途 | 无 |
| 结论 | 禁止 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

Mistral 说明，MistralAI-Training 抓取网页，用于构建训练其生成式模型的数据集。它不用于搜索索引，也不用于回答 Vibe 中的即时提问。站长可以在 robots.txt 中禁止它。

#### 依据

- https://docs.mistral.ai/robots

### MistralAI-Index {#mistralai-index}

| 字段 | 值 |
| --- | --- |
| 名称 | MistralAI-Index |
| 类型 | 爬虫 |
| 运营方 | Mistral AI |
| 训练 | 否 |
| 其他用途 | Mistral 搜索索引 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

MistralAI-Index 只为索引而自动抓取网页，供 Vibe 中的搜索回答使用。Mistral 写明，它抓取的内容不用于任何生成式模型训练。

#### 依据

- https://docs.mistral.ai/robots

### MistralAI-User {#mistralai-user}

| 字段 | 值 |
| --- | --- |
| 名称 | MistralAI-User |
| 类型 | 爬虫 |
| 运营方 | Mistral AI |
| 训练 | 否 |
| 其他用途 | 用户在 Vibe 中提问时访问页面 |
| 结论 | 放行 |
| 遵守 robots.txt | 未说明 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

用户向 Vibe 提问时，MistralAI-User 可能访问网页，并在回答中附上来源链接。Mistral 写明，它不做自动全网抓取，也不为生成式模型训练抓取内容。

#### 依据

- https://docs.mistral.ai/robots

## Moonshot AI

### KimiBot {#kimibot}

| 字段 | 值 |
| --- | --- |
| 名称 | KimiBot |
| 类型 | 爬虫 |
| 运营方 | Moonshot AI |
| 训练 | 是 |
| 其他用途 | 无 |
| 结论 | 禁止 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

Kimi 说明，KimiBot 抓取可能用于训练其基础模型的内容。禁止它，表示这些内容不应被用于模型训练。搜索和用户触发的访问分别由 Kimi-SearchBot、Kimi-User 负责。

#### 依据

- https://www.kimi.ai/policies/kimi-crawlers

### Kimi-SearchBot {#kimi-searchbot}

| 字段 | 值 |
| --- | --- |
| 名称 | Kimi-SearchBot |
| 类型 | 爬虫 |
| 运营方 | Moonshot AI |
| 训练 | 否 |
| 其他用途 | Kimi 搜索索引 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

Kimi-SearchBot 分析页面并建立搜索索引。Kimi 说明，禁止它会使站点无法出现在 Kimi 的搜索结果中。当前页面把训练任务单独交给 KimiBot。

#### 依据

- https://www.kimi.ai/policies/kimi-crawlers

### Kimi-User {#kimi-user}

| 字段 | 值 |
| --- | --- |
| 名称 | Kimi-User |
| 类型 | 爬虫 |
| 运营方 | Moonshot AI |
| 训练 | 否 |
| 其他用途 | 用户要求的即时访问 |
| 结论 | 放行 |
| 遵守 robots.txt | 可能不适用 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

用户要求总结某篇文章，或提出需要即时检索的问题时，Kimi-User 可能访问页面。Kimi 说明，它不做自动的批量抓取；因为访问由用户触发，robots.txt 规则可能不直接适用。禁止它可能降低站点在这类用户检索中的可见度。

#### 依据

- https://www.kimi.ai/policies/kimi-crawlers

### MoonshotBot {#moonshotbot}

| 字段 | 值 |
| --- | --- |
| 名称 | MoonshotBot |
| 类型 | 爬虫 |
| 运营方 | Moonshot AI |
| 训练 | 不明 |
| 其他用途 | 社区记载中的名称 |
| 结论 | 可疑 |
| 遵守 robots.txt | 未说明 |
| 证据 | 社区记载 |
| 核对日期 | 2026-12-29 |

#### 释义

社区名单收录了 MoonshotBot。2026-12-29 查阅的 Kimi 爬虫页只说明了 KimiBot、Kimi-SearchBot 和 Kimi-User。是否禁止 MoonshotBot，可以按个人情况决定。

#### 依据

- https://www.kimi.ai/policies/kimi-crawlers
- https://github.com/ai-bots-db/ai-bots-db

## Common Crawl

### CCBot {#ccbot}

| 字段 | 值 |
| --- | --- |
| 名称 | CCBot |
| 类型 | 爬虫 |
| 运营方 | Common Crawl |
| 训练 | 可能 |
| 其他用途 | 维护公开的网页抓取数据集 |
| 结论 | 禁止 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

Common Crawl 说明，CCBot 为其开放的网页数据集抓取内容，这些数据可供任何人使用。该机构本身不是一家模型公司。公开数据集常被用于训练，因此若目标包括减少内容进入训练数据，应禁止 CCBot。Common Crawl 也提醒，存在冒用 CCBot 名称的爬虫，需要结合其公布的地址核验。

#### 依据

- https://commoncrawl.org/ccbot

## Allen Institute for AI

### AI2Bot {#ai2bot}

| 字段 | 值 |
| --- | --- |
| 名称 | AI2Bot |
| 类型 | 爬虫 |
| 运营方 | Allen Institute for AI |
| 训练 | 是 |
| 其他用途 | 无 |
| 结论 | 禁止 |
| 遵守 robots.txt | 未说明 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

Ai2 说明，AI2Bot 查找网页内容，这些内容用于训练开放语言模型。页面给出了它使用的 User-Agent，并说明可以用这个标识过滤或拒绝相应流量。页面没有单独写明 robots.txt 行为。

#### 依据

- https://allenai.org/crawler

### Ai2Bot-Dolma {#ai2bot-dolma}

| 字段 | 值 |
| --- | --- |
| 名称 | Ai2Bot-Dolma |
| 类型 | 爬虫 |
| 运营方 | Allen Institute for AI |
| 训练 | 可能 |
| 其他用途 | 社区记载中与 Dolma 数据集相关的名称 |
| 结论 | 可疑 |
| 遵守 robots.txt | 未说明 |
| 证据 | 社区记载 |
| 核对日期 | 2026-12-29 |

#### 释义

社区名单把 Ai2Bot-Dolma 记为 Ai2 与 Dolma 语料相关的爬虫名称。2026-12-29 查阅的 Ai2 爬虫页只说明了 AI2Bot。是否禁止这个名称，可以按个人情况决定。

#### 依据

- https://allenai.org/crawler
- https://github.com/ai-bots-db/ai-bots-db

## DuckDuckGo

### DuckAssistBot {#duckassistbot}

| 字段 | 值 |
| --- | --- |
| 名称 | DuckAssistBot |
| 类型 | 爬虫 |
| 运营方 | DuckDuckGo |
| 训练 | 否 |
| 其他用途 | 为 AI 辅助回答实时抓取页面，并标注来源 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

DuckDuckGo 说明，DuckAssistBot 为 AI 辅助回答实时抓取页面，回答中会突出标注来源，并且这些数据不以任何方式用于训练模型。禁止它不影响普通搜索排名。规则更新后大约 72 小时生效。

#### 依据

- https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot

### DuckDuckBot {#duckduckbot}

| 字段 | 值 |
| --- | --- |
| 名称 | DuckDuckBot |
| 类型 | 爬虫 |
| 运营方 | DuckDuckGo |
| 训练 | 否 |
| 其他用途 | DuckDuckGo 搜索 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

DuckDuckGo 说明，DuckDuckBot 用于改进其搜索结果，并遵守 robots.txt。AI 辅助回答另由 DuckAssistBot 负责。

#### 依据

- https://duckduckgo.com/duckduckgo-help-pages/results/duckduckbot

## ByteDance

### Bytespider {#bytespider}

| 字段 | 值 |
| --- | --- |
| 名称 | Bytespider |
| 类型 | 爬虫 |
| 运营方 | ByteDance |
| 训练 | 不明 |
| 其他用途 | 头条搜索的抓取、索引和检索 |
| 结论 | 可疑 |
| 遵守 robots.txt | 未说明 |
| 证据 | 厂商文档与社区记载不一致 |
| 核对日期 | 2026-12-29 |

#### 释义

头条搜索的官方页面把 Bytespider 描述为搜索引擎爬虫：抓取网页、建立索引、提供检索，并给出了核验方法。该页没有提到模型训练。社区名单则普遍把它标成训练数据采集，并有不遵守 robots.txt 的报告。本库因此把它放在可疑名单。官方页面提供了搜索场景下的抓取说明和 robots 匹配说明，后者未在“关于 Bytespider”一页中直接写出。

#### 依据

- https://zhanzhang.toutiao.com/docs/intro/26899
- https://github.com/ai-robots-txt/ai.robots.txt

## 百度

### Baiduspider {#baiduspider}

| 字段 | 值 |
| --- | --- |
| 名称 | Baiduspider |
| 类型 | 爬虫 |
| 运营方 | 百度 |
| 训练 | 否 |
| 其他用途 | 百度搜索 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

百度说明，Baiduspider 按 robots.txt 抓取并建立搜索索引。禁止它会使页面无法出现在百度搜索及百度提供的其他搜索结果中。当前说明没有把它写成模型训练爬虫。百度另有图片、视频等名称，本版不把它们列入训练禁止名单。

#### 依据

- https://www.baidu.com/search/robots_english.html
- https://help.baidu.com/question?class=0&id=3001&prod_id=99

## 华为

### PetalBot {#petalbot}

| 字段 | 值 |
| --- | --- |
| 名称 | PetalBot |
| 类型 | 爬虫 |
| 运营方 | 华为 |
| 训练 | 否 |
| 其他用途 | Petal 搜索，以及基于该搜索的华为助手和 AI Search |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

华为说明，PetalBot 抓取网页并建立索引，供 Petal 搜索使用，也为华为助手和 AI Search 提供内容。禁止它会使页面无法在 Petal 搜索及相关服务中被找到。当前说明没有把它写成模型训练爬虫。

#### 依据

- https://webmaster.petalsearch.com/site/petalbot

## Yandex

### YandexBot {#yandexbot}

| 字段 | 值 |
| --- | --- |
| 名称 | YandexBot |
| 类型 | 爬虫 |
| 运营方 | Yandex |
| 训练 | 否 |
| 其他用途 | Yandex 搜索索引 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

Yandex 把 YandexBot 列为主索引爬虫。搜索结果中的 AI 回答另由 YandexAdditionalBot 控制是否展示页面内容。

#### 依据

- https://yandex.com/support/webmaster/en/robot-workings/check-yandex-robots

### YandexAdditionalBot {#yandexadditionalbot}

| 字段 | 值 |
| --- | --- |
| 名称 | YandexAdditionalBot |
| 类型 | 控制标记 |
| 运营方 | Yandex |
| 训练 | 否 |
| 其他用途 | 控制已收录页面是否出现在 Search with Alice 的回答中 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

Yandex 说明，Search with Alice 根据已经收录的页面生成带有来源链接的回答。若不希望页面内容出现在这些回答中，可以禁止 YandexAdditionalBot 或 YandexAdditional。Yandex 同时说明，这个名称不发索引请求，只参与 robots.txt 的处理。它控制的是带引用的回答，不是训练开关。按本库目标，放行。

#### 依据

- https://yandex.ru/support/webmaster/en/alice
- https://yandex.com/support/webmaster/en/robot-workings/check-yandex-robots

### YandexAdditional {#yandexadditional}

| 字段 | 值 |
| --- | --- |
| 名称 | YandexAdditional |
| 类型 | 控制标记 |
| 运营方 | Yandex |
| 训练 | 否 |
| 其他用途 | 与 YandexAdditionalBot 相同 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

#### 释义

Yandex 说明，限制 Search with Alice 时，YandexAdditional 与 YandexAdditionalBot 都可以使用。它同样不发索引请求。

#### 依据

- https://yandex.ru/support/webmaster/en/alice
- https://yandex.com/support/webmaster/en/robot-workings/check-yandex-robots
