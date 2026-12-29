# 混合用途

有些名称同时牵涉训练和引用，或者官方说明与社区记载不一致。它们放在可疑名单里，由使用者决定是否禁止。

## Google-Extended

Google 说明，禁止 `Google-Extended` 会同时限制基础模型训练，以及 Gemini 应用等非搜索产品在回答时引用页面。Google 搜索，以及搜索里的 AI Overviews、AI Mode，不受这个标记影响。

若优先拒绝训练，并接受失去 Gemini 应用内的引用，可以把 `robots/maybe.txt` 里的这一组追加进去。若更希望保留 Gemini 应用内的引用，就不要追加。

## Meta-ExternalAgent

Meta 写明，这个爬虫用于训练基础模型，或直接索引内容以改进产品。引用和链接由 `Meta-WebIndexer` 负责。禁止 `Meta-ExternalAgent` 能拒绝已写明的训练用途，也可能影响 Meta 所说的产品内直接索引。本库因此把它放在确认禁止，并在释义里写明这层连带影响。

## Amazonbot

Amazon 写明，`Amazonbot` 用于改进产品，并且可能用于训练 Amazon 的 AI 模型。`Amzn-SearchBot` 和 `Amzn-User` 则写明不用于生成式模型训练。本库禁止 `Amazonbot`，放行后两个名称。禁止 `Amazonbot` 的影响按 Amazon 的原文理解：它不只服务于训练。

## Bytespider

头条搜索的官方页面把 `Bytespider` 描述为搜索引擎爬虫，说明抓取、建索引和提供检索，没有提到模型训练。社区名单普遍把它标成训练数据采集，并有不遵守 robots.txt 的报告。本库将它列为可疑。

## 其他需要单独看的名称

- `FacebookBot`：旧文档称用于语音识别相关的语言模型，当前 Meta 爬虫页已不再列出它。
- `Ai2Bot-Dolma`：Ai2 的官方页面只说明了 `AI2Bot`。
- `anthropic-ai`、`Claude-Web`、`Google-NotebookLM`：旧名称，当前文档已改用新的标识。
- 只出现在社区名单里的名称：见 [catalog/unconfirmed.md](../catalog/unconfirmed.md)。
