# 控制信号

有些名字不会作为独立请求出现在访问日志里。它们写在 robots.txt、页面或响应头里，用来声明内容可以怎么用。

## 控制标记

`Google-Extended` 和 `Applebot-Extended` 都是 robots.txt 里的控制标记。实际抓取分别由 Google 的现有爬虫和 Applebot 完成。日志里应查找执行抓取的爬虫，而不是这两个标记本身。

`YandexAdditional` 和 `YandexAdditionalBot` 也由 Yandex 用来读取 robots.txt。Yandex 说明它们不发索引请求，作用是限制已收录页面是否出现在 Search with Alice 的回答里。

## 用途声明

`__usage_ai-training` 是写在 `User-agent` 行上的用途声明，用来表达是否允许把内容用于训练生成式模型。草案规定它不改变抓取规则，并且 `User-agent: *` 不能匹配这个名称，必须单独写一组。

截至 2026-12-29：

- Anthropic 表示从 2026-10-30 起开始识别该信号，并说明点名 `ClaudeBot` 的规则优先于这一通用声明。
- Microsoft 表示从 2027-02-01 起，在抓取页面时执行该训练偏好。页面级设置可以覆盖 robots.txt。
- Google 表示计划在 2027 年初支持；在此之前，针对 Google 的训练和 Gemini 应用内引用仍由 `Google-Extended` 控制。
- 该文本仍是 IETF 个人草案，还不是正式标准。

因此，`robots/deny.txt` 同时保留各厂商自己的训练名称和 `__usage_ai-training`。

## 不走 robots.txt 爬虫名的控制

- Google 搜索中的生成式功能，例如 AI Overviews 和 AI Mode，由 Search Console 里的设置控制，不受 `Google-Extended` 影响。
- Apple 的生成式回答若使用页面内容，退出方式是 `nosnippet`。`Applebot-Extended` 只控制基础模型训练。
- Microsoft 的 grounding 只能按页面设置。训练可以写在 robots.txt 的 `__usage_ai-training` 组，也可以写在页面上。
- 2023 年起，Bing 曾把 `noarchive` 和 `nocache` 用作训练和回答相关的控制。Microsoft 表示 2027-03-01 之后不再把这两个标签当作训练或 grounding 偏好。仍在使用旧标签的站点，需要在此之前改用新的偏好设置。

这些页面级做法不写入 `robots/deny.txt`。
