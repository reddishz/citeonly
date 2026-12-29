# robots.txt 的限制

`robots/deny.txt` 和 `robots/maybe.txt` 是追加用的片段。把它们接到站点现有的 `robots.txt` 后面。

追加之前，先看现有文件里有没有给同一个名称写过 `Allow: /`。按 RFC 9309，同名的多组规则会合并；如果 `Allow` 和 `Disallow` 指向同样具体的路径，爬虫应采用 `Allow`。这时只追加 `Disallow: /`，原来的允许仍然有效。要禁止这个名称，需要改掉或删掉那条已有的 `Allow`。

## 不要给放行名称单独建组

按 robots.txt 的匹配规则，爬虫只遵守点名自己的那一组，不再继承 `User-agent: *`。如果为了“明确放行”而给 `Googlebot` 或 `OAI-SearchBot` 写一组 `Allow: /`，原来写在 `*` 组里的后台路径限制会对这些爬虫失效。

放行的意思是不把它们写入禁止片段。公开页面继续由现有规则处理。

## 用户触发的访问

`ChatGPT-User`、`Perplexity-User`、`Google-Agent`、`Meta-ExternalFetcher` 等访问，是因为用户提出了请求。多家厂商写明，这类访问可能不按 robots.txt 执行。把它们留在放行名单，是因为它们服务于当场的阅读和引用。若要在服务器上拦截，需要另做访问控制。

## 名称可以伪造

日志里的 User-Agent 不能单独证明请求来自该厂商。需要核对时，使用各厂商公布的 IP 列表、反向 DNS，或页面上给出的核验方法。来源见 [references.md](../references.md)。

## 生效时间

多家厂商会缓存 robots.txt。OpenAI、Amazon、Meta、Perplexity 等说明，规则变化可能要经过一段时间才反映到抓取行为上。Amazon 还写明缓存最长可达 30 天。

## Apple 的跟随规则

Apple 说明：如果 robots.txt 没有点名 `Applebot`，但点名了 `Googlebot`，Applebot 会跟随 Googlebot 的规则。给 Googlebot 单独建组时，需要同时考虑这一点。

## 控制标记

`Google-Extended`、`Applebot-Extended` 和 `__usage_ai-training` 可以写进 robots.txt。它们约束的是内容用途。`__usage_ai-training` 必须单独成组，不能指望 `User-agent: *` 覆盖它。
