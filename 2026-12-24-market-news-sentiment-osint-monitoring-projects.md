# 2026 市场消息、舆论监控、多模态情绪 NLP 与开源情报（OSINT）高 Star 开源项目全景调研报告（`> 500` ⭐ 精选）

> **调研日期**：2026-12-24
> **数据来源**：GitHub REST Search API 三轮实时检索 + 全链路情报工程体系核验（所有 Star / Fork / 协议 / 最近更新日期均为 **2026-12-24 当日实时核验值**）
> **收录门槛与去重规模**：严格执行 **`Star > 500`**（本期最低 **`503 ⭐`**，最高 **`223,497 ⭐`**），并与本仓前四篇报告（累计 **614 个**已收录项目，包括此前已收录的 `worldmonitor`、`TrendRadar`、`RSSHub`、`MiroFish`、`BettaFish`、`NewsNow`、`last30days-skill`、`FinnewsHunter`、`opennews-mcp`、`finBERT`、`vaderSentiment` 等）**100% 严格去重**，本次新增精选 **101 个**专注市场消息采集、网页变更监控、社媒/音视频实时监听、地缘 OSINT、情绪 NLP 去重聚类与防风暴告警推送的高星开源工程（五篇报告累计去重覆盖 **715 个**标杆项目）。
> **合规与风险前置提醒**：部分曾经高星的单一社媒直爬项目（如 `NanmiCoder/MediaCrawler`，71,791 ⭐）已于近期因合规原因**永久停止维护并彻底清空历史源码**，本报告已将其剔除出推荐表，重点聚焦**合法公开信源、官方协议、RSS/WebChange、合规元搜索、开放社交 Firehose 与自托管 NLP/告警基建**。

---

## 目录

- [一、全景概览与工业级市场消息舆论监控端到端流水线](#一全景概览与工业级市场消息舆论监控端到端流水线)
  - [1.1 本期跨赛道 Top 25 高 Star 速览榜](#11-本期跨赛道-top-25-高-star-速览榜)
  - [1.2 七层工业级「市场消息与舆论监控」端到端工程架构图](#12-七层工业级市场消息与舆论监控端到端工程架构图)
  - [1.3 2026 市场消息与舆论监控工程六大核心演进规律](#13-2026-市场消息与舆论监控工程六大核心演进规律)
- [二、7 大实战赛道深度盘点（101 个新增 `> 500` ⭐ 项目）](#二7-大实战赛道深度盘点101-个新增--500--项目)
  - [赛道 1：全球市场/地缘情报看板、金融舆情监控与 AI 热点追踪系统（13 个）](#赛道-1全球市场地缘情报看板金融舆情监控与-ai-热点追踪系统)
  - [赛道 2：RSS/信息流聚合引擎、自动化事件编排与个人情报阅读底座（16 个）](#赛道-2rss信息流聚合引擎自动化事件编排与个人情报阅读底座)
  - [赛道 3：网页变化监控、全网高并发采集、AI 浏览器与新闻正文高保真抽取（19 个）](#赛道-3网页变化监控全网高并发采集ai-浏览器与新闻正文高保真抽取)
  - [赛道 4：社交媒体实时监听（Telegram/X/Reddit/Bluesky）与发布会/电话会音视频转写（12 个）](#赛道-4社交媒体实时监听telegramxredditbluesky与发布会电话会音视频转写)
  - [赛道 5：地缘政治/企业制裁/实体关联图谱与物理世界另类情报（OSINT）（6 个）](#赛道-5地缘政治企业制裁实体关联图谱与物理世界另类情报osint)
  - [赛道 6：多语种舆情 NLP、方面级情感（ABSA）、零样本实体抽取、热点聚类、去重与翻译（19 个）](#赛道-6多语种舆情-nlp方面级情感absa零样本实体抽取热点聚类去重与翻译)
  - [赛道 7：毫秒级海量快讯检索、告警降噪路由与多渠道即时推送基建（16 个）](#赛道-7毫秒级海量快讯检索告警降噪路由与多渠道即时推送基建)
- [三、关键情报工程组件横向选型矩阵](#三关键情报工程组件横向选型矩阵)
  - [3.1 新闻/公告采集与正文去噪提取工具对比](#31-新闻公告采集与正文去噪提取工具对比)
  - [3.2 金融舆情去重、实体识别与定向情感分析（ABSA）流水线选型](#32-金融舆情去重实体识别与定向情感分析absa流水线选型)
  - [3.3 毫秒级快讯历史检索与告警防风暴路由对比](#33-毫秒级快讯历史检索与告警防风暴路由对比)
- [四、高价值源码精读清单与舆情工程五大避坑红线](#四高价值源码精读清单与舆情工程五大避坑红线)
- [五、面向自研量化消息监控系统的 6 项直接增量升级方案](#五面向自研量化消息监控系统的-6-项直接增量升级方案)

---

## 一、全景概览与工业级市场消息舆论监控端到端流水线

### 1.1 本期跨赛道 Top 25 高 Star 速览榜

| 排名 | 项目 | Star | Fork | 主语言 | 协议 | 最近更新 | 核心定位 | 一句话情报价值 |
| ---: | --- | ---: | ---: | --- | --- | --- | --- | --- |
| 1 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 223,497 | 11,653 | TypeScript | AGPL-3.0 | 2026-12-23 | LLM 级全网转 Markdown | AI 时代网页抓取与结构化提取现象级标杆（AGPL-3.0） |
| 2 | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 217,849 | 19,321 | Python | Unlicense | 2026-12-22 | 全球发布会/财报音视频采集 | 全网音视频与直播流提取工具绝对标准（Unlicense） |
| 3 | [n8n-io/n8n](https://github.com/n8n-io/n8n) | 215,180 | 61,970 | TypeScript | 自定义 | 2026-12-24 | 可视化情报自动化编排 | 多源市场消息采集 → LLM 实体情感打分 → 阈值过滤 → 多通道推送的可视化工作流编排金标准，内置 400+ 节点与原生 AI Agent 编排，零代码搭建 7×24 情报流水线 |
| 4 | [browser-use/browser-use](https://github.com/browser-use/browser-use) | 124,225 | 13,953 | Python | MIT | 2026-12-21 | AI Agent 隐身浏览器底座 | 高通过率 AI Agent 自动化浏览器基础设施（MIT），让大模型自主浏览复杂交互式公告网、央行统计门户与互动问答平台提取一手信息 |
| 5 | [openai/whisper](https://github.com/openai/whisper) | 115,409 | 13,998 | Python | MIT | 2026-08-31 | 多语种语音转文字基石 | OpenAI 开源多语种端到端语音识别（ASR）金标准（MIT），高精度覆盖中/英/日/欧/俄/阿等近百种语言，彻底解锁非文本音频舆情源 |
| 6 | [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) | 110,402 | 11,661 | Python | BSD-3-Clause | 2026-12-23 | 新一代自适应抗反爬框架 | 2026 年极高热度的 Python 自适应爬虫框架（BSD-3-Clause） |
| 7 | [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | 95,879 | 8,987 | JavaScript | MIT | 2026-12-24 | 信源与采集探针健康看板 | 最受欢迎的自托管服务与接口存活监控面板（MIT），实时监测 100+ 财经信源 RSS/API、代理节点与行情网关的可用率、响应延迟与断流告警 |
| 8 | [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | 89,361 | 9,372 | Python | Apache-2.0 | 2026-12-23 | 开源 AI 爬虫与提取引擎 | 专为 LLM 与情报管道打造的 Apache-2.0 开源异步爬虫引擎 |
| 9 | [elastic/elasticsearch](https://github.com/elastic/elasticsearch) | 79,554 | 26,126 | Java | 自定义 | 2026-12-24 | 分布式海量新闻检索引擎 | 分布式全文搜索、倒排索引与聚合分析绝对标杆，支持亿级历史新闻/公告毫秒级检索、词频突增（Significant Terms）检测与时间桶聚合统计 |
| 10 | [scrapy/scrapy](https://github.com/scrapy/scrapy) | 66,000 | 12,242 | Python | BSD-3-Clause | 2026-12-22 | 工业级 Python 分布式爬虫 | Python 异步爬虫与数据抽取框架绝对标准（BSD-3-Clause） |
| 11 | [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | 60,307 | 2,828 | Rust | 自定义 | 2026-12-23 | Rust 毫秒级容错快讯搜索 | Rust 编写的超快即时搜索与混合语义检索引擎：单二进制低运维、中文分词友好、拼写容错与 <50ms 响应，极适合为自研量化终端提供全站快讯与公告秒搜 |
| 12 | [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,413 | 6,445 | C++ | MIT | 2026-12-11 | C++ CPU/端侧极速 ASR | 纯 C/C++ 零依赖 Whisper 推理引擎（MIT），无独立 GPU 的普通单机或 Mac 也能极速实时转写央行发布会与业绩电话会音频流 |
| 13 | [huginn/huginn](https://github.com/huginn/huginn) | 50,882 | 4,403 | Ruby | MIT | 2026-12-23 | 自主事件监听代理鼻祖 | 开源「自托管 IFTTT / 情报代理集群」鼻祖（MIT） |
| 14 | [searxng/searxng](https://github.com/searxng/searxng) | 40,794 | 3,723 | Python | AGPL-3.0 | 2026-12-23 | 自托管 70+ 引擎元搜索 | 开源隐私保护元搜索引擎（AGPL-3.0），单接口并行聚合 Google/Bing/DuckDuckGo/新闻/学术等 70+ 搜索引擎结果，是替代昂贵商业搜索 API 为量化 Agent 联网搜新闻的神器 |
| 15 | [RSSNext/Folo](https://github.com/RSSNext/Folo) | 39,551 | 2,171 | TypeScript | AGPL-3.0 | 2026-12-21 | 新一代 AI 信息流终端 | 现象级开源 AI RSS/信息流聚合终端（原 Follow）（AGPL-3.0） |
| 16 | [glanceapp/glance](https://github.com/glanceapp/glance) | 38,775 | 1,578 | Go | AGPL-3.0 | 2026-12-23 | 极速自托管信息聚合大屏 | Go 编写的超轻量单二进制自托管信息大屏（AGPL-3.0），毫秒级聚合 RSS 快讯、Reddit、财经行情、YouTube 与自定义接口，适合打造个人盘前早报首页 |
| 17 | [dgtlmoon/changedetection.io](https://github.com/dgtlmoon/changedetection.io) | 36,613 | 2,361 | Python | Apache-2.0 | 2026-12-23 | 监管/公告网页变化监控王 | 全网网页内容变更实时监控金标准（Apache-2.0） |
| 18 | [hankcs/HanLP](https://github.com/hankcs/HanLP) | 36,562 | 10,837 | Python | Apache-2.0 | 2026-12-23 | 中文全栈 NLP 与事件抽取 | 工业级多语种/中文 NLP 权威引擎（Apache-2.0）：一站式提供中文分词、命名实体识别（公司/机构/人名/地名）、依存句法与语义角色标注（谁对谁做了什么），极适合中文财经事件三元组抽取 |
| 19 | [binwiederhier/ntfy](https://github.com/binwiederhier/ntfy) | 36,297 | 1,828 | Go | Apache-2.0 | 2026-12-24 | 极简 HTTP 手机/桌面推送 | 一条 `curl -d` 即可向手机/桌面秒推突发告警的自托管 Pub-Sub 推送神器（Apache-2.0，Go），支持优先级分级、动作按钮与无外部依赖内网部署 |
| 20 | [fxsjy/jieba](https://github.com/fxsjy/jieba) | 35,273 | 6,662 | Python | MIT | 2024-08-21 | 中文轻量高频分词基石 | Python 生态装机量最大的轻量中文分词库（MIT），支持动态加载 A 股股票简称 + 期货品种 + 概念题材自定义词典，毫秒级完成快讯关键词与标的命中匹配 |
| 21 | [explosion/spaCy](https://github.com/explosion/spaCy) | 34,163 | 4,770 | Python | MIT | 2026-12-09 | 工业级英文/多语种 NLP 管线 | 生产级 Cython 加速 NLP 流水线金标准（MIT） |
| 22 | [karakeep-app/karakeep](https://github.com/karakeep-app/karakeep) | 31,414 | 1,765 | TypeScript | AGPL-3.0 | 2026-12-23 | AI 自动归档与研报库 | 自托管「万物收藏 + AI 自动打标摘要 + 全文检索」知识库（AGPL-3.0），非常适合沉淀每日突发新闻、券商深度文章与长期跟踪的事件证据档案 |
| 23 | [python-telegram-bot/python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) | 29,666 | 6,224 | Python | GPL-3.0 | 2026-12-21 | Telegram 机器人与频道网关 | Python 生态最成熟的 Telegram Bot API 异步框架（GPL-3.0），广泛用于订阅海外突发快讯频道与交互式查询/推送市场警报 |
| 24 | [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) | 27,756 | 2,448 | Python | MIT | 2026-12-21 | CTranslate2 4× 极速转写 | 基于 CTranslate2 重写的 4 倍速低显存 Whisper 引擎（MIT），内置 Silero VAD 静音切分，是生产级实时财经音频流转文字的首选引擎 |
| 25 | [typesense/typesense](https://github.com/typesense/typesense) | 27,285 | 1,061 | C++ | GPL-3.0 | 2026-12-14 | C++ 内存级低延迟搜索引擎 | C++ 编写的内存优先开源实时搜索引擎（GPL-3.0），兼具全文检索、向量混合搜索与分面统计，内存开销显著低于 JVM 系的 Elasticsearch |

---

### 1.2 七层工业级「市场消息与舆论监控」端到端工程架构图

一套真正能产生交易 Alpha、而非沦为“信息焦虑制造机”的市场消息与舆论监控系统，必须严密串起以下 **7 层漏斗流水线**：

```mermaid
flowchart TD
    S1["1A. 官方公告与网页变更监控<br/>changedetection.io / RSS-Bridge / Miniflux / FreshRSS / SearXNG"] --> P["2. 正文提纯、音视频转写与离线翻译<br/>Trafilatura / Crawl4AI / Firecrawl / Readability + yt-dlp & faster-whisper + LibreTranslate"]
    S2["1B. 社媒实时流与物理世界 OSINT<br/>Telethon(TG频道) / ATProto(Firehose) / PRAW / OpenSanctions / tar1090 / Kepler.gl"] --> P
    P --> D["3. 亚毫秒洗稿去重与共振度统计<br/>datasketch(MinHash+LSH) + fastText(语种/垃圾初筛)"]
    D --> N["4. 低成本定向实体与情绪抽取（粗筛层）<br/>GLiNER(零样本金融NER) + HanLP / PaddleNLP UIE + ABSA(同句定向多空) + Sentence-Transformers"]
    N --> C["5. 动态话题裂变与图谱关联<br/>BERTopic(热点升温演化) + OpenCTI / Flowsint(事件关系图谱) + LLM 仅精析 Top P0 事件"]
    C --> Q["6. 毫秒级历史快讯检索引擎<br/>Meilisearch / Tantivy(嵌入式Rust) / Quickwit / OpenSearch"]
    C --> A["7. 告警折叠降噪与全渠道直推<br/>Alertmanager / Keep(防风暴归并) -> Apprise(100+渠道) / ntfy / Bark / message-pusher + Uptime Kuma(探针)"]
```

---

### 1.3 2026 市场消息与舆论监控工程六大核心演进规律

1. **「反爬硬刚单一社媒」正加速退场，「合规多源组合 + 网页变更 Diff + 开放流协议」成为主流**
   随着各大消费级社媒收紧登录墙与风控，像 `MediaCrawler` 这类单一重度爬虫已停止维护；稳健的工业级做法转向 **`changedetection.io`（官网/部委/交易所页面变更 Diff）+ `Miniflux`/`RSS-Bridge`（标准订阅流）+ `SearXNG`（多引擎元搜索）+ `Telethon`/`Bluesky ATProto`（开放协议推流）** 的高韧性组合。
2. **「正文高保真提纯 + MinHash 亚毫秒去重」是决定舆情信噪比的第一道生死线**
   同一条央行降准或地缘冲突新闻会被上百家媒体改标题洗稿转载；若直接喂给情绪打分或大模型，既浪费 90% Token 又会造成情绪共振严重虚高。用 `Trafilatura` / `Crawl4AI` 剥离网页杂讯，再用 `datasketch`（MinHash + LSH）在 1 毫秒内将 50 条同源洗稿合并为 1 条事件并记录「传播媒体家数 = 50」，反而把噪音转化成了极强的**市场关注度（Attention）量化因子**。
3. **「零样本实体识别（GLiNER）+ 方面级情感（ABSA）」彻底破解“一则新闻对不同标的利好利空相反”难题**
   传统文档级情感分析只能输出笼统的“正面/负面”，对交易几乎无用（例如“原油飙升”利好中海油、利空航空股）。2026 年标准范式是先用 **`GLiNER`** 或 **`PaddleNLP UIE`** 零样本抽取出具体受影响的标的、原材料与产区实体，再结合 **`ABSA-PyTorch`** 或定向 LLM 分别判定每个实体的独立多空方向。
4. **音视频实时转写（`yt-dlp + faster-whisper / whisper.cpp`）打通了“比文字快讯更早 5–30 分钟”的一手信息源**
   美联储主席答记者问、各大部委新闻发布会、上市公司业绩说明会与大宗商品行业峰会的第一手边际表态均以语音形式出现；本地零成本部署 `faster-whisper` 或无 GPU 可跑的 `whisper.cpp`，可让中小团队也具备机构级实时语音情报监听能力。
5. **动态话题演化（`BERTopic`）+ 实体图谱（`OpenCTI` / `OpenSanctions`）让系统看清“小消息如何堆成大叙事”**
   孤立看单条快讯极易被盘中毛刺误导；利用 `Sentence-Transformers` 跨语种聚类 + `BERTopic` 动态主题曲线，可以量化某条产业/地缘叙事是从“边缘苗头”演变为“全市场共识”，还是已进入“过度拥挤衰退期”。
6. **没有「告警折叠抑噪（`Alertmanager` / `Keep`）」的监控系统，在黑天鹅日必然瘫痪交易员注意力**
   真正成熟的监控末端不只是连上 `Apprise` / `ntfy` / `Bark` 发消息，更关键在于像运维监控系统一样引入**事件分组（Grouping）、高级别抑制低级别（Inhibition）、冷静期去重**以及用 `Uptime Kuma` 监控采集信源本身是否已悄悄断流。

---

## 二、7 大实战赛道深度盘点（101 个新增 `> 500` ⭐ 项目）

### 赛道 1：全球市场/地缘情报看板、金融舆情监控与 AI 热点追踪系统

直接面向交易员与投研团队的端到端市场消息与舆论监控成品及框架（共 **13 个**，`625 – 12,508 ⭐`）：涵盖全球态势监控台 `situation-monitor`/`Crucix`/`Shadowbroker`、行业热点日报框架 `AIHOT`、模块化三段式舆情流水线 `obsei`、股市 ES 舆情 `stocksight` 与国产多榜舆情系统。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [KKKKhazix/AIHOT](https://github.com/KKKKhazix/AIHOT) | 12,508 | 2,847 | TypeScript | MIT | 2026-12-23 | **高颜值可定制行业热点发现与自动日报框架**。将信源配置与精选打分标准替换为财经/宏观/产业链媒体，即可快速生成自动化盘前/盘后市场情报简报站。 |
| [calesthio/Crucix](https://github.com/calesthio/Crucix) | 12,301 | 1,856 | JavaScript | AGPL-3.0 | 2026-05-20 | **多源世界态势个人情报监控 Agent**（AGPL-3.0）。持续巡检多路公开信源、交叉印证事件异动并提炼可执行提醒，极适合参考个人级 7×24 情报守望架构。 |
| [BigBodyCobain/Shadowbroker](https://github.com/BigBodyCobain/Shadowbroker) | 11,993 | 1,931 | Python | AGPL-3.0 | 2026-12-23 | **面向全球局势与企业/地缘动态的开源情报监控台**（AGPL-3.0），聚合冲突、航运、政经与公司异动事件流，为宏观和大宗商品交易提供全球视野。 |
| [hipcityreg/situation-monitor](https://github.com/hipcityreg/situation-monitor) | 4,206 | 905 | TypeScript | 未声明 | 2026-01-13 | **融合全球突发新闻、金融市场行情与地缘政治事件的实时态势监控大屏**（TypeScript），界面信息密度高，适合作为宏观地缘—资产联动看板前端范本。 |
| [shirosaidev/stocksight](https://github.com/shirosaidev/stocksight) | 2,569 | 494 | Python | Apache-2.0 | 2023-12-05 | 经典的 **Elasticsearch + X/Twitter + 财经新闻标题** 股票情绪监控与预测系统（Apache-2.0），清晰示范全文检索引擎与实时舆情打分看板的端到端衔接。 |
| [obsei/obsei](https://github.com/obsei/obsei) | 1,462 | 184 | Python | Apache-2.0 | 2026-12-23 | **模块化、隐私优先的开源多平台舆论分析管线**（Apache-2.0）：采用清晰的 `Source(Observer) → Analyzer(NLP/LLM) → Sink(Informer)` 三段式插件架构，可直接改造为金融舆情引擎。 |
| [cclank/news-aggregator-skill](https://github.com/cclank/news-aggregator-skill) | 1,341 | 124 | Python | 未声明 | 2026-12-23 | 专为 Coding/AI Agent 打造的开源新闻聚合 Skill（Python），封装多源并发抓取、正文抽取、RSS/Atom 解析与自定义 OPML 订阅管理。 |
| [guangxiangdebizi/FinanceMCP](https://github.com/guangxiangdebizi/FinanceMCP) | 886 | 147 | TypeScript | MIT | 2026-12-24 | 集成 Tushare 与 Binance 的 **TypeScript 金融资讯与行情 MCP Server**，方便大模型统一拉取中国股票/期货基本面与实时市场资讯。 |
| [polyrabbit/hacker-news-digest](https://github.com/polyrabbit/hacker-news-digest) | 755 | 94 | Python | LGPL-3.0 | 2026-12-24 | 轻量高口碑的 **LLM 每日科技与产业热点自动精选摘要引擎**（Python），适合追踪半导体、AI 算力、软件出海等美股/科创板核心科技叙事演变。 |
| [liyupi/yupi-hot-monitor](https://github.com/liyupi/yupi-hot-monitor) | 738 | 139 | TypeScript | 未声明 | 2026-11-23 | 基于 Node.js + React + OpenRouter 的现代 **AI 热点监控实战框架**，清晰展示多平台热榜抓取、去重归类与 LLM 摘要全栈实现。 |
| [hmmnxkl/LLM-Based-Intelligent-Public-Opinion-Analytics-Assistant](https://github.com/hmmnxkl/LLM-Based-Intelligent-Public-Opinion-Analytics-Assistant) | 718 | 58 | Python | MIT | 2026-04-07 | 整合 **15 个主流平台 26 个热搜榜单** 与大模型分析能力的对话式舆情助手，支持特定主题检索、热点话题聚类与正负面情感分布统计。 |
| [casual-silva/NewsCrawl](https://github.com/casual-silva/NewsCrawl) | 690 | 155 | Python | 未声明 | 2026-05-23 | 支持 Docker 一键部署的**多节点企业级舆情新闻爬虫调度与可视化监控平台**，包含批量任务启停、集群分配策略与采集健康度看板。 |
| [javabloger/yuqing](https://github.com/javabloger/yuqing) | 625 | 138 | JavaScript | GPL-3.0 | 2023-01-04 | 老牌开源免费的**本地化部署多维交叉舆情分析系统**，覆盖舆情监测、传播路径追踪、关键词云与情感趋势报表，适合参考传统舆情产品信息架构。 |

---

### 赛道 2：RSS/信息流聚合引擎、自动化事件编排与个人情报阅读底座

构建零遗漏、高稳定 7×24 信源输入层的基建核心（共 **16 个**，`503 – 215,180 ⭐`）：覆盖可视化 AI 情报工作流 `n8n`、事件代理鼻祖 `Huginn`、新一代 AI 阅读器 `Folo`、Go 极速信息流引擎 `Miniflux`/`Glance`、无 RSS 站点转换桥 `RSS-Bridge` 与全球精选 OPML 订阅源。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [n8n-io/n8n](https://github.com/n8n-io/n8n) | 215,180 | 61,970 | TypeScript | 自定义 | 2026-12-24 | **多源市场消息采集 → LLM 实体情感打分 → 阈值过滤 → 多通道推送的可视化工作流编排金标准**，内置 400+ 节点与原生 AI Agent 编排，零代码搭建 7×24 情报流水线。 |
| [huginn/huginn](https://github.com/huginn/huginn) | 50,882 | 4,403 | Ruby | MIT | 2026-12-23 | **开源「自托管 IFTTT / 情报代理集群」鼻祖**（MIT）。通过数十种可串联的 Website/RSS/Trigger/Digest Agent 持续监控网页、公告与社媒异动并触发下游动作。 |
| [RSSNext/Folo](https://github.com/RSSNext/Folo) | 39,551 | 2,171 | TypeScript | AGPL-3.0 | 2026-12-21 | **现象级开源 AI RSS/信息流聚合终端（原 Follow）**（AGPL-3.0）。重新定义了多模态信息流订阅、AI 自动翻译摘要与清单分享体验，前端交互极其出色。 |
| [glanceapp/glance](https://github.com/glanceapp/glance) | 38,775 | 1,578 | Go | AGPL-3.0 | 2026-12-23 | **Go 编写的超轻量单二进制自托管信息大屏**（AGPL-3.0），毫秒级聚合 RSS 快讯、Reddit、财经行情、YouTube 与自定义接口，适合打造个人盘前早报首页。 |
| [karakeep-app/karakeep](https://github.com/karakeep-app/karakeep) | 31,414 | 1,765 | TypeScript | AGPL-3.0 | 2026-12-23 | 自托管「万物收藏 + AI 自动打标摘要 + 全文检索」知识库（AGPL-3.0），非常适合沉淀每日突发新闻、券商深度文章与长期跟踪的事件证据档案。 |
| [dailydotdev/daily](https://github.com/dailydotdev/daily) | 20,196 | 580 | JavaScript | AGPL-3.0 | 2026-12-23 | 高并发开发者资讯聚合平台源码，精读其多源内容归一化、个性化排序、防刷屏去重与高活跃 Feed 流前端设计极具参考价值。 |
| [FreshRSS/FreshRSS](https://github.com/FreshRSS/FreshRSS) | 16,847 | 1,431 | PHP | AGPL-3.0 | 2026-12-24 | **最成熟稳定的自托管多用户 RSS/Atom 聚合服务器**（AGPL-3.0），支持数千路订阅源高速增量抓取、规则过滤、WebSub 实时推送与标准 Fever/GReader API。 |
| [wallabag/wallabag](https://github.com/wallabag/wallabag) | 13,112 | 939 | PHP | MIT | 2026-12-23 | 经典自托管网页正文提取与离线归档系统（MIT），内置针对全球数千家媒体的站点解析规则库，避免突发报道原文被删或付费墙变更导致溯源失效。 |
| [miniflux/v2](https://github.com/miniflux/v2) | 10,060 | 1,007 | Go | Apache-2.0 | 2026-12-24 | **Go + PostgreSQL 编写的极简高性能开源 Feed 采集器**（Apache-2.0）！极低内存占用、原生支持 Webhook 事件推送、内容重写规则与全文抓取，极适合作为后端新闻底座。 |
| [RSS-Bridge/rss-bridge](https://github.com/RSS-Bridge/rss-bridge) | 9,417 | 1,285 | PHP | Unlicense | 2026-12-24 | **把任意没有原生 RSS 的政府部委、交易所公告、社媒页面转为标准 RSS/JSON Feed 的万能桥接器**（Unlicense 零协议限制），与 RSSHub 互补极强。 |
| [stringer-rss/stringer](https://github.com/stringer-rss/stringer) | 4,126 | 388 | Ruby | MIT | 2026-12-23 | 无追踪、极简架构的开源自托管 RSS 阅读器（MIT），代码紧凑，适合研究标准 Feed 拉取调度与未读状态管理。 |
| [feedbin/feedbin](https://github.com/feedbin/feedbin) | 3,789 | 287 | Ruby | MIT | 2026-12-18 | 知名付费订阅服务 Feedbin 的完整开源后端（MIT），精读其大规模条件 HTTP（ETag/Last-Modified）轮询调度、邮件简报转 Feed 与全文抓取工程设计。 |
| [Athou/commafeed](https://github.com/Athou/commafeed) | 3,660 | 418 | Java | Apache-2.0 | 2026-12-23 | 受 Google Reader 启发的 Java/Quarkus 自托管 RSS 聚合服务（Apache-2.0），支持多线程高吞吐拉取与简洁 REST API。 |
| [plenaryapp/awesome-rss-feeds](https://github.com/plenaryapp/awesome-rss-feeds) | 2,941 | 226 | Shell | CC0-1.0 | 2026-10-05 | 覆盖全球主要国家新闻、财经、科技与行业媒体的精选 **OPML / RSS 订阅源清单**（CC0 公共领域），可直接批量导入初始化国际信源库。 |
| [kurtmckee/feedparser](https://github.com/kurtmckee/feedparser) | 2,470 | 403 | Python | 自定义 | 2026-11-02 | Python 生态历经二十年检验的 **RSS / Atom / RDF 容错解析事实标准**，能稳健处理各国官网与传统媒体极不规范的 XML 编码与时区格式。 |
| [cedricbonhomme/newspipe](https://github.com/cedricbonhomme/newspipe) | 503 | 46 | Python | AGPL-3.0 | 2026-12-21 | 纯 Python 构建的自托管网页新闻聚合器与过滤引擎，结构清晰易二次改造接入 Python 量化/舆情后端。 |

---

### 赛道 3：网页变化监控、全网高并发采集、AI 浏览器与新闻正文高保真抽取

解决「监管官网无 API、媒体页面频改版、动态渲染抓不到、广告噪音污染模型」四大采集顽疾（共 **19 个**，`2,491 – 223,497 ⭐`）：囊括网页变化监控金标准 `changedetection.io`、AI 爬虫与元搜索 `Firecrawl`/`Crawl4AI`/`Scrapling`/`SearXNG`/`Browser-Use`，以及正文提纯冠军 `Trafilatura`/`Jina Reader`/`Mozilla Readability`。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 223,497 | 11,653 | TypeScript | AGPL-3.0 | 2026-12-23 | **AI 时代网页抓取与结构化提取现象级标杆**（AGPL-3.0）。自动处理动态 JS 渲染、站内全量爬行并输出干净的 LLM-Ready Markdown 与 Schema JSON，极大提升深度新闻采集质量。 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | 124,225 | 13,953 | Python | MIT | 2026-12-21 | **高通过率 AI Agent 自动化浏览器基础设施**（MIT），让大模型自主浏览复杂交互式公告网、央行统计门户与互动问答平台提取一手信息。 |
| [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) | 110,402 | 11,661 | Python | BSD-3-Clause | 2026-12-23 | **2026 年极高热度的 Python 自适应爬虫框架**（BSD-3-Clause）！具备页面改版后元素自动重定位、TLS 指纹仿真与极高速解析，大幅降低财经网站改版维护成本。 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | 89,361 | 9,372 | Python | Apache-2.0 | 2026-12-23 | **专为 LLM 与情报管道打造的 Apache-2.0 开源异步爬虫引擎**！支持 BM25 内容过滤、CSS/LLM 双轨结构化抽取与无头浏览器池，商业项目零传染风险首选。 |
| [scrapy/scrapy](https://github.com/scrapy/scrapy) | 66,000 | 12,242 | Python | BSD-3-Clause | 2026-12-22 | **Python 异步爬虫与数据抽取框架绝对标准**（BSD-3-Clause）。内置 Twisted 异步调度、请求去重指纹、限速防封、代理中间件与 Item Pipeline，大规模媒体采集基石。 |
| [searxng/searxng](https://github.com/searxng/searxng) | 40,794 | 3,723 | Python | AGPL-3.0 | 2026-12-23 | **开源隐私保护元搜索引擎**（AGPL-3.0），单接口并行聚合 Google/Bing/DuckDuckGo/新闻/学术等 70+ 搜索引擎结果，是替代昂贵商业搜索 API 为量化 Agent 联网搜新闻的神器！ |
| [dgtlmoon/changedetection.io](https://github.com/dgtlmoon/changedetection.io) | 36,613 | 2,361 | Python | Apache-2.0 | 2026-12-23 | **全网网页内容变更实时监控金标准**（Apache-2.0）！专为监控**央行利率页面、交易所风控公告、部委政策栏、公司 IR 官网与关税清单**而生，像素/文本/JSON Diff 秒级告警。 |
| [apify/crawlee](https://github.com/apify/crawlee) | 26,831 | 1,825 | TypeScript | Apache-2.0 | 2026-12-23 | **TypeScript/Node.js 最现代的生产级爬虫与浏览器自动化框架**（Apache-2.0），原生统一 HTTP + Playwright 双模式、会话轮换、指纹伪装与自动重试队列。 |
| [browserbase/stagehand](https://github.com/browserbase/stagehand) | 26,407 | 1,892 | TypeScript | MIT | 2026-12-23 | **MIT 协议 AI 网页抽取与交互 SDK**：允许把高频稳定步骤写成确定性代码，把复杂不规则页面交给 LLM `extract(zodSchema)`，完美平衡稳定性与泛化力。 |
| [gocolly/colly](https://github.com/gocolly/colly) | 25,620 | 1,860 | Go | Apache-2.0 | 2026-12-23 | **Go 语言最著名的高并发爬虫引擎**（Apache-2.0），单核每秒轻松处理上千请求且内存极低，适合搭建高频率财经媒体与交易所官网轮询采集器。 |
| [codelucas/newspaper](https://github.com/codelucas/newspaper) | 15,198 | 2,096 | Python | MIT | 2026-12-22 | 经典 Python 新闻全文、作者、发布时间与主图一键提取库（MIT，支持含中文在内的 30+ 语言），广泛用于早期与轻量级新闻监控管线。 |
| [ultrafunkamsterdam/undetected-chromedriver](https://github.com/ultrafunkamsterdam/undetected-chromedriver) | 12,936 | 1,347 | Python | GPL-3.0 | 2025-07-05 | 知名反自动化检测 ChromeDriver 封装（GPL-3.0），适合研究主流网站反机器人检测机制与浏览器指纹原理。 |
| [jina-ai/reader](https://github.com/jina-ai/reader) | 12,351 | 914 | TypeScript | Apache-2.0 | 2026-12-23 | **Jina AI 开源的网页转 LLM 友好 Markdown 服务（`r.jina.ai` 内核）**（Apache-2.0），对新闻正文、财经表格与 PDF 链接的去噪提纯效果极为出色。 |
| [mozilla/readability](https://github.com/mozilla/readability) | 11,593 | 748 | JavaScript | Apache-2.0 | 2026-08-04 | **Mozilla 官方开源的网页正文智能提纯算法库**（Apache-2.0），精准剥离财经门户的侧边栏、广告与无关推荐，防止无关热词污染情感分析结果。 |
| [apify/crawlee-python](https://github.com/apify/crawlee-python) | 9,735 | 870 | Python | Apache-2.0 | 2026-12-23 | Apify 官方推出的 **Python 原生版 Crawlee**（Apache-2.0），融合 `httpx` / `BeautifulSoup` / `Playwright` 统一接口、并发自动伸缩与强类型 Pydantic 模型。 |
| [berstend/puppeteer-extra](https://github.com/berstend/puppeteer-extra) | 7,425 | 776 | JavaScript | MIT | 2024-07-18 | Node.js 无头浏览器插件化增强框架（MIT），提供 Stealth 等扩展钩子，便于处理强前端渲染的财经快讯与公告门户。 |
| [adbar/trafilatura](https://github.com/adbar/trafilatura) | 7,371 | 554 | Python | Apache-2.0 | 2026-12-22 | **多项评测精度第一的 Python 网页/新闻正文与元数据提取金标准**（Apache-2.0）！支持 Sitemap/Feed 发现、发布日期精准解析、语言识别与近重文本过滤，强烈推荐替代旧版 `newspaper3k`。 |
| [go-rod/rod](https://github.com/go-rod/rod) | 7,172 | 490 | Go | MIT | 2026-08-11 | 纯 Go 编写的 Chrome DevTools Protocol 自动化库（MIT），协程并发开销远低于 Python/Node 浏览器驱动，适合高密度动态财经页面监控。 |
| [fhamborg/news-please](https://github.com/fhamborg/news-please) `[ARCHIVED]` | 2,491 | 462 | Python | Apache-2.0 | 2026-04-14 | 面向新闻分析与媒体偏见研究打造的一体化新闻爬虫与抽取器（Apache-2.0），原生输出标准化文章结构并可直接对接 Elasticsearch。 |

---

### 赛道 4：社交媒体实时监听（Telegram/X/Reddit/Bluesky）与发布会/电话会音视频转写

打通传统新闻稿之外的**最快一手非结构化信息源**（共 **12 个**，`3,081 – 217,849 ⭐`）：涵盖 Telegram MTProto 毫秒频道监听 `Telethon`/`Pyrogram`、开放实时 Firehose 社交推流 `Bluesky ATProto`、散户情绪 `PRAW`、以及用 `yt-dlp + faster-whisper / whisper.cpp` 实时转写央行发布会与上市公司业绩电话会。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 217,849 | 19,321 | Python | Unlicense | 2026-12-22 | **全网音视频与直播流提取工具绝对标准**（Unlicense）。配合语音转写可将**美联储 FOMC 新闻发布会、央视财经直播、上市公司业绩说明会与大宗产区现场视频**转为实时文本情报。 |
| [openai/whisper](https://github.com/openai/whisper) | 115,409 | 13,998 | Python | MIT | 2026-08-31 | **OpenAI 开源多语种端到端语音识别（ASR）金标准**（MIT），高精度覆盖中/英/日/欧/俄/阿等近百种语言，彻底解锁非文本音频舆情源。 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,413 | 6,445 | C++ | MIT | 2026-12-11 | **纯 C/C++ 零依赖 Whisper 推理引擎**（MIT），无独立 GPU 的普通单机或 Mac 也能极速实时转写央行发布会与业绩电话会音频流。 |
| [python-telegram-bot/python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) | 29,666 | 6,224 | Python | GPL-3.0 | 2026-12-21 | Python 生态最成熟的 Telegram Bot API 异步框架（GPL-3.0），广泛用于订阅海外突发快讯频道与交互式查询/推送市场警报。 |
| [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) | 27,756 | 2,448 | Python | MIT | 2026-12-21 | **基于 CTranslate2 重写的 4 倍速低显存 Whisper 引擎**（MIT），内置 Silero VAD 静音切分，是生产级实时财经音频流转文字的首选引擎。 |
| [LonamiWebs/Telethon](https://github.com/LonamiWebs/Telethon) `[ARCHIVED]` | 12,066 | 1,660 | Python | MIT | 2026-02-21 | **纯 Python MTProto 客户端金标准**（MIT）！直接以监听模式实时捕获全球最快的**华尔街/地缘/加密/大宗 Telegram 公开快讯频道**，延迟远低于网页轮询。 |
| [tweepy/tweepy](https://github.com/tweepy/tweepy) | 11,188 | 4,505 | Python | MIT | 2026-07-02 | Python 访问 X（Twitter）官方 API（含 Filtered Stream 实时关键词流）的经典标准封装（MIT），合规追踪美联储官员、政要与核心分析师发言。 |
| [bluesky-social/atproto](https://github.com/bluesky-social/atproto) | 9,787 | 954 | TypeScript | 自定义 | 2026-12-24 | **Bluesky 开放协议 AT Protocol 官方仓库**：提供完全开放免高昂月费的 **实时全球全量社交推流（Firehose / Jetstream）**，是低成本验证实时社媒情绪流与事件突发检测的绝佳数据源。 |
| [JustAnotherArchivist/snscrape](https://github.com/JustAnotherArchivist/snscrape) | 5,474 | 783 | Python | GPL-3.0 | 2023-11-15 | 经典跨社交平台历史公开帖子采集引擎（GPL-3.0，部分站点受平台登录墙限制），适合研究轻量无浏览器接口解析架构。 |
| [pyrogram/pyrogram](https://github.com/pyrogram/pyrogram) `[ARCHIVED]` | 4,612 | 1,370 | Python | LGPL-3.0 | 2024-12-23 | 优雅高并发的 Python 异步 Telegram MTProto 框架（LGPL-3.0），与 Telethon 并列为实时频道情报监听双雄。 |
| [praw-dev/praw](https://github.com/praw-dev/praw) | 4,315 | 503 | Python | BSD-2-Clause | 2026-12-22 | **Python Reddit 官方 API 标准封装**（BSD-2-Clause），是监控美股 `r/wallstreetbets`、`r/investing`、`r/commodities` 散户情绪飙升与逼空异动的事实标准。 |
| [vladkens/twscrape](https://github.com/vladkens/twscrape) | 3,081 | 363 | Python | MIT | 2026-12-23 | 基于 Python 异步池与账号轮换机制实现的 X/Twitter 搜索与时间线采集工具（MIT），常用于研究海外政经热点传播路径。 |

---

### 赛道 5：地缘政治/企业制裁/实体关联图谱与物理世界另类情报（OSINT）

将舆情监控从「纯文本标题」升维至「**实体关系图谱 + 全球制裁清单 + 物理世界地理/航空监测**」（共 **6 个**，`913 – 12,167 ⭐`）：包括全球制裁与政要库 `OpenSanctions`、图谱情报平台 `OpenCTI`/`Flowsint`、百万点 WebGL 地缘地图 `Kepler.gl` 与 ADS-B 实时航班追踪 `tar1090`。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [keplergl/kepler.gl](https://github.com/keplergl/kepler.gl) | 12,167 | 1,971 | TypeScript | MIT | 2026-12-24 | **Uber 开源的 WebGL 百万级地理时空情报可视化金标准**（MIT）！将地震/台风产区、红海/马六甲航运、油田/矿山设施与地缘冲突事件叠加渲染在同一张交互地图上。 |
| [OpenCTI-Platform/opencti](https://github.com/OpenCTI-Platform/opencti) | 10,678 | 1,572 | TypeScript | 自定义 | 2026-12-24 | **工业级知识图谱驱动事件情报管理平台**：将分散的新闻报道、实体（人物/机构/国家/设施）、关系与时间线统一沉淀为可推理、可订阅的情报图谱，架构极值得金融事件星图借鉴。 |
| [flowsint/flowsint](https://github.com/flowsint/flowsint) | 10,519 | 1,311 | TypeScript | Apache-2.0 | 2026-12-12 | **新一代可视化图谱驱动开源情报分析平台**（Apache-2.0），通过节点/边动态扩展与自动化 Enricher 插件穿透企业、人物与突发事件的隐藏关联网络。 |
| [MISP/MISP](https://github.com/MISP/MISP) | 6,822 | 1,719 | PHP | AGPL-3.0 | 2026-12-23 | 全球广泛采用的结构化事件/威胁情报交换与关联平台（AGPL-3.0），精读其事件分类法（Taxonomy）、信源置信度分级与自动关联引擎设计。 |
| [wiedehopf/tar1090](https://github.com/wiedehopf/tar1090) | 2,003 | 353 | JavaScript | 自定义 | 2026-12-15 | **开源实时航空 ADS-B 雷达可视化与轨迹追踪前端**。顶级对冲基金经典另类数据手段：追踪跨国企业高管专机（并购线索）、军机异动与能源枢纽货运流量。 |
| [opensanctions/opensanctions](https://github.com/opensanctions/opensanctions) | 913 | 211 | Python | MIT | 2026-12-23 | **开源全球制裁名单（OFAC/EU/UN）、政治公众人物（PEP）与实体关系数据库**（MIT）！直接赋能关税/出口管制/黑名单公告的精准实体匹配与供应链风险排查。 |

---

### 赛道 6：多语种舆情 NLP、方面级情感（ABSA）、零样本实体抽取、热点聚类、去重与翻译

把海量杂乱新闻转化为**低延迟、零幻觉、可量化回测的机器可读情绪因子**（共 **19 个**，`1,295 – 36,562 ⭐`）：重点涵盖亚毫秒洗稿去重 `datasketch`（MinHash+LSH）、零样本金融 NER `GLiNER`、动态热点升温建模 `BERTopic`、跨语种语义聚类 `Sentence-Transformers`、同句定向多空极性 `ABSA-PyTorch`、中文 `HanLP`/`PaddleNLP UIE` 与离线翻译 `LibreTranslate`。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [hankcs/HanLP](https://github.com/hankcs/HanLP) | 36,562 | 10,837 | Python | Apache-2.0 | 2026-12-23 | **工业级多语种/中文 NLP 权威引擎**（Apache-2.0）：一站式提供中文分词、命名实体识别（公司/机构/人名/地名）、依存句法与**语义角色标注（谁对谁做了什么）**，极适合中文财经事件三元组抽取。 |
| [fxsjy/jieba](https://github.com/fxsjy/jieba) | 35,273 | 6,662 | Python | MIT | 2024-08-21 | Python 生态装机量最大的轻量中文分词库（MIT），支持动态加载 **A 股股票简称 + 期货品种 + 概念题材自定义词典**，毫秒级完成快讯关键词与标的命中匹配。 |
| [explosion/spaCy](https://github.com/explosion/spaCy) | 34,163 | 4,770 | Python | MIT | 2026-12-09 | **生产级 Cython 加速 NLP 流水线金标准**（MIT）。凭借极低延迟的分词、词性、NER 与基于规则的 `EntityRuler` 组合，可每秒处理数千条海外财经快讯。 |
| [facebookresearch/fastText](https://github.com/facebookresearch/fastText) `[ARCHIVED]` | 26,488 | 4,832 | HTML | MIT | 2024-03-22 | **Meta 开源亚毫秒级文本分类与 176 种语言自动识别引擎**（MIT）！在新闻进入大模型前以极低 CPU 成本完成语种分流、垃圾广告过滤与 10 大行业板块粗分类。 |
| [huggingface/sentence-transformers](https://github.com/huggingface/sentence-transformers) | 19,421 | 3,162 | Python | Apache-2.0 | 2026-12-23 | **多语种句向量与语义相似度检索金标准**（Apache-2.0）！轻松实现中/英/日/欧不同媒体报道同一突发事件的**跨语种自动归并**与事件脉络聚合。 |
| [LibreTranslate/LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) | 18,159 | 1,901 | Python | AGPL-3.0 | 2026-12-22 | **完全离线自托管的开源神经机器翻译 API**（AGPL-3.0，基于 Argos Translate），无需按字付费即可批量把日语/欧语/俄语/阿拉伯语一手央行与产区快讯译为中/英文。 |
| [flairNLP/flair](https://github.com/flairNLP/flair) | 14,409 | 2,096 | Python | 自定义 | 2026-10-19 | 以高精度命名实体识别（NER）和上下文词嵌入融合著称的 PyTorch NLP 框架，常用于从非规范社媒文本中精准抽离机构、人物与地名实体。 |
| [PaddlePaddle/PaddleNLP](https://github.com/PaddlePaddle/PaddleNLP) | 13,014 | 3,004 | Python | Apache-2.0 | 2026-05-23 | **百度飞桨开源中文 NLP 与 UIE（Universal Information Extraction）框架**（Apache-2.0）！只需指定 Schema（如「公告主体/增减持方向/金额/时间」）即可零/少样本精准抽取 A 股公告结构化字段。 |
| [MaartenGr/BERTopic](https://github.com/MaartenGr/BERTopic) | 8,022 | 947 | Python | MIT | 2026-12-21 | **现代神经主题建模金标准（`Dynamic Topic Modeling`）**（MIT）！自动从海量 7×24 快讯与股吧帖文中发现新兴题材热点，并量化每个主题随时间的发酵升温与退潮曲线。 |
| [stanfordnlp/stanza](https://github.com/stanfordnlp/stanza) | 7,959 | 970 | Python | 自定义 | 2026-12-23 | 斯坦福大学开源多语种神经 NLP 工具包（支持 70+ 语言），适合需要严谨句法树与跨语种情感/实体分析的全球宏观文本研究。 |
| [isnowfy/snownlp](https://github.com/isnowfy/snownlp) | 6,643 | 1,344 | Python | MIT | 2020-01-19 | 纯 Python 编写的经典轻量中文文本处理与朴素贝叶斯情感极性库（MIT），支持用自有财经标注语料几分钟重训练定制金融情绪模型。 |
| [urchade/GLiNER](https://github.com/urchade/GLiNER) | 4,393 | 343 | Python | Apache-2.0 | 2026-12-23 | **2024–2026 年爆发的零样本通用命名实体识别神器**（Apache-2.0）！比大模型快数十倍且无需微调，直接传入 `["上市公司", "大宗商品", "央行官员", "产区港口", "政策工具"]` 即可实时抽取结构化实体！ |
| [JohnSnowLabs/spark-nlp](https://github.com/JohnSnowLabs/spark-nlp) | 4,165 | 740 | Scala | Apache-2.0 | 2026-12-23 | 原生运行在 Apache Spark 集群上的企业级 NLP 库（Apache-2.0），适用于对十年级全历史新闻与社媒档案做分布式回溯特征构建。 |
| [guillaume-be/rust-bert](https://github.com/guillaume-be/rust-bert) | 3,092 | 247 | Rust | Apache-2.0 | 2026-01-13 | **纯 Rust 实现的 BERT/RoBERTa 零 Python 依赖推理管线**（Apache-2.0），适合在低延迟 Rust 行情/消息网关内直接微秒/毫秒级跑 FinBERT 情感打分。 |
| [ekzhu/datasketch](https://github.com/ekzhu/datasketch) | 3,003 | 354 | Python | MIT | 2026-12-23 | **海量流式快讯近似去重（Near-Duplicate Detection）算法金标准**（MIT）！面对 100+ 媒体对同一突发新闻的洗稿转载，用 **MinHash + LSH** 在亚毫秒内完成去重合并并统计「媒体共振传播度」。 |
| [blmoistawinde/HarvestText](https://github.com/blmoistawinde/HarvestText) | 2,633 | 341 | Python | MIT | 2024-05-13 | 专注中文社媒与舆情场景的轻量工具库（MIT）：支持**无监督新词发现（自动捕捉新概念题材词）**、实体共现网络构建、情感分析与文本清洗。 |
| [songyouwei/ABSA-PyTorch](https://github.com/songyouwei/ABSA-PyTorch) `[ARCHIVED]` | 2,113 | 513 | Python | MIT | 2023-06-12 | **Aspect-Based Sentiment Analysis（方面级情感分析）权威实现**（MIT）！精准解决金融舆情最大难题——同一句话「油价大涨利好上游采掘但压制航空利润」，分别给出不同标的的相反极性。 |
| [baidu/Senta](https://github.com/baidu/Senta) | 2,017 | 360 | Python | Apache-2.0 | 2024-08-20 | 百度开源的中文情感分析系统（Apache-2.0），涵盖句子级情感分类与观点抽取，适合中文财经评论与互动易文本情绪基线构建。 |
| [SeanLee97/xmnlp](https://github.com/SeanLee97/xmnlp) | 1,295 | 181 | Python | Apache-2.0 | 2022-11-12 | 零重型依赖的轻量中文 NLP 工具库（Apache-2.0），内置分词、NER、情感分析、文本摘要与语义相似度，便于轻量单机项目快速集成。 |

---

### 赛道 7：毫秒级海量快讯检索、告警降噪路由与多渠道即时推送基建

守住市场消息监控的「最后 100 毫秒」——既能亚秒回溯几年历史事件，又能防止极端行情触发告警风暴（共 **16 个**，`1,742 – 95,879 ⭐`）：涵盖 `Meilisearch`/`Tantivy`/`Quickwit`/`OpenSearch` 极速检索、`Alertmanager`/`Keep` 告警折叠抑噪、`Uptime Kuma` 信源探针，以及 `Apprise`/`ntfy`/`Bark`/`message-pusher` 全平台直推。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | 95,879 | 8,987 | JavaScript | MIT | 2026-12-24 | **最受欢迎的自托管服务与接口存活监控面板**（MIT），实时监测 100+ 财经信源 RSS/API、代理节点与行情网关的可用率、响应延迟与断流告警。 |
| [elastic/elasticsearch](https://github.com/elastic/elasticsearch) | 79,554 | 26,126 | Java | 自定义 | 2026-12-24 | 分布式全文搜索、倒排索引与聚合分析绝对标杆，支持亿级历史新闻/公告毫秒级检索、词频突增（Significant Terms）检测与时间桶聚合统计。 |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | 60,307 | 2,828 | Rust | 自定义 | 2026-12-23 | **Rust 编写的超快即时搜索与混合语义检索引擎**：单二进制低运维、中文分词友好、拼写容错与 <50ms 响应，极适合为自研量化终端提供全站快讯与公告秒搜。 |
| [binwiederhier/ntfy](https://github.com/binwiederhier/ntfy) | 36,297 | 1,828 | Go | Apache-2.0 | 2026-12-24 | **一条 `curl -d` 即可向手机/桌面秒推突发告警的自托管 Pub-Sub 推送神器**（Apache-2.0，Go），支持优先级分级、动作按钮与无外部依赖内网部署。 |
| [typesense/typesense](https://github.com/typesense/typesense) | 27,285 | 1,061 | C++ | GPL-3.0 | 2026-12-14 | C++ 编写的内存优先开源实时搜索引擎（GPL-3.0），兼具全文检索、向量混合搜索与分面统计，内存开销显著低于 JVM 系的 Elasticsearch。 |
| [caronc/apprise](https://github.com/caronc/apprise) | 18,260 | 759 | Python | BSD-2-Clause | 2026-12-24 | **全网最强通知推送抽象库**（BSD-2-Clause，Python）！一行统一 URL 语法即可同时向**飞书、钉钉、企业微信、Telegram、Slack、Discord、Bark、邮件、SMS 等 100+ 渠道**发送市场预警。 |
| [quickwit-oss/tantivy](https://github.com/quickwit-oss/tantivy) | 16,628 | 1,096 | Rust | MIT | 2026-12-23 | **纯 Rust 编写的嵌入式高性能全文检索引擎库**（MIT，Meilisearch 与 Quickwit 底层核心）！可直接编译进单机应用进程内，零外部服务实现毫秒级百万条新闻倒排检索。 |
| [gotify/server](https://github.com/gotify/server) | 16,603 | 931 | Go | 自定义 | 2026-12-23 | Go 编写的极简轻量自托管实时 WebSocket 消息推送服务器与移动端接收器，部署极简、延迟极低。 |
| [opensearch-project/OpenSearch](https://github.com/opensearch-project/OpenSearch) | 14,187 | 3,007 | Java | Apache-2.0 | 2026-12-23 | AWS 主导的 **Apache-2.0 开源分布式搜索、日志与实时监控告警引擎**（含内置 Anomaly Detection 异常突增检测插件），商业使用零协议顾虑。 |
| [keephq/keep](https://github.com/keephq/keep) | 12,655 | 1,589 | Python | 自定义 | 2026-12-21 | **现代开源告警聚合、关联去重与工作流编排平台**！能将同一突发宏观事件触发的数十条行情异动、新闻快讯与风控告警自动折叠归并成一条高信噪比事件单。 |
| [quickwit-oss/quickwit](https://github.com/quickwit-oss/quickwit) | 11,887 | 648 | Rust | Apache-2.0 | 2026-12-23 | **基于 Rust + Tantivy 的云原生无状态海量日志/事件流搜索引擎**（Apache-2.0），数据直存低成本对象存储（S3/MinIO）即可亚秒级检索多年全量历史快讯与 Tick 日志。 |
| [Finb/Bark](https://github.com/Finb/Bark) | 9,827 | 792 | Swift | MIT | 2026-12-17 | 国内量化与极客圈口碑极佳的 **iOS 开源自定义推送服务**（MIT），支持关键告警穿透静音模式（Critical Alert）、分组折叠与一键跳回终端链接。 |
| [prometheus/alertmanager](https://github.com/prometheus/alertmanager) | 8,766 | 2,546 | Go | Apache-2.0 | 2026-12-19 | **业界最严谨的告警路由引擎**（Apache-2.0，Go）：核心精读其 **Grouping（同类合并）、Inhibition（高级别压制低级别）与 Silencing（静默窗口）**状态机，彻底解决极端行情时的手机轰炸。 |
| [songquanpeng/message-pusher](https://github.com/songquanpeng/message-pusher) | 3,895 | 533 | JavaScript | MIT | 2025-11-22 | Go 单可执行文件搭建的自托管多渠道推送中台（MIT），原生深度适配**微信测试号、企业微信、飞书、钉钉、Bark、邮件与 Webhook**，支持 Markdown 研报卡片推送。 |
| [easychen/wecomchan](https://github.com/easychen/wecomchan) | 1,767 | 283 | Go | MIT | 2024-07-30 | 极简零成本将自研交易/舆情监控告警通过企业微信通道直推个人微信的开源实现（MIT），在国内实战环境稳定性极高。 |
| [containrrr/shoutrrr](https://github.com/containrrr/shoutrrr) | 1,742 | 107 | Go | MIT | 2026-12-01 | Go 语言生态的「Apprise」（MIT），适合 Go 编写的行情/舆情监控守护进程原生内嵌多平台通知能力。 |

---

## 三、关键情报工程组件横向选型矩阵

### 3.1 新闻/公告采集与正文去噪提取工具对比

| 采集场景 | 首选推荐（本期新增） | 协议 | 核心优势与适用边界 |
| --- | --- | --- | --- |
| **部委/央行/交易所官网公告监测** | `dgtlmoon/changedetection.io` + `RSS-Bridge/rss-bridge` | Apache-2.0 / Unlicense | 对无 RSS、无 API 的权威政府/交易所公告页做定时 Diff 检测，变化即推 Webhook |
| **高吞吐标准 RSS/Atom 底座** | `miniflux/v2`（Go）/ `FreshRSS/FreshRSS` | Apache-2.0 / AGPL-3.0 | 几百上千路全球财经信源低内存并发拉取，内置 ETag 增量缓存减少封 IP |
| **新闻网页正文与日期高保真提纯** | `adbar/trafilatura` / `jina-ai/reader` / `mozilla/readability` | Apache-2.0 | 准确率显著高于老旧规则抓取，精准剥离侧边栏热榜防无关词汇污染情感模型 |
| **动态渲染/强交互页面与 AI 抽取** | `unclecode/crawl4ai` / `D4Vinci/Scrapling` / `browserbase/stagehand` | Apache-2.0 / BSD / MIT | 兼顾动态 JS 渲染、网站改版自适应重定位与 Pydantic/Zod 结构化字段抽取 |
| **低成本多引擎全网新闻深搜** | `searxng/searxng`（自托管元搜索） | AGPL-3.0 | 并行聚合 70+ 搜索引擎，作为 Tavily/Brave 付费搜索 API 的极佳零成本自托管替代 |

---

### 3.2 金融舆情去重、实体识别与定向情感分析（ABSA）流水线选型

| 处理阶段 | 轻量单机极速方案 | 工业/高精度方案 | 解决的真实痛点 |
| --- | --- | --- | --- |
| **1. 语种识别与垃圾初筛** | `facebookresearch/fastText` | `fastText` + 规则黑名单 | 亚毫秒区分中/英/日/欧/俄/阿语种，剔除软文广告与无信息量噪音 |
| **2. 多语种统一翻译** | `LibreTranslate/LibreTranslate`（本地离线） | 离线初翻 + P0 事件 LLM 精译 | 零 API 费批量读懂日本央行、欧洲央行、拉美矿区与中东能源媒体原文 |
| **3. 跨媒体洗稿近似去重** | `ekzhu/datasketch`（MinHash + LSH） | `datasketch` + `huggingface/sentence-transformers` 向量合并 | 将百条重复转载压缩为 1 条结构化事件，同时把转载家数沉淀为「热点共振能量」 |
| **4. 金融实体与标的映射** | `fxsjy/jieba`（自定义股票/期货词典）+ `urchade/GLiNER` | `hankcs/HanLP` / `PaddlePaddle/PaddleNLP`（UIE）+ `opensanctions` | 无需昂贵 LLM 调用即可在毫秒内精准识别涉及的上市公司、大宗商品、港口与受制裁主体 |
| **5. 定向多空极性与题材演化** | `songyouwei/ABSA-PyTorch` + `guillaume-be/rust-bert` | `ABSA` 粗筛 + `MaartenGr/BERTopic` 动态话题 + LLM 仅精析高能事件 | 区分同句对上下游不同标的的相反影响，并量化题材处于发酵初期还是拥挤末期 |

---

### 3.3 毫秒级快讯历史检索与告警防风暴路由对比

| 能力维度 | 轻量化单机首选 | 分布式/大规模团队首选 | 核心设计亮点 |
| --- | --- | --- | --- |
| **百万/亿级历史快讯搜索** | `quickwit-oss/tantivy`（嵌入式 Rust）或 `meilisearch/meilisearch` | `quickwit-oss/quickwit`（S3 直搜）或 `opensearch-project/OpenSearch` | `Tantivy` 零外部进程即可内嵌实现毫秒倒排检索；`Quickwit` 以极低对象存储成本秒查数年历史快讯 |
| **告警去重与防风暴路由** | `prometheus/alertmanager`（规则分组/抑制） | `keephq/keep`（AIOps 跨源关联折叠） | 杜绝盘中突发波动触发上百条重复轰炸，把同源事件与价格异动合并成单条高价值警报 |
| **全平台终端实时推送** | `caronc/apprise` + `Finb/Bark` / `binwiederhier/ntfy` | `songquanpeng/message-pusher` + 企业微信/飞书/钉钉/Telegram | 统一推送契约，关键 P0 黑天鹅告警支持穿透手机静音模式（Critical Alert） |
| **采集信源自身健康度监控** | `louislam/uptime-kuma` | `Uptime Kuma` + Prometheus 采集成功指标 | 防止某重要数据源悄悄改版或超时断流数日却无人察觉，守住情报链路“不盲区” |

---

## 四、高价值源码精读清单与舆情工程五大避坑红线

### 4.1 值得优先精读源码的 8 个情报工程标杆

1. **`obsei/obsei`**（1,462 ⭐）—— 极其干净的 `Observer → Analyzer → Informer` 三段式解耦架构，是重构任意舆情监控系统的最佳抽象模板。
2. **`adbar/trafilatura`**（7,371 ⭐）—— 精读其多启发式网页正文识别、发布时间抽取（`htmldate`）与去噪回退机制，彻底告别脆性 XPath 爬虫。
3. **`ekzhu/datasketch`**（3,003 ⭐）—— 精读 `MinHashLSH` 增量索引，学会如何在内存常数开销下实现每秒万级新闻流的近似去重与聚类。
4. **`urchade/GLiNER`**（4,393 ⭐）—— 精读其双向编码器零样本 NER 架构，看清为什么轻量专用模型在高频实体抽取上比大模型快 50 倍且更稳定。
5. **`MaartenGr/BERTopic`**（8,022 ⭐）—— 精读 `c-TF-IDF` 与 `topics_over_time` 动态主题演化算法，直接用于量化市场热点叙事生命周期。
6. **`dgtlmoon/changedetection.io`**（36,613 ⭐）—— 精读其网页快照 Diff、JSONPath/CSS 选择器过滤与降噪触发机制，用于打造零延迟官方政策/公告监控探针。
7. **`prometheus/alertmanager`**（8,766 ⭐）—— 精读其 `group_wait` / `group_interval` / `repeat_interval` 与 `inhibit_rules` 状态机，学会设计真正不打扰人的专业金融告警路由。
8. **`OpenCTI-Platform/opencti`**（10,678 ⭐）—— 精读其 STIX2 实体-关系-观测事件数据模型，将“新闻列表”升级为可追溯因果链的“事件知识图谱”。

### 4.2 市场消息与舆论监控五大工程避坑红线

1. **严格遵守数据采集法律与平台合规边界**：`MediaCrawler` 等针对国内重度私域/反爬社交平台的采集仓永久停更删库就是前车之鉴；生产系统必须以**官方公开公告、开放 RSS/Atom、官方/合规 API（如交易所官网、巨潮/SEC EDGAR、Reddit/X/Telegram 官方协议）与自托管元搜索**为主干，严禁抓取个人隐私数据或绕过付费墙转售内容。
2. **绝不直接用“原文发布时间”当作回测可见时间（PIT 红线）**：新闻爬虫抓到的文章发布时间常常被媒体事后修改（Update）或存在时区错误，用于策略回测的舆情数据库必须同时记录 **`published_at`（声称发布时间）与 `ingested_at`（系统真实捕获时间戳）**，回测一律以 `ingested_at` 为准，严防未来信息泄露。
3. **谨防“洗稿共振幻觉”与“垃圾水军刷屏”**：未经 MinHash 去重与信源权重分级（Tier-1 央行/交易所/官媒 > Tier-2 专业财经媒体 > Tier-3 社媒散户讨论）直接求情绪均值，会让情绪指标在无实质利好时剧烈误报。
4. **切忌把所有原始新闻全量喂给大语言模型**：95% 的日内快讯属于重复转载或低能噪音；必须采用**「`fastText` 过滤 → `MinHash` 去重合并 → `GLiNER`/`ABSA` 毫秒级粗筛 → 仅对高能量/涉及自选池/冲突分歧事件调用 DeepSeek 等大模型精析」**的四级漏斗，兼顾低延迟与极低 Token 成本。
5. **警惕强传染开源协议（AGPL-3.0 / GPL-3.0）**：本期中的 `Firecrawl`、`SearXNG`、`Folo`、`Glance`、`FreshRSS`、`LibreTranslate`、`Typesense`、`Crucix`、`Shadowbroker` 等采用 AGPL/GPL 协议；商业或闭源集成时应以**独立容器/微服务外部调用**方式保持边界隔离，代码级直接嵌入式集成优先选用 `MIT` / `Apache-2.0` / `BSD` 协议（如 `Crawl4AI`、`Trafilatura`、`Miniflux`、`Tantivy`、`GLiNER`、`BERTopic`、`Apprise`、`datasketch`）。

---

## 五、面向自研量化消息监控系统的 6 项直接增量升级方案

结合现有多源快讯引擎与事件星图架构（如 **QuantMatrix CN** 的 107 信源与三级漏斗体系），本期 101 个高星工程可直接带来 **6 项高确定性战力升级**：

1. **引入 `datasketch`（MinHash + LSH）亚毫秒洗稿聚合与「媒体共振度」因子**：在 107 路信源入库层自动合并跨媒体同源报道，将“被多少家不同权威级别媒体在 30 分钟内同时报道”直接转化为事件星图的节点能量与快讯共振标签。
2. **引入 `dgtlmoon/changedetection.io` 思路打造「部委/交易所公告变更 Diff 探针」**：对暂无稳定 RSS 的关键监管网站（发改委、商务部关税、能源局、交易所保证金调整公告页）做轻量化文本哈希变更监控，第一时间捕捉政策级 P0 催化。
3. **引入 `adbar/trafilatura` + `searxng/searxng` 增强「自选标的定向雷达」**：无需依赖昂贵付费搜索 Key，即可通过自托管元搜索 + `Trafilatura` 高保真正文提纯，为 DeepSeek 一页全景研报提供更干净完整的一手深度报道全文。
4. **引入 `urchade/GLiNER` + `ABSA` 理念升级零成本本地实体—定向极性抽取**：在 DeepSeek 开关关闭的本地确定性模式下，仍可精准区分同一条大宗商品/政策消息对上游资源股与下游制造股的相反多空方向。
5. **引入 `yt-dlp` + `faster-whisper / whisper.cpp` 开辟「发布会与业绩电话会实时语音转情报」通道**：支持粘贴 FOMC 发布会或上市公司业绩说明会音视频流链接，本地自动转写为带时间戳字幕并直接喂入事件星图与 Financial RAG 溯源。
6. **引入 `caronc/apprise` + `Alertmanager` 分组抑制逻辑升级智能预警推送**：一键打通飞书、钉钉、企业微信、Bark、ntfy 与 Telegram 全渠道直推，同时用分组/冷静期/高优先级抑制机制彻底杜绝极端行情下的消息轰炸。
