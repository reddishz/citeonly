# OpenAI

OpenAI 把训练、搜索、用户触发访问和广告检查分成不同名称。禁止训练时，只处理 `GPTBot`。

## GPTBot {#gptbot}

| 字段 | 值 |
| --- | --- |
| 名称 | GPTBot |
| 类型 | 爬虫 |
| 运营方 | OpenAI |
| 训练 | 是 |
| 其他用途 | 无 |
| 结论 | 禁止 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

OpenAI 说明，GPTBot 抓取的内容可能用于训练其生成式基础模型。禁止 GPTBot，表示这些内容不应进入这类训练。ChatGPT 搜索由 OAI-SearchBot 负责，用户当场打开页面由 ChatGPT-User 负责。

OpenAI 还说明：如果站点同时允许 GPTBot 和 OAI-SearchBot，一次抓取的结果可能被用于两种目的。只禁止 GPTBot 时，应同时确认 OAI-SearchBot 仍被允许。

### 依据

- https://developers.openai.com/api/docs/bots

## OAI-SearchBot {#oai-searchbot}

| 字段 | 值 |
| --- | --- |
| 名称 | OAI-SearchBot |
| 类型 | 爬虫 |
| 运营方 | OpenAI |
| 训练 | 否 |
| 其他用途 | ChatGPT 搜索 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

OAI-SearchBot 用于让网站出现在 ChatGPT 的搜索结果中。OpenAI 说明，退出这个爬虫后，站点不会出现在 ChatGPT 搜索回答里，但仍可能以导航链接的形式出现。它和 GPTBot 的设置相互独立。按“可搜索、可引用、不训练”的目标，放行 OAI-SearchBot。

### 依据

- https://developers.openai.com/api/docs/bots

## ChatGPT-User {#chatgpt-user}

| 字段 | 值 |
| --- | --- |
| 名称 | ChatGPT-User |
| 类型 | 爬虫 |
| 运营方 | OpenAI |
| 训练 | 否 |
| 其他用途 | 用户触发的页面访问 |
| 结论 | 放行 |
| 遵守 robots.txt | 可能不适用 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

当用户在 ChatGPT 或自定义 GPT 中提出需要打开网页的问题时，OpenAI 可能用 ChatGPT-User 访问该页面。它不做自动的全网抓取，也不决定页面是否出现在搜索中。OpenAI 说明，因为访问由用户发起，robots.txt 规则可能不适用。训练和搜索应分别通过 GPTBot、OAI-SearchBot 控制。

### 依据

- https://developers.openai.com/api/docs/bots

## OAI-AdsBot {#oai-adsbot}

| 字段 | 值 |
| --- | --- |
| 名称 | OAI-AdsBot |
| 类型 | 爬虫 |
| 运营方 | OpenAI |
| 训练 | 否 |
| 其他用途 | 检查提交到 ChatGPT 的广告落地页 |
| 结论 | 放行 |
| 遵守 robots.txt | 未说明 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

OAI-AdsBot 只访问作为广告提交的页面，用于检查落地页是否符合政策，并判断广告何时适合展示。OpenAI 写明，它收集的数据不用于训练生成式基础模型。

### 依据

- https://developers.openai.com/api/docs/bots
