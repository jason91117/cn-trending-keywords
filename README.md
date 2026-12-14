# cn-trending-keywords

Keyword packs for monitoring Chinese trending lists (TrendRadar-compatible style),
organized by creator topic: AI video, short drama, city tourism, AI music.
中文热榜选题关键词包（TrendRadar 风格配置），按创作者选题方向整理：
AI 视频、短剧、城市文旅、AI 歌曲。

## What is this / 这是什么

A ready-to-use set of keyword groups for tools that scan Chinese hot lists
(Toutiao, Baidu, Bilibili, Weibo, Douyin, Zhihu, etc.) and filter by keyword,
so creators can spot topics without an AI API key — plain keyword matching.
一套可直接使用的关键词分组，配合扫描中文热榜（头条/百度/B站/微博/抖音/知乎等）
并按关键词过滤的工具使用，纯关键词匹配、无需 AI API Key，即可发现选题。

## Packs / 关键词包

| File | Topic / 方向 |
|---|---|
| `keywords/ai-video.txt` | AI video tools & models / AI 视频工具与模型 |
| `keywords/short-drama.txt` | Short drama & overseas drama apps / 短剧与出海短剧 |
| `keywords/city-tourism.txt` | City films & cultural tourism / 城市宣传片与文旅 |
| `keywords/ai-music.txt` | AI songs & covers / AI 歌曲与翻唱 |
| `config/frequency_words.txt` | Combined TrendRadar-style frequency words / 合并版 |

## Usage / 用法

Copy the pack you need into your hot-list monitor's keyword config, or use
`config/frequency_words.txt` as a starting point and prune to your niche.
把需要的关键词包复制到你的热榜监控工具配置中，或以
`config/frequency_words.txt` 为起点按自己的定位删减。

Tip: keep groups small and specific; broad single words flood the report.
建议每组保持小而准，过宽的单词会淹没报告。

## Contributing / 贡献

PRs welcome: add keywords with a one-line note on why they matter.
欢迎 PR：新增关键词请附一句说明其选题价值。

## License

MIT. See [LICENSE](LICENSE).
