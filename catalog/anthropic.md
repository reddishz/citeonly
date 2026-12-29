# Anthropic

Anthropic 当前文档列出三个名称：训练、用户访问、搜索。旧名称见本节后半。

## ClaudeBot {#claudebot}

| 字段 | 值 |
| --- | --- |
| 名称 | ClaudeBot |
| 类型 | 爬虫 |
| 运营方 | Anthropic |
| 训练 | 是 |
| 其他用途 | 无 |
| 结论 | 禁止 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Anthropic 说明，ClaudeBot 收集可能用于训练其生成式模型的网页内容。限制 ClaudeBot 后，站点此后的材料应被排除在其训练数据之外。搜索和用户提问时的访问分别由 Claude-SearchBot、Claude-User 负责。Anthropic 表示其爬虫遵守 robots.txt，并支持 Crawl-delay。

从 2026-10-30 起，Anthropic 也开始识别通用的训练偏好信号。若 robots.txt 点名了 ClaudeBot，则点名规则优先于该通用信号。

### 依据

- https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler

## Claude-SearchBot {#claude-searchbot}

| 字段 | 值 |
| --- | --- |
| 名称 | Claude-SearchBot |
| 类型 | 爬虫 |
| 运营方 | Anthropic |
| 训练 | 否 |
| 其他用途 | 改进 Claude 的搜索结果 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Claude-SearchBot 分析网页，用来提高搜索回答的相关性和准确性。Anthropic 说明，禁止它会阻止内容被编入搜索索引，从而降低站点在用户搜索结果中的可见度。当前页面没有把它写成训练爬虫。

### 依据

- https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler

## Claude-User {#claude-user}

| 字段 | 值 |
| --- | --- |
| 名称 | Claude-User |
| 类型 | 爬虫 |
| 运营方 | Anthropic |
| 训练 | 否 |
| 其他用途 | 用户提问时访问网站 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

用户向 Claude 提问时，Claude 可能用 Claude-User 访问网站。Anthropic 说明，禁止它会阻止系统在回应用户问题时取回站点内容。它与训练爬虫 ClaudeBot 分开控制。

### 依据

- https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler

## anthropic-ai {#anthropic-ai}

| 字段 | 值 |
| --- | --- |
| 名称 | anthropic-ai |
| 类型 | 爬虫 |
| 运营方 | Anthropic |
| 训练 | 不明 |
| 其他用途 | 旧标识 |
| 结论 | 可疑 |
| 遵守 robots.txt | 未说明 |
| 证据 | 社区记载 |
| 核对日期 | 2026-12-29 |

### 释义

社区名单把 anthropic-ai 记为 Anthropic 使用过的旧名称。2026-12-29 查阅的 Anthropic 爬虫说明只列出 ClaudeBot、Claude-User 和 Claude-SearchBot，没有再给出 anthropic-ai 的用途。是否禁止可以按个人情况决定；当前训练控制应以 ClaudeBot 为准。

### 依据

- https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- https://github.com/ai-robots-txt/ai.robots.txt

## Claude-Web {#claude-web}

| 字段 | 值 |
| --- | --- |
| 名称 | Claude-Web |
| 类型 | 爬虫 |
| 运营方 | Anthropic |
| 训练 | 不明 |
| 其他用途 | 旧标识 |
| 结论 | 可疑 |
| 遵守 robots.txt | 未说明 |
| 证据 | 社区记载 |
| 核对日期 | 2026-12-29 |

### 释义

社区名单把 Claude-Web 记为较早的网页访问名称。当前 Anthropic 文档使用 Claude-User 表示用户触发的访问。若日志里仍出现 Claude-Web，先按旧标识处理，不要用它代替现行的三个名称。

### 依据

- https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- https://github.com/ai-bots-db/ai-bots-db
