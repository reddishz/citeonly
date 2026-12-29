# 可以放行

这些名称的文档用途是搜索、引用、用户触发的访问，或其他与训练无关的访问。不要为了“明确放行”而给它们单独写 `Allow: /`，让它们继续遵守站点原有规则。

## 搜索

- [Googlebot](../catalog/google.md#googlebot)
- [Bingbot](../catalog/microsoft.md#bingbot)
- [Applebot](../catalog/apple.md#applebot)
- [Baiduspider](../catalog/others.md#baiduspider)
- [DuckDuckBot](../catalog/others.md#duckduckbot)
- [PetalBot](../catalog/others.md#petalbot)
- [YandexBot](../catalog/others.md#yandexbot)

## 搜索与引用

- [OAI-SearchBot](../catalog/openai.md#oai-searchbot)
- [Claude-SearchBot](../catalog/anthropic.md#claude-searchbot)
- [PerplexityBot](../catalog/others.md#perplexitybot)
- [MistralAI-Index](../catalog/others.md#mistralai-index)
- [Kimi-SearchBot](../catalog/others.md#kimi-searchbot)
- [Amzn-SearchBot](../catalog/amazon.md#amzn-searchbot)
- [Meta-WebIndexer](../catalog/meta.md#meta-webindexer)
- [DuckAssistBot](../catalog/others.md#duckassistbot)
- [YandexAdditionalBot](../catalog/others.md#yandexadditionalbot)
- [YandexAdditional](../catalog/others.md#yandexadditional)

## 用户触发的访问

- [ChatGPT-User](../catalog/openai.md#chatgpt-user)
- [Claude-User](../catalog/anthropic.md#claude-user)
- [Perplexity-User](../catalog/others.md#perplexity-user)
- [MistralAI-User](../catalog/others.md#mistralai-user)
- [Kimi-User](../catalog/others.md#kimi-user)
- [Amzn-User](../catalog/amazon.md#amzn-user)
- [Meta-ExternalFetcher](../catalog/meta.md#meta-externalfetcher)
- [Google-Agent](../catalog/google.md#google-agent)
- [Google-GeminiNotebook](../catalog/google.md#google-gemininotebook)
- [Google-NotebookLM](../catalog/google.md#google-notebooklm)

## 其他

- [OAI-AdsBot](../catalog/openai.md#oai-adsbot)：广告落地页检查
- [Meta-ExternalAds](../catalog/meta.md#meta-externalads)：广告和业务产品
- [facebookexternalhit](../catalog/meta.md#facebookexternalhit)：链接预览
- [Google-CloudVertexBot](../catalog/google.md#google-cloudvertexbot)：站长请求的 Vertex AI 抓取
