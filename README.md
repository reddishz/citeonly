# citeonly

English | [中文](#中文)

## English

If you run a content site, you publish pages for people to find and read. Search crawlers and answer engines can still send a reader back: a result, a citation, a visit. Training crawlers use those same pages differently. They collect the text so a model can learn from it. The site is fetched, often more than once, and that visit does not return a reader or a citation.

citeonly is written for that situation. It keeps a list of crawlers and controls whose documented purpose is to gather content for training, so you can refuse that use. Crawlers that serve search, citation, link previews, and ordinary visits can keep fetching your pages.

The confirmed blocks are ready to use. A separate maybe list holds names that are unsettled, or whose block would also remove a form of citation. Whether to add those is up to you.

### Use it

Give this repository’s address to an AI assistant and ask it to read the lists and produce the `robots.txt` rules for your site. Ask it to include the confirmed blocks, and to add names from the maybe list only where you choose to.

To do it by hand, download these two files and append the rules you want to your existing `robots.txt`:

- [`robots/deny.txt`](robots/deny.txt) — confirmed training blocks
- [`robots/maybe.txt`](robots/maybe.txt) — optional blocks

Do not replace the rules your site already uses.

If you are unsure about a particular bot, look it up in the [catalog](catalog/). Each name has its own entry, with what it does and why it is blocked, left open, or placed on the maybe list. The three lists are in [`lists/`](lists/).

### Before you rely on the rules

`robots.txt` is a request, and it only works when the crawler chooses to follow it. A crawler can cache an older copy of the file, send a false User-Agent, or ignore the rules. User-triggered fetches may not follow `robots.txt` at all. The limits are written out in [`notes/robots.md`](notes/robots.md).

Before appending, check whether the existing `robots.txt` already names the same crawler with `Allow: /`. If it does, that `Allow` can win over a newly added `Disallow: /`. Change or remove the old `Allow` if you want the block to take effect.

Two names on the confirmed list do more than training. Amazon says `Amazonbot` may train its models and also uses it to improve products and services. Meta says `Meta-ExternalAgent` trains foundation models and also indexes content directly to improve products. Blocking either name refuses the documented training use, and it can also stop that other use. Search and citation for those companies use other names, which stay on the allow list. Details are in [`notes/mixed-use.md`](notes/mixed-use.md).

`__usage_ai-training` is a preference signal, and it is still an IETF personal draft. Anthropic says it recognizes the signal from 2026-10-30. Google and Microsoft have said they will support related controls in 2027. The confirmed list does not cover every vendor the same way. Google currently uses `Google-Extended` for training and for citation in the Gemini app; that name is on the maybe list, because blocking it also drops that citation. Bing has no separate training crawler. Microsoft says it will honor the training preference from 2027-02-01. Until then, appending only the confirmed rules does not cover Bing training. See [`catalog/signals.md`](catalog/signals.md).

This repository is licensed under [CC BY 4.0](LICENSE).

## 中文

如果你在做内容站点，页面是写给读者看的。搜索引擎或回答引擎来抓取时，这次访问仍可能把读者带回来：一条结果、一处引用、一次点开。训练爬虫对同样的内容另有用法。它们收集文字，供模型学习。网站被抓取，常常还不止一次，而这次访问不会带回读者，也不会留下引用。

citeonly 就是针对这种情况准备的。它维护一份名单，点名那些已有文档表明、用途是为模型训练收集内容的爬虫和控制标记，方便你拒绝这种用法。用于搜索、引用、链接预览和普通访问的爬虫，仍然可以抓取你的页面。

确认需要屏蔽的条目可以直接使用。另有一份 maybe 名单，收录尚未能定论的名称，以及屏蔽后会同时失去某种引用的名称。要不要加上，由你自己决定。

### 怎么用

把本仓库的地址交给 AI 助手，请它阅读名单，并为你的网站生成 `robots.txt` 规则。请它加入确认屏蔽的条目；maybe 名单里的名称，只在你选定之后再加入。

若要自己处理，下载下面两个文件，把需要的规则追加到现有的 `robots.txt`：

- [`robots/deny.txt`](robots/deny.txt)：确认屏蔽的训练用途条目
- [`robots/maybe.txt`](robots/maybe.txt)：可选屏蔽的条目

不要替换网站原有的规则。

如果对某个具体的 bot 有疑问，可以到 [catalog](catalog/) 里查看详情。每个名称都有单独的说明，写明它做什么，以及为何被屏蔽、放行，或放进 maybe 名单。三份名单见 [`lists/`](lists/)。

### 使用前先看这些限制

`robots.txt` 是一项请求，只有爬虫愿意遵守时才有效。爬虫可能继续使用缓存里的旧规则，可能伪造 User-Agent，也可能根本不理这些规则。由用户当场发起的抓取，还可能不按 `robots.txt` 执行。具体限制见 [`notes/robots.md`](notes/robots.md)。

追加之前，先看现有的 `robots.txt` 有没有给同一个爬虫写过 `Allow: /`。如果有，这条 `Allow` 可能压过新加上的 `Disallow: /`。要让禁止生效，需要改掉或删掉原来的那条 `Allow`。

确认禁止名单里有两个名称不只用于训练。Amazon 写明 `Amazonbot` 可能用于训练其模型，也用于改进产品和服务。Meta 写明 `Meta-ExternalAgent` 用于训练基础模型，也用于直接索引内容以改进产品。禁止这两个名称，是为了拒绝已经写明的训练用途，同时也可能挡掉这层其他用途。这两家的搜索和引用使用另外的名称，仍在放行名单里。细节见 [`notes/mixed-use.md`](notes/mixed-use.md)。

`__usage_ai-training` 是一条用途声明，目前仍是 IETF 个人草案。Anthropic 表示从 2026-10-30 起识别它。Google 和 Microsoft 表示将在 2027 年支持相关控制。确认禁止名单并没有用同一种方式覆盖每一家。Google 目前用 `Google-Extended` 控制训练和 Gemini 应用内的引用；这个名称在 maybe 名单里，因为禁止它也会失去这类引用。Bing 没有单独的训练爬虫。Microsoft 表示从 2027-02-01 起执行这项训练偏好。在那之前，只追加确认禁止规则，覆盖不了 Bing 的训练用途。见 [`catalog/signals.md`](catalog/signals.md)。

本仓库按 [CC BY 4.0](LICENSE) 许可使用。
