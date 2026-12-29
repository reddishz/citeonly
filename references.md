# 来源

后续更新时，先核对厂商或标准文本，再用社区名单发现新名字。社区名单只作为线索，不能单独把一个名称写成确认禁止。

核对日期：2026-12-29。

## 厂商与标准

| 来源 | 地址 | 用来核对 |
| --- | --- | --- |
| OpenAI 爬虫说明 | https://developers.openai.com/api/docs/bots | GPTBot、OAI-SearchBot、ChatGPT-User、OAI-AdsBot |
| Anthropic 爬虫说明 | https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler | ClaudeBot、Claude-User、Claude-SearchBot、训练偏好信号 |
| Google 常见爬虫 | https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers | Googlebot、GoogleOther、Google-CloudVertexBot、Google-Extended |
| Google-Extended | https://developers.google.com/crawling/docs/google-extended | 训练与非搜索场景的 grounding |
| Google 生成式 AI 控制 | https://developers.google.com/search/docs/fundamentals/gen-ai-controls | Google-Extended 与搜索中的生成式功能如何分开 |
| Google 用户触发的抓取 | https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers | Google-Agent、Google-GeminiNotebook、Google-NotebookLM |
| Google 共享训练控制公告 | https://developers.google.com/search/blog/2026/10/ai-training-control | `__usage_ai-training` 的计划支持时间 |
| Applebot | https://support.apple.com/en-us/119829 | Applebot、Applebot-Extended、nosnippet |
| Amazon 爬虫 | https://developer.amazon.com/docs/amazonbot/amazonbot | Amazonbot、Amzn-SearchBot、Amzn-User |
| Meta 爬虫 | https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers | Meta-ExternalAgent、Meta-WebIndexer、Meta-ExternalFetcher、Meta-ExternalAds、facebookexternalhit |
| Perplexity 爬虫 | https://docs.perplexity.ai/docs/resources/perplexity-crawlers | PerplexityBot、Perplexity-User |
| Mistral 爬虫 | https://docs.mistral.ai/robots | MistralAI-Training、MistralAI-Index、MistralAI-User |
| Kimi 爬虫 | https://www.kimi.ai/policies/kimi-crawlers | KimiBot、Kimi-SearchBot、Kimi-User |
| Common Crawl | https://commoncrawl.org/ccbot | CCBot |
| Ai2 爬虫说明 | https://allenai.org/crawler | AI2Bot |
| DuckAssistBot | https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot | 用于带来源的 AI 回答，并写明不训练模型 |
| DuckDuckBot | https://duckduckgo.com/duckduckgo-help-pages/results/duckduckbot | DuckDuckGo 搜索爬虫 |
| Bing 训练与 grounding 偏好 | https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/ | `__usage_ai-training`、页面级训练和 grounding、旧标签截止日期 |
| Bing 2023 年旧控制 | https://blogs.bing.com/webmaster/september-2023/Announcing-new-options-for-webmasters-to-control-usage-of-their-content-in-Bing-Chat | noarchive、nocache 的旧含义 |
| Bing 爬虫列表 | https://www.bing.com/webmasters/help/which-crawlers-does-bing-use-8c184ec0 | Bingbot |
| Yandex Search with Alice | https://yandex.ru/support/webmaster/en/alice | YandexAdditional、YandexAdditionalBot |
| Yandex 爬虫核对 | https://yandex.com/support/webmaster/en/robot-workings/check-yandex-robots | YandexBot、YandexAdditional 不发索引请求 |
| 百度 Baiduspider | https://www.baidu.com/search/robots_english.html | 百度搜索爬虫 |
| 头条搜索 Bytespider | https://zhanzhang.toutiao.com/docs/intro/26899 | Bytespider 的官方说明写的是搜索抓取 |
| PetalBot | https://webmaster.petalsearch.com/site/petalbot | 华为 Petal 搜索爬虫 |
| 训练偏好信号草案 | https://datatracker.ietf.org/doc/draft-kelley-aipref-training-preference-signal/ | `__usage_ai-training` 的写法，以及 `User-agent: *` 不匹配该标记 |

## 社区名单

这些来源适合用来发现新名字、对照遗漏，不适合单独作为禁止依据。

| 来源 | 地址 | 备注 |
| --- | --- | --- |
| ai.robots.txt | https://github.com/ai-robots-txt/ai.robots.txt | 持续更新，默认规则会排除多种 AI 相关爬虫，需要按用途重新判断 |
| AI Bots DB | https://github.com/ai-bots-db/ai-bots-db | 带用途标签，部分条目仍待厂商确认 |
| Known Agents | https://knownagents.com | 商业目录，分类较全 |
| botpolicy.org | https://botpolicy.org/crawlers/ | 收录标准较严，适合交叉核对 |

## 更新时看什么

1. 厂商是否新增、改名或停用了爬虫。
2. 训练、搜索、用户触发访问是否仍由不同名称分开控制。
3. `__usage_ai-training` 的支持范围和生效日期有没有变化。
4. Bing 在 2027-02-01 和 2027-03-01 前后，训练偏好是否仍按当前公告执行。
5. 社区名单里新出现的名字，先写入可疑名单，找到厂商说明后再改结论。
