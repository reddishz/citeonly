# Microsoft

Bing 没有单独的训练爬虫名称。Bingbot 负责搜索抓取。训练偏好通过 `__usage_ai-training` 或页面设置表达，说明见 [signals.md](signals.md)。

## Bingbot {#bingbot}

| 字段 | 值 |
| --- | --- |
| 名称 | Bingbot |
| 类型 | 爬虫 |
| 运营方 | Microsoft |
| 训练 | 否 |
| 其他用途 | Bing 搜索索引 |
| 结论 | 放行 |
| 遵守 robots.txt | 是 |
| 证据 | 厂商文档 |
| 核对日期 | 2026-12-29 |

### 释义

Microsoft 把 Bingbot 描述为 Bing 的标准爬虫，承担大部分日常抓取。禁止 Bingbot 会影响 Bing 搜索收录。内容是否用于训练生成式模型，由单独的训练偏好控制；Microsoft 写明，这些偏好不改变站点进入传统 Bing 搜索结果的资格。

Microsoft 曾用 noarchive、nocache 表达训练和回答相关的选择。新的训练偏好从 2027-02-01 起随抓取生效，2027-03-01 之后旧标签不再作为训练或 grounding 偏好。细节见 [notes/controls.md](../notes/controls.md)。

### 依据

- https://www.bing.com/webmasters/help/which-crawlers-does-bing-use-8c184ec0
- https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/
