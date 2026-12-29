# Google

Google 用同一套抓取体系服务搜索和其他产品。训练以及 Gemini 应用等非搜索场景中的引用，由 `Google-Extended` 控制。搜索中的生成式功能另有 Search Console 设置。

## Googlebot {#googlebot}

| 字段 | 值 |
| --- | --- |
| 名称 | Googlebot |
| 类型 | 爬虫 |
| 运营方 | Google |
| 训练 | 否 |
| 其他用途 | Google 搜索及依赖该索引的功能 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Googlebot 是 Google 搜索的主要爬虫。针对它的抓取偏好会影响 Google 搜索，包括其中的搜索功能。内容是否用于基础模型训练，以及是否用于 Gemini 应用等非搜索产品的回答，由 Google-Extended 另行控制。按本库的目标，放行 Googlebot。

Googlebot-Image、Googlebot-Video、Googlebot-News 是同一搜索体系下的相关标记，本版不把它们列入训练禁止名单。

### 依据

- https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers

## Google-Extended {#google-extended}

| 字段 | 值 |
| --- | --- |
| 名称 | Google-Extended |
| 类型 | 控制标记 |
| 运营方 | Google |
| 训练 | 是 |
| 其他用途 | Gemini 应用等非搜索产品的 grounding |
| 结论 | 可疑 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Google-Extended 没有单独的 HTTP User-Agent。Googlebot、GoogleOther 或其他相关爬虫抓取页面时，会记录该页面的 Google-Extended 状态。禁止它会限制这些内容用于训练面向公众的生成式模型，也会限制这些内容在 Gemini 应用等非搜索产品中被用来生成带引用的回答。

Google 写明，这一标记不影响站点是否被收入 Google 搜索，也不作为搜索排序信号。搜索中的 AI Overviews、AI Mode 由 Search Console 的单独设置控制。Google 还列出若干不受该标记约束的用途，例如安全防护、翻译和转录。

因为禁止它会同时失去 Gemini 应用内的引用，本库把它放在可疑名单，由使用者决定是否追加到 robots.txt。

### 依据

- https://developers.google.com/crawling/docs/google-extended
- https://developers.google.com/search/docs/fundamentals/gen-ai-controls

## GoogleOther {#googleother}

| 字段 | 值 |
| --- | --- |
| 名称 | GoogleOther |
| 类型 | 爬虫 |
| 运营方 | Google |
| 训练 | 不明 |
| 其他用途 | 各产品团队的通用抓取，例如内部研发 |
| 结论 | 可疑 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Google 说明，针对 GoogleOther 的抓取偏好不影响某个具体产品。它可能被不同产品团队用来抓取公开页面，例如一次性的内部研发抓取。Google-Extended 的说明写到，GoogleOther 抓取页面时也会记录 Google-Extended 状态。是否禁止 GoogleOther，取决于是否还要拒绝这类非搜索抓取本身。

### 依据

- https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers
- https://developers.google.com/crawling/docs/google-extended

## GoogleOther-Image {#googleother-image}

| 字段 | 值 |
| --- | --- |
| 名称 | GoogleOther-Image |
| 类型 | 爬虫 |
| 运营方 | Google |
| 训练 | 不明 |
| 其他用途 | 与 GoogleOther 相同，面向图片地址 |
| 结论 | 可疑 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

GoogleOther-Image 是 GoogleOther 面向公开图片地址的版本。针对它的规则不影响某个具体产品。处理方式与 GoogleOther 相同。

### 依据

- https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers

## GoogleOther-Video {#googleother-video}

| 字段 | 值 |
| --- | --- |
| 名称 | GoogleOther-Video |
| 类型 | 爬虫 |
| 运营方 | Google |
| 训练 | 不明 |
| 其他用途 | 与 GoogleOther 相同，面向视频地址 |
| 结论 | 可疑 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

GoogleOther-Video 是 GoogleOther 面向公开视频地址的版本。针对它的规则不影响某个具体产品。处理方式与 GoogleOther 相同。

### 依据

- https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers

## Google-CloudVertexBot {#google-cloudvertexbot}

| 字段 | 值 |
| --- | --- |
| 名称 | Google-CloudVertexBot |
| 类型 | 爬虫 |
| 运营方 | Google |
| 训练 | 否 |
| 其他用途 | 站长要求的 Vertex AI Agent 抓取 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Google 说明，针对 Google-CloudVertexBot 的规则影响站长为构建 Vertex AI Agent 而请求的抓取，不影响 Google 搜索。它不是面向公众的训练爬虫。

### 依据

- https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers

## Google-Agent {#google-agent}

| 字段 | 值 |
| --- | --- |
| 名称 | Google-Agent |
| 类型 | 爬虫 |
| 运营方 | Google |
| 训练 | 否 |
| 其他用途 | 用户要求下的浏览和操作 |
| 结论 | 放行 |
| 遵守 robots.txt | 可能不适用 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Google-Agent 由托管在 Google 基础设施上的代理使用，在用户要求下浏览网页并执行操作。Google 把这类用户触发的抓取单独列出，并说明它们通常忽略 robots.txt。

### 依据

- https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers

## Google-GeminiNotebook {#google-gemininotebook}

| 字段 | 值 |
| --- | --- |
| 名称 | Google-GeminiNotebook |
| 类型 | 爬虫 |
| 运营方 | Google |
| 训练 | 否 |
| 其他用途 | 用户加入 Gemini Notebook 的来源页面 |
| 结论 | 放行 |
| 遵守 robots.txt | 可能不适用 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

当用户把某个网址作为 Gemini Notebook 项目的来源时，该抓取器请求这个网址。它属于用户触发的访问。

### 依据

- https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers

## Google-NotebookLM {#google-notebooklm}

| 字段 | 值 |
| --- | --- |
| 名称 | Google-NotebookLM |
| 类型 | 爬虫 |
| 运营方 | Google |
| 训练 | 否 |
| 其他用途 | 旧名称，2026 年 8 月前用于 NotebookLM |
| 结论 | 放行 |
| 遵守 robots.txt | 可能不适用 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Google 写明，Google-NotebookLM 是 Gemini Notebook 抓取器在 2026 年 8 月之前使用的名称，此后由 Google-GeminiNotebook 接替。它同样属于用户指定来源后的访问。

### 依据

- https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers
