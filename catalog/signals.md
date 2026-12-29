# 用途声明

这里收录不属于单一爬虫、但会决定内容能否用于训练的名称。

## __usage_ai-training {#usage-ai-training}

| 字段 | 值 |
| --- | --- |
| 名称 | __usage_ai-training |
| 类型 | 用途声明 |
| 运营方 | 多家，规则来自公开草案 |
| 训练 | 是 |
| 其他用途 | 无 |
| 结论 | 禁止 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

`__usage_ai-training` 写在 robots.txt 的 `User-agent` 行上，用来按路径表达是否允许把内容用于训练生成式模型。它不是一个会自己来抓取的爬虫。草案说明，`User-agent: *` 不能匹配这个名称，必须单独写一组；没有这一组时，视为没有表达训练偏好。

它和各厂商自己的训练名称可以同时存在。点名某个训练爬虫的规则，仍按该厂商自己的说明处理。例如 Anthropic 表示，点名 ClaudeBot 的规则优先于这一通用信号。

支持进度并不一致。Anthropic 表示从 2026-10-30 起开始识别。Microsoft 表示从 2027-02-01 起在抓取时执行。Google 表示计划在 2027 年初支持，在那之前 Google 侧仍以 Google-Extended 为准。该文本目前是 IETF 个人草案。

把它写入确认禁止的 robots 片段，是为了向已经宣布支持的一方表达拒绝训练。在各家全部生效之前，仍需保留厂商自己的训练名称。

### 依据

- https://datatracker.ietf.org/doc/draft-kelley-aipref-training-preference-signal/
- https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/
- https://developers.google.com/crawling/docs/google-extended
