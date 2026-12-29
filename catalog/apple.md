# Apple

Applebot 负责搜索抓取。是否把这些内容用于训练 Apple 的基础模型，由 Applebot-Extended 控制。

## Applebot {#applebot}

| 字段 | 值 |
| --- | --- |
| 名称 | Applebot |
| 类型 | 爬虫 |
| 运营方 | Apple |
| 训练 | 否 |
| 其他用途 | Spotlight、Siri、Safari 等搜索体验 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Apple 说明，Applebot 抓取的数据用于 Spotlight、Siri 和 Safari 等体验中的搜索。同一批数据也可能用于训练 Apple 的基础模型，但这一用途由 Applebot-Extended 单独决定。禁止 Applebot 会使内容难以出现在这些 Apple 搜索体验中。

Apple 还说明：如果 robots.txt 没有提到 Applebot，但提到了 Googlebot，Apple 的爬虫会跟随 Googlebot 的规则。

页面若被生成式回答用作补充材料，退出方式是 nosnippet，不是禁止 Applebot。

### 依据

- https://support.apple.com/en-us/119829

## Applebot-Extended {#applebot-extended}

| 字段 | 值 |
| --- | --- |
| 名称 | Applebot-Extended |
| 类型 | 控制标记 |
| 运营方 | Apple |
| 训练 | 是 |
| 其他用途 | 无 |
| 结论 | 禁止 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Applebot-Extended 不抓取网页。它只决定 Applebot 已经抓到的数据，能否用于训练 Apple 的通用基础模型，这些模型服务于 Apple Intelligence 等生成式功能。禁止它之后，页面仍可被 Applebot 抓取，并继续出现在 Spotlight、Siri 和 Safari 中。Apple 写明，搜索排序不考虑 Applebot-Extended 的规则。

### 依据

- https://support.apple.com/en-us/119829
