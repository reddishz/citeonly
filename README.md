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
