# 2026 开源量化交易、金融分析与量化策略高 Star 代表性项目全景调研报告（深度扩充版）

> **调研日期**：2026-12-22
> **数据来源**：GitHub REST Search API 多轮全网采集 + Google 检索交叉核验
> **收录规模**：从 300+ 候选仓库中剔除无关/噪音项目，精选 **244 个**（主表 **238 个** + 关联姊妹仓 6 个）覆盖量化全生命周期与相邻金融工程领域的高 Star 及标杆开源项目，按 **14 大专业赛道**系统拆解
> **阅读提示**：本文所有 Star / Fork / 最近更新日期均为 **2026-12-22 当日实时核验数据**；对于高 Star 但已停更/归档、采用强传染开源协议（AGPL/GPL）或仅适合研究示范的项目，均已明确标注，方便广泛阅读源码与架构选型。

---

## 目录

- [一、全局概览与核心趋势总结](#一全局概览与核心趋势总结)
  - [1.1 跨赛道 Top 25 全景速览榜](#11-跨赛道-top-25-全景速览榜)
  - [1.2 现代开源量化与金融工程全景生态图谱](#12-现代开源量化与金融工程全景生态图谱)
  - [1.3 2025–2026 开源量化六大结构性趋势](#13-20252026-开源量化六大结构性趋势)
- [二、14 大专业赛道全景盘点（244 个精选项目）](#二14-大专业赛道全景盘点244-个精选项目)
  - [赛道 1：AI 量化研究平台、自动因子挖掘、金融强化学习与基础大模型](#赛道-1ai-量化研究平台自动因子挖掘金融强化学习与基础大模型)
  - [赛道 2：LLM 多 Agent 投研决策、自托管 AI 交易工作台与 MCP / Skills 生态](#赛道-2llm-多-agent-投研决策自托管-ai-交易工作台与-mcp--skills-生态)
  - [赛道 3：全功能量化回测与算法交易引擎](#赛道-3全功能量化回测与算法交易引擎)
  - [赛道 4：低延迟交易底层、撮合引擎、限价订单簿与 FIX 协议](#赛道-4低延迟交易底层撮合引擎限价订单簿与-fix-协议)
  - [赛道 5：预测市场（Polymarket / Kalshi）、链上 MEV 与加密套利量化](#赛道-5预测市场polymarket--kalshi链上-mev-与加密套利量化)
  - [赛道 6：开源金融终端、投研工作站与金融图表可视化](#赛道-6开源金融终端投研工作站与金融图表可视化)
  - [赛道 7：多市场数据源、券商执行通道、基本面抓取与交易日历](#赛道-7多市场数据源券商执行通道基本面抓取与交易日历)
  - [赛道 8：金融时序数据库、列式计算与现代数据基础设施](#赛道-8金融时序数据库列式计算与现代数据基础设施)
  - [赛道 9：金融账本、复式记账与个人投资组合业绩核算](#赛道-9金融账本复式记账与个人投资组合业绩核算)
  - [赛道 10：计量经济学、波动率建模、时序预测、因果推断与特征工程](#赛道-10计量经济学波动率建模时序预测因果推断与特征工程)
  - [赛道 11：技术指标库、因子评估、经典量化策略与量化数学](#赛道-11技术指标库因子评估经典量化策略与量化数学)
  - [赛道 12：组合优化、风险管理、绩效归因与基本面财务分析](#赛道-12组合优化风险管理绩效归因与基本面财务分析)
  - [赛道 13：衍生品定价、固定收益与量化金融工程](#赛道-13衍生品定价固定收益与量化金融工程)
  - [赛道 14：系统化教材代码、经典研究笔记与 Awesome 资源索引](#赛道-14系统化教材代码经典研究笔记与-awesome-资源索引)
- [三、核心技术栈横向对比矩阵](#三核心技术栈横向对比矩阵)
  - [3.1 主流回测与执行引擎架构权衡矩阵](#31-主流回测与执行引擎架构权衡矩阵)
  - [3.2 新一代 AI 金融/量化项目架构模式对比](#32-新一代-ai-金融量化项目架构模式对比)
  - [3.3 组合优化与风控库选型对比](#33-组合优化与风控库选型对比)
  - [3.4 金融数据存储引擎按量级选型表](#34-金融数据存储引擎按量级选型表)
- [四、源码架构精读地图（按设计思想拓宽工程视野）](#四源码架构精读地图按设计思想拓宽工程视野)
- [五、选型避坑指南与工程红线](#五选型避坑指南与工程红线)
- [六、面向不同目标的分层学习路线与参考技术栈](#六面向不同目标的分层学习路线与参考技术栈)
- [七、总结](#七总结)

---

## 一、全局概览与核心趋势总结

### 1.1 跨赛道 Top 25 全景速览榜

| 排名 | 项目 | Star | Fork | 主语言 | 协议 | 最近更新 | 所属赛道 | 一句话核心价值 |
| ---: | --- | ---: | ---: | --- | --- | --- | --- | --- |
| 1 | [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 127,031 | 24,232 | TypeScript | Apache-2.0 | 2026-12-15 | AI 多 Agent 投研 | 模拟机构交易室（分析师/多空辩论/风控/交易员）的多 Agent 金融研究框架 |
| 2 | [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78,451 | 60,313 | Python | MIT | 2026-12-21 | AI 投研助手 | 零成本定时运行的多市场股票智能分析、决策看板与多渠道自动推送系统 |
| 3 | [openbq-org/OpenBB](https://github.com/openbq-org/OpenBB) | 76,753 | 8,055 | Python | 自定义 | 2026-11-29 | 金融数据终端 | 面向分析师、宽客与 AI Agent 的模块化开源金融数据底座（原 OpenBB-finance） |
| 4 | [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 65,228 | 11,446 | Python | MIT | 2026-12-08 | AI 多 Agent 投研 | 多位投资大师人设 + 估值/情绪/技术 Agent 协同选股与模拟回测教学框架 |
| 5 | [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) | 58,188 | 11,981 | Python | GPL-3.0 | 2026-12-22 | 回测与交易引擎 | 生态最成熟的开源加密策略/回测/超参优化/实盘一体机，内置 FreqAI 自适应 ML |
| 6 | [ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse) | 51,680 | 9,513 | C++ | Apache-2.0 | 2026-12-22 | 列式分析数据库 | 机构高频与全市场海量 Tick/订单簿分析最常用的分布式列式 OLAP 引擎 |
| 7 | [microsoft/qlib](https://github.com/microsoft/qlib) | 51,300 | 8,108 | Python | MIT | 2026-12-09 | AI 量化研究平台 | 微软开源的工业级 AI 量化研究平台，覆盖 Alpha 因子、时序建模、组合优化与回测 |
| 8 | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | 50,479 | 8,287 | Python | MIT | 2026-04-13 | 金融基础大模型 | 清华开源的金融 K 线基础大模型（120 亿+ 条全球 45 交易所 K 线预训练） |
| 9 | [vnpy/vnpy](https://github.com/vnpy/vnpy) | 46,833 | 12,671 | Python | MIT | 2026-12-21 | 回测与交易引擎 | 国内最主流的 Python 事件驱动量化交易平台，覆盖 CTA、多因子与国内多柜台实盘 |
| 10 | [ccxt/ccxt](https://github.com/ccxt/ccxt) | 45,316 | 9,067 | Python/TS | MIT | 2026-12-21 | 数据与交易通道 | 统一封装 100+ 加密货币交易所与预测市场 API 的多语言标准连接库 |
| 11 | [duckdb/duckdb](https://github.com/duckdb/duckdb) | 44,249 | 4,390 | C++ | MIT | 2026-12-21 | 分析存储引擎 | 进程内列式 SQL 分析引擎，与 Parquet 搭配成为本地量化研究数据底座首选 |
| 12 | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 42,010 | 6,724 | Python | MIT | 2026-12-22 | AI 交易工作台 | 港大出品的 Agent-Native 个人量化交易工作台，融合 MCP、Alpha Zoo 与证据绑定回测 |
| 13 | [pola-rs/polars](https://github.com/pola-rs/polars) | 40,847 | 3,335 | Rust | MIT | 2026-12-22 | 分析计算引擎 | Rust 编写的多线程列式 DataFrame 引擎，在金融特征工程与因子计算中快速替代 Pandas |
| 14 | [google-research/timesfm](https://github.com/google-research/timesfm) | 36,600 | 3,634 | Python | Apache-2.0 | 2026-12-17 | 时序基础大模型 | Google 开源的通用时间序列预测基础模型，常用于金融零样本/微调预测基线对照 |
| 15 | [Fincept-Corporation/FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal) | 34,957 | 4,992 | C++ | AGPL-3.0 | 2026-12-17 | 金融终端 | C++20 + Qt6 原生桌面 + 嵌入式 Python/QuantLib 的现代开源金融分析终端 |
| 16 | [hsliuping/TradingAgents-CN](https://github.com/hsliuping/TradingAgents-CN) | 33,387 | 6,915 | Python | 自定义 | 2026-12-02 | AI 多 Agent 投研 | TradingAgents 中文社区深度增强版，适配 A 股/港股/美股与国产大模型生态 |
| 17 | [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | 32,540 | 4,521 | Rust | LGPL-3.0 | 2026-12-22 | 回测与交易引擎 | Rust 原生内核 + Python API 的新一代高性能事件驱动量化引擎，严格回测实盘同构 |
| 18 | [influxdata/influxdb](https://github.com/influxdata/influxdb) | 31,899 | 3,786 | Rust | Apache-2.0 | 2026-12-21 | 时序数据库 | Rust 重写底层存储引擎的经典实时指标与行情时序数据库 |
| 19 | [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) | 31,630 | 4,630 | Markdown | 未声明 | 2026-12-22 | 资源索引 | 量化金融领域最具影响力的跨语言开源库、工具与学习资料总目录 |
| 20 | [dmlc/xgboost](https://github.com/dmlc/xgboost) | 29,126 | 9,030 | C++ | Apache-2.0 | 2026-12-22 | 表格因子建模 | 横截面多因子排序与金融表格特征预测的工业级梯度提升树核心引擎 |
| 21 | [virattt/dexter](https://github.com/virattt/dexter) | 28,098 | 3,475 | TypeScript | 未声明 | 2026-09-23 | AI 投研 Agent | 专注于深度公司基本面与财报拆解的自主金融研究 Agent |
| 22 | [ranaroussi/yfinance](https://github.com/ranaroussi/yfinance) | 26,223 | 3,551 | Python | Apache-2.0 | 2026-12-19 | 行情数据源 | 全球使用最广泛的 Yahoo Finance 免费行情与基础公司信息 Python 接口 |
| 23 | [taosdata/TDengine](https://github.com/taosdata/TDengine) | 25,228 | 5,013 | C | AGPL-3.0 | 2026-12-22 | 时序数据库 | 超级表模型的高压缩、高吞吐时序数据库，广泛用于海量 Tick/分钟线存储 |
| 24 | [plotly/dash](https://github.com/plotly/dash) | 24,553 | 2,373 | Python | MIT | 2026-12-21 | 投研看板 | 华尔街投行与对冲基金常用的纯 Python 交互式金融看板应用框架 |
| 25 | [timescale/timescaledb](https://github.com/timescale/timescaledb) | 23,995 | 1,199 | C | 自定义 | 2026-12-20 | 时序数据库 | 基于 PostgreSQL 的时序数据库扩展，兼顾标准关系 SQL 与时序分区聚合 |

> 紧随其后的核心基石项目：`mementum/backtrader`（23,962 ⭐，停更）、`akfamily/akshare`（23,843 ⭐）、`HKUDS/AI-Trader`（23,698 ⭐）、`QuantConnect/Lean`（23,129 ⭐）、`stefan-jansen/machine-learning-for-trading`（22,649 ⭐）、`Open-Dev-Society/OpenStock`（22,597 ⭐）、`AI4Finance-Foundation/FinGPT`（21,841 ⭐）、`hummingbot/hummingbot`（21,831 ⭐）、`LMAX-Exchange/disruptor`（18,519 ⭐）、`tradingview/lightweight-charts`（18,425 ⭐）、`tigerbeetle/tigerbeetle`（17,648 ⭐）、`questdb/questdb`（17,610 ⭐）、`microsoft/RD-Agent`（15,861 ⭐）。

---

### 1.2 现代开源量化与金融工程全景生态图谱

```mermaid
flowchart TD
    A["1. 行情与另类数据接入<br/>OpenBB / AKShare / yfinance / CCXT / EdgarTools / 同花顺API / FRED / Databento"] --> B["2. 列式存储与时序数据底座<br/>Parquet + DuckDB / Polars / Arrow / DataFusion / ArcticDB / QuestDB / ClickHouse"]
    B --> C1["3A. 统计/计量/指标与因子研究<br/>TA-Lib / statsmodels / arch(GARCH) / Nixtla / DoWhy / Alphalens / tsfresh"]
    B --> C2["3B. AI 研发闭环与金融大模型<br/>Qlib + RD-Agent / AlphaGPT / Kronos / XGBoost / FinRL / TradingAgents + MCP"]
    C1 --> D1["4A. 向量化/组合/样本外研究<br/>vectorbt / bt / PyBroker(Walk-Forward) / Optuna"]
    C2 --> D1
    D1 --> D2["4B. 组合权重优化与风控<br/>skfolio(Purged CV) / Riskfolio-Lib / PyPortfolioOpt / cvxportfolio"]
    D2 --> E["5. 绩效归因、账本与终端可视化<br/>QuantStats / Lightweight Charts / Portfolio Performance / TigerBeetle / Beancount / FinceptTerminal"]
    D2 --> F["6. 事件驱动高精度仿真与实盘<br/>NautilusTrader / Lean / vnpy / Freqtrade / Hummingbot / hftbacktest / QuantDinger"]
    F --> G["7. 低延迟通道与交易所/券商执行<br/>Disruptor / Aeron / Chronicle / QuickFIX / exchange-core / ib_async / alpaca-py / PMXT"]
```

---

### 1.3 2025–2026 开源量化六大结构性趋势

1. **「Rust / C++ / Zig 系统内核 + Python 策略胶水」成为不可逆的架构主流**
   从行情计算（`Polars`、`DataFusion`）、事件驱动引擎（`NautilusTrader`、`hftbacktest`、`akquant`、`hikyuu`、`czsc`）、订单簿/撮合（`OrderBook-rs`、`LiquiBook`、`exchange-core`）到金融账本（`TigerBeetle` Zig），底层全面向零拷贝、无 GC 抖动、内存安全演进，上层保留 Python/TypeScript 研究与交互优势。
2. **「Parquet + Arrow + DuckDB / Polars / ArcticDB」重塑投研数据栈**
   以 `Apache Arrow` 为内存通用格式、`Parquet` 为落盘格式、`DuckDB` / `Polars` 为进程内计算引擎的零运维架构统治个人与中小团队；海量 Tick 与多版本研究则由 `QuestDB`、`ClickHouse` 与对冲基金 Man Group 开源的 `ArcticDB` 承接。
3. **金融 AI 清晰分化为四条互补路线**
   - **多 Agent 投研辩论与研报编排**：`TradingAgents` / `TradingAgents-CN` / `ai-hedge-fund` / `dexter` / `FinRobot`
   - **自动化因子/策略研发闭环**：`microsoft/RD-Agent` + `Qlib` / `AlphaGPT` / `QuantaAlpha` / `QuantMind`
   - **金融专用时序基础大模型**：清华 `Kronos`（50.5k ⭐，120 亿条 K 线预训练），对比通用时序大模型 `TimesFM` / `Chronos`
   - **AI 交易竞技场与评估基准**：`HKUDS/AI-Trader`（23.7k ⭐）、`nof0`（复刻 Alpha Arena）
4. **MCP 与 Agent Skills 成为金融工具标准化协议层**
   上至券商与数据商官方（如 `Hithink-Tech-Org/Financial-API` 同花顺官方 MCP、`longbridge-terminal`、`kraken-cli`），下至开源工具库（`FinanceToolkit`、`Vibe-Trading`、`tradingmcp`、`digital-oracle`、`quantskills`、`UZI-Skill`），都在将确定性的行情、财报、因子、回测接口直接封装为 MCP / Skills 供通用 Agent 调用。
5. **预测市场（Prediction Markets）成为全新开源量化蓝海**
   随着 Polymarket、Kalshi 流动性激增，围绕二元互补套利（YES+NO < $1）、多结果套利、跨平台套利、概率做市与事件驱动回测涌现出完整开源生态（`pmxt`、`prediction-market-analysis`、`prediction-market-backtesting`、`poly-maker`、`CloddsBot`、`Polymarket_data`）。
6. **金融账本与复式记账思想反哺量化系统设计**
   越来越多自研量化/财富平台开始借鉴 `TigerBeetle`（确定性仿真测试与严格账本不变式）、`Beancount`（纯文本多币种成本核算）、`Formance Ledger`（可编程资金流 DSL）和 `Portfolio Performance`（精确 TWR/IRR 归因），从源头消灭回测/实盘中的资金对账偏差。

---

## 二、14 大专业赛道全景盘点（244 个精选项目）

### 赛道 1：AI 量化研究平台、自动因子挖掘、金融强化学习与基础大模型

本赛道聚焦**工业级 ML/DL/RL 量化研究基础设施、自动化因子演化闭环及金融专用/通用时序基础大模型**（共 18 个）。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [microsoft/qlib](https://github.com/microsoft/qlib) | 51,300 | 8,108 | Python | MIT | 2026-12-09 | **AI 量化研究工业标杆**。二进制高效缓存、表达式因子引擎（Alpha158/360）、滚动训练、LightGBM/深度时序模型、组合优化与嵌套执行回测全栈闭环。 |
| [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | 50,479 | 8,287 | Python | MIT | 2026-04-13 | **金融 K 线基础大模型**（清华）。45 家全球交易所 120 亿+ 条 K 线预训练，层级 VQ Tokenizer + Decoder-only Transformer，可零样本预测或抽表征接入 Qlib。 |
| [google-research/timesfm](https://github.com/google-research/timesfm) | 36,600 | 3,634 | Python | Apache-2.0 | 2026-12-17 | Google 通用时间序列基础模型，常作为金融波动率/收益率零样本预测与微调基线。 |
| [AI4Finance-Foundation/FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | 21,841 | 3,090 | Python/NB | MIT | 2026-12-15 | 开源金融大语言模型生态，提供金融语料清洗、LoRA 微调、情感分析与研报评测基准。 |
| [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) | 17,370 | 3,697 | Python/NB | MIT | 2026-12-15 | 金融深度强化学习（DRL）开山框架，提供 Gym 交易环境及 PPO/A2C/DDPG/SAC/TD3 实现。 |
| [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) | 15,861 | 2,162 | Python | MIT | 2026-12-10 | **自动化量化 R&D 闭环标杆**。`RD-Agent(Q)` 以「文献/假设生成 → 代码实现 → Qlib 回测反馈 → 迭代演化」闭环自动挖掘因子与模型。 |
| [tensortrade-org/tensortrade](https://github.com/tensortrade-org/tensortrade) | 7,376 | 1,353 | Python | Apache-2.0 | 2026-02-19 | 高度模块化的强化学习交易框架，清晰抽象了特征管线（Stream）、动作空间、奖励方案与组合账本。 |
| [amazon-science/chronos-forecasting](https://github.com/amazon-science/chronos-forecasting) | 6,607 | 814 | Python | Apache-2.0 | 2026-12-21 | Amazon 开源概率型时序基础模型，直接输出分位数预测分布，适合风险区间与尾部波动率建模。 |
| [hudson-and-thames/mlfinlab](https://github.com/hudson-and-thames/mlfinlab) | 4,991 | 1,290 | Python | 自定义 | 2023-10-02 | 《金融机器学习进阶》(AFML) 核心算法实现参考（三重障碍标签、分数阶差分、元标签、Purged K-Fold）。*注：开源版停更，仅作算法参考。* |
| [AI4Finance-Foundation/FinRL-Trading](https://github.com/AI4Finance-Foundation/FinRL-Trading) | 4,048 | 1,161 | Python | Apache-2.0 | 2026-09-18 | FinRL-X：面向实盘与研究的 AI-Native 模块化量化交易基础设施。 |
| [imbue-bit/AlphaGPT](https://github.com/imbue-bit/AlphaGPT) | 3,367 | 3,278 | Python | Apache-2.0 | 2026-06-12 | **开源自动因子工厂**（近 1:1 高 Fork 比），结合深度强化学习与符号表达式自动生成与筛选量价 Alpha 因子。 |
| [TradeMaster-NTU/TradeMaster](https://github.com/TradeMaster-NTU/TradeMaster) | 3,160 | 570 | Python | Apache-2.0 | 2025-06-04 | 南洋理工大学出品的强化学习量化全栈平台，覆盖算法交易、组合管理、订单执行与做市四大任务，附市场状态（Regime）划分工具。 |
| [AminHP/gym-anytrading](https://github.com/AminHP/gym-anytrading) | 2,391 | 474 | Python | MIT | 2024-03-14 | OpenAI Gym 官方认可的极简股票与外汇 RL 交易环境，源码短小精悍，非常适合二次改造 RL 仿真器。 |
| [ProsusAI/finBERT](https://github.com/ProsusAI/finBERT) | 2,312 | 551 | Python/NB | Apache-2.0 | 2026-10-12 | 金融新闻/公告情感分类轻量 BERT 标杆，低成本大批量构造每日情绪因子的经典方案。 |
| [AI4Finance-Foundation/FinRL-Meta](https://github.com/AI4Finance-Foundation/FinRL-Meta) | 1,976 | 757 | Python | MIT | 2026-12-08 | FinRL 配套的多市场动态数据集与高保真市场仿真环境库（含订单簿与多资产场景）。 |
| [QuantaAlpha/QuantaAlpha](https://github.com/QuantaAlpha/QuantaAlpha) | 1,736 | 327 | Python | 未声明 | 2026-06-29 | 融合 LLM 语义推理与进化搜索算法（Evolutionary Search）的自动化量化因子发现框架。 |
| [FinHackCN/finhack](https://github.com/FinHackCN/finhack) | 1,282 | 234 | Python | GPL-3.0 | 2026-12-21 | 中文可扩展 AI 量化框架，串联数据采集、因子计算/挖掘/分析、ML 训练、回测与实盘全流程。 |
| [jankrepl/deepdow](https://github.com/jankrepl/deepdow) | 1,207 | 172 | Python | Apache-2.0 | 2024-01-24 | PyTorch + 可微凸优化层（`cvxpylayers`）端到端深度学习组合优化，直接以夏普/回撤为损失函数反向传播。 |

---

### 赛道 2：LLM 多 Agent 投研决策、自托管 AI 交易工作台与 MCP / Skills 生态

这是 2025–2026 年热度最高、产品形态最丰富的赛道（共 31 个），涵盖多角色投研框架、AI 交易竞技场、桌面/Web 自托管工作台与面向 Coding Agent 的 MCP / Skills 生态。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 127,031 | 24,232 | TypeScript | Apache-2.0 | 2026-12-15 | **全球 Star 最高金融多 Agent 框架**。模拟机构交易室：基本面/技术/新闻/情绪分析师 → 多空对抗辩论 → 交易员与风控经理裁决。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78,451 | 60,313 | Python | MIT | 2026-12-21 | 现象级个人投研助手（超 6 万 Fork）。多源行情+筹码+新闻聚合、结构化打分看板，支持 GitHub Actions 零服务器成本定时运行与多渠道推送。 |
| [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 65,228 | 11,446 | Python | MIT | 2026-12-08 | 模拟巴菲特/格雷厄姆/木头姐/德鲁肯米勒等多大师视角的教学向 AI 对冲基金，含模拟回测回放。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 42,010 | 6,724 | Python | MIT | 2026-12-22 | **Agent-Native 个人交易工作台标杆**。FastAPI + React + MCP + Alpha Zoo，首创 **Evidence-State Binding** 强绑定数据快照、参数与回测证据链防漂移。 |
| [hsliuping/TradingAgents-CN](https://github.com/hsliuping/TradingAgents-CN) | 33,387 | 6,915 | Python | 自定义 | 2026-12-02 | TradingAgents 中文深度增强版，深度适配 A 股/港股/美股数据接口、国产大模型（DeepSeek/Qwen 等）与中文 Web 投研界面。 |
| [virattt/dexter](https://github.com/virattt/dexter) | 28,098 | 3,475 | TypeScript | 未声明 | 2026-09-23 | 专注深度公司基本面拆解的自主财务研究 Agent，擅长多步任务规划、财报拉取与自我交叉校验。 |
| [HKUDS/AI-Trader](https://github.com/HKUDS/AI-Trader) | 23,698 | 3,546 | Python | 未声明 | 2026-12-20 | 港大推出的 100% 全自动 Agent-Native 交易基准与实证平台，适合研究纯 Agent 交易决策的严谨评测方法。 |
| [UFund-Me/Qbot](https://github.com/UFund-Me/Qbot) | 18,950 | 2,635 | Python/NB | MIT | 2026-03-11 | 本地部署 AI 自动量化投研平台，覆盖多因子、ML/DL 策略、可视化界面与多数据源整合。 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,532 | 2,533 | HTML/MD | MIT | 2026-12-21 | 面向 Claude Code / Codex 的价值投资多 Agent 尽调框架（巴菲特、芒格、段永平、李录四大师方法论并行研究）。 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,609 | 2,978 | Python | Apache-2.0 | 2026-12-21 | **偏生产架构的自托管 Agentic Trading OS**。PG（租约/Fencing Token）+ Kafka + Redis + 多隔离 Worker 微服务，兼顾 AI 研究与实盘并发安全。 |
| [NoFxAiOS/nofx](https://github.com/NoFxAiOS/nofx) | 13,464 | 3,094 | Go | AGPL-3.0 | 2026-12-18 | Go 编写的跨市场（美股、商品、外汇、加密）AI 交易终端助手。 |
| [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) | 12,942 | 3,156 | Python | MIT | 2026-10-20 | 11 套面向 Claude 的日内交易分析 Skills（图表扫描、新闻追踪、入场/离场复盘）。 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) | 11,080 | 1,800 | Python | Apache-2.0 | 2026-03-09 | 社区驱动的金融多 Agent 应用平台，提供插件化的投研与研报工作流编排。 |
| [shy3130/tick-stock-panel](https://github.com/shy3130/tick-stock-panel) | 9,279 | 2,283 | Python | MIT | 2026-12-21 | 自托管、零运维的 A 股插件化「自建策略 + 监控 + 回测 + LLM 策略定制与复盘」工作台。 |
| [AI4Finance-Foundation/FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | 8,633 | 1,462 | Python | Apache-2.0 | 2026-12-15 | 专注自动化股权研究、年报解析与专业机构级投研备忘录生成的多模态 AI Agent 平台。 |
| [ArvinLovegood/go-stock](https://github.com/ArvinLovegood/go-stock) | 8,467 | 1,476 | Go | GPL-3.0 | 2026-12-22 | Go 桌面端 LLM 股票智能分析工作台：覆盖 A/港/美/ETF/合约 K 线、15 路买卖点预警、本地 RAG 知识库与提示词回测。 |
| [wbh604/UZI-Skill](https://github.com/wbh604/UZI-Skill) | 7,861 | 1,093 | Python | MIT | 2026-12-21 | 面向 AI Agent 的游资与机构投研 Skills 集合（22 维数据 × 180 条量化规则 × 17 种机构分析法，覆盖 A/港/美股）。 |
| [The-Swarm-Corporation/AutoHedge](https://github.com/The-Swarm-Corporation/AutoHedge) | 6,825 | 991 | Python | MIT | 2026-05-11 | 基于 Swarm 多智能体架构构建的自动化对冲基金原型（总监/量化/风控/执行协同）。 |
| [atilaahmettaner/tradingmcp](https://github.com/atilaahmettaner/tradingmcp) | 5,423 | 1,045 | Python | MIT | 2026-12-06 | 面向 AI 助手的金融市场分析 MCP Server：封装报价、期权、Smart Money 结构与 Walk-Forward 检验工具。 |
| [simonlin1212/Vibe-Research](https://github.com/simonlin1212/Vibe-Research) | 4,339 | 802 | TypeScript | MIT | 2026-12-19 | A/美/港股一体化投研工作台（216 数据端点，自选持仓、每日复盘、产业研究、研报库与回测），原生适配 Claude Code / Codex。 |
| [AlphaGBM/skills](https://github.com/AlphaGBM/skills) | 3,501 | 383 | Python | MIT | 2026-12-19 | 面向 Coding Agent 的开源股票分析、期权研究与财报尽调 Skills 套件。 |
| [0xemmkty/QuantMuse](https://github.com/0xemmkty/QuantMuse) | 3,089 | 630 | Python | MIT | 2025-07-29 | 结合 AI 分析、实时数据处理与策略管理的综合量化研究系统。 |
| [Alpha-Dojo/DojoAgents](https://github.com/Alpha-Dojo/DojoAgents) | 2,991 | 352 | Python | Apache-2.0 | 2026-12-18 | 全市场个人投资 AI Copilot，整合多源信息聚合与研究助手工作流。 |
| [quantskills/quantskills](https://github.com/quantskills/quantskills) | 2,959 | 357 | JavaScript | 未声明 | 2026-12-22 | 面向 AI Agent 的开源量化 Skill & Agent 生态全景导航（数据→因子→回测→风控→自动化）。 |
| [wquguru/nof0](https://github.com/wquguru/nof0) | 2,765 | 428 | Go | 未声明 | 2025-12-07 | **开源 AI 交易竞技场**（复刻 NOF1 Alpha Arena），用于在同一市场基准下横向对比不同大模型/提示词的交易收益与回撤表现。 |
| [guy-hartstein/company-research-agent](https://github.com/guy-hartstein/company-research-agent) | 2,332 | 323 | Python | Apache-2.0 | 2026-12-16 | 基于 LangGraph + Tavily 的企业深度尽调研究 Agent，适合借鉴来源引用与多步深度检索编排。 |
| [jundizhou/easy-stock](https://github.com/jundizhou/easy-stock) | 2,148 | 263 | Go | 自定义 | 2026-12-20 | Go 编写的轻量级 A 股 AI 投研助手。 |
| [qusong0627/QuantMind](https://github.com/qusong0627/QuantMind) | 2,128 | 489 | Python | AGPL-3.0 | 2026-12-21 | 深度集成微软 Qlib + RD-Agent 因子演化 + QuantBot 工作台的开源 AI 原生多市场量化交易平台。 |
| [DemonDamon/FinnewsHunter](https://github.com/DemonDamon/FinnewsHunter) | 1,527 | 350 | Python | Apache-2.0 | 2026-12-14 | 多 Agent 实时金融新闻舆情情报捕获、归因与事件分析平台。 |
| [komako-workshop/digital-oracle](https://github.com/komako-workshop/digital-oracle) | 1,070 | 205 | Python | MIT | 2026-12-22 | “不读新闻，读市场价格”——开源宏观与真实世界资产价格图谱 + 零依赖 MCP Server。 |
| [Open-Finance-Lab/AgenticTrading](https://github.com/Open-Finance-Lab/AgenticTrading) | 935 | 190 | Python | 自定义 | 2026-11-24 | 学术与开源社区推动的 Agentic Trading 研究与评测框架。 |

---

### 赛道 3：全功能量化回测与算法交易引擎

#### 3.1 机构级 / 多资产 / 高性能事件驱动与实盘引擎（14 个）

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) | 58,188 | 11,981 | Python | GPL-3.0 | 2026-12-22 | **加密量化实盘最成熟项目**。内置回测、Optuna 超参优化、模拟盘、Telegram/WebUI 与 **FreqAI** 自适应在线训练，工程完备度极高。 |
| [vnpy/vnpy](https://github.com/vnpy/vnpy) | 46,833 | 12,671 | Python | MIT | 2026-12-21 | **国内量化生态事实标准**。EventEngine + Gateway + App 模块化设计，全面对接 CTP、QMT、IBKR 等（其 CTA 模块 [vnpy_ctastrategy](https://github.com/vnpy/vnpy_ctastrategy) 独立清晰）。 |
| [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | 32,540 | 4,521 | Rust/Python | LGPL-3.0 | 2026-12-22 | **新一代高性能事件驱动标杆**。Rust 原生内核 + Python API，纳秒精度，严格保证**回测/沙箱/实盘 100% 同一套代码**，支持加密/外汇/股票/期货。 |
| [QuantConnect/Lean](https://github.com/QuantConnect/Lean) | 23,128 | 5,552 | C#/Python | Apache-2.0 | 2026-12-22 | **机构级开源多资产引擎**。点时数据、复杂公司行为（分红/拆股/退市/并购）、期权链撮合、保证金与滑点模型、四段式算法框架均为教科书级。 |
| [hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) | 21,836 | 5,238 | Python/Cython | Apache-2.0 | 2026-12-17 | **做市与跨所套利标杆**。支持数十家 CEX/DEX，重点学习盘口挂单做市（Avellaneda-Stoikov）、库存偏移风控与异步撤改单管理。 |
| [StockSharp/StockSharp](https://github.com/StockSharp/StockSharp) | 11,294 | 2,345 | C# | 自定义 | 2026-12-19 | .NET 生态跨市场算法交易平台，含图形化策略搭建器与海量海外/俄/欧券商连接器。 |
| [ricequant/rqalpha](https://github.com/ricequant/rqalpha) | 6,942 | 1,807 | Python | 自定义 | 2026-12-22 | 米筐开源的可扩展多资产回测与实盘框架，其 **Mod 插件化扩展机制** 非常值得做插件平台时精读。 |
| [wondertrader/wondertrader](https://github.com/wondertrader/wondertrader) | 6,487 | 1,204 | C++ | MIT | 2026-09-01 | 全自研 C++ 高性能研发交易一站式框架（支持 Python 封装），面向低延迟 CTA、HFT 与组合风控。 |
| [nkaz001/hftbacktest](https://github.com/nkaz001/hftbacktest) | 5,262 | 1,001 | Rust/Python | MIT | 2025-12-23 | **高频做市回测必看**。基于全量 Tick/L2 订单簿，精确建模限价单队列排队位置与网络/撮合双边延迟。 |
| [fasiondog/hikyuu](https://github.com/fasiondog/hikyuu) | 3,882 | 898 | C++/Python | Apache-2.0 | 2026-12-21 | C++ 内核驱动的极速回测框架，强调严格的财务账本语义、除权除息与涨跌停约束，秒级跑通全市场校验。 |
| [akfamily/akquant](https://github.com/akfamily/akquant) | 2,732 | 368 | Rust/Python | MIT | 2026-12-22 | AKShare 团队推出的 Rust+Python 高性能量化回测与交易框架，轻量且与国内数据源生态契合。 |
| [barter-rs/barter-rs](https://github.com/barter-rs/barter-rs) | 2,407 | 394 | Rust | MIT | 2026-08-24 | 纯 Rust 事件驱动回测与实盘交易框架，强类型事件流设计极具 Rust 工程美感。 |
| [Lumiwealth/lumibot](https://github.com/Lumiwealth/lumibot) | 2,338 | 455 | Python | GPL-3.0 | 2026-12-22 | 对 Python 开发者友好的多经纪商（IBKR/Alpaca/Polygon/Tradier）回测与实盘一体化框架，近期新增 AI Agent 交易集成。 |
| [blankly-finance/blankly](https://github.com/blankly-finance/blankly) | 2,488 | 311 | Python | LGPL-3.0 | 2024-12-30 | 极简跨股票、加密与外汇的统一 API 回测与部署框架（几行代码切换券商）。 |

#### 3.2 向量化 / 轻量研究 / 组合与基金回测引擎（9 个）

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [polakowo/vectorbt](https://github.com/polakowo/vectorbt) | 10,255 | 1,406 | Python | 自定义 | 2026-11-28 | **向量化回测天花板**（NumPy 广播 + Numba JIT），秒级并行扫数万组参数与多资产矩阵。*开源版够用，高级版商业化。* |
| [kernc/backtesting.py](https://github.com/kernc/backtesting.py) | 9,456 | 1,627 | Python | AGPL-3.0 | 2026-08-05 | 极简优雅的轻量回测库（含 Bokeh 交互图表），源码体量极小，通读即可掌握经典撮合与指标封装套路。 |
| [jesse-ai/jesse](https://github.com/jesse-ai/jesse) | 8,931 | 1,304 | Python | MIT | 2026-12-18 | 高颜值加密策略研究与回测框架，内建多时间周期防未来函数校验与清晰策略生命周期钩子。 |
| [zvtvz/zvt](https://github.com/zvtvz/zvt) | 4,352 | 1,013 | Python | MIT | 2026-07-01 | 模块化统一数据 Schema、因子计算与可视化解耦架构的 Python 量化框架。 |
| [edtechre/pybroker](https://github.com/edtechre/pybroker) | 3,749 | 474 | Python | 自定义 | 2026-12-21 | **ML 策略与防过拟合回测标杆**。原生内置 **Walk-Forward 滚动样本内外切分**、Numba 加速与 Bootstrap 统计显著性检验。 |
| [pmorissette/bt](https://github.com/pmorissette/bt) | 3,061 | 532 | Python | MIT | 2026-12-18 | **树状可组合权重调仓回测典范**。将调仓日期、选股过滤、加权逻辑抽象为可组合 `Algo` 栈，极度契合“策略只输出目标权重”架构。 |
| [refraction-ray/xalpha](https://github.com/refraction-ray/xalpha) | 2,766 | 497 | Python | MIT | 2026-12-15 | **国内公募基金与场内外组合回测精品**，精细模拟申购赎回费率、T+N 确认、分红再投、定投策略与精确 XIRR 核算。 |
| [tkfy920/qstock](https://github.com/tkfy920/qstock) | 1,958 | 392 | Python | MIT | 2025-03-16 | 轻量个人量化投研包，集成数据获取、金融绘图、条件选股与基础策略回测。 |
| [santoshlite/EigenLedger](https://github.com/santoshlite/EigenLedger) | 1,087 | 132 | Python | Apache-2.0 | 2025-09-14 | 面向多资产组合的开源回测引擎，聚焦清晰的再平衡账本建模。 |

#### 3.3 综合平台、本土选股、加密机器人与历史经典标杆（含停更/归档提醒，15 个）

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 状态与参考说明 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [mementum/backtrader](https://github.com/mementum/backtrader) | 23,962 | 5,337 | Python | GPL-3.0 | 2024-08-19 | **经典事件驱动标杆（主仓基本停更）**。Line 序列、多周期 DataFeed 与 Observer 设计经典，新项目建议选 `NautilusTrader`/`Lean`/`vectorbt`。 |
| [quantopian/zipline](https://github.com/quantopian/zipline) | 20,337 | 5,065 | Python | Apache-2.0 | 2024-02-13 | **Quantopian 传奇开源引擎（已停更）**。Pipeline 因子引擎与严格交易日历对齐思想必读；实际运行请用社区维护的 `zipline-reloaded`。 |
| [bbfamily/abu](https://github.com/bbfamily/abu) | 19,451 | 4,814 | Python | GPL-3.0 | 2026-10-16 | 阿布量化系统，覆盖股票/期权/期货/加密与机器学习，自带系统中文入门教程。 |
| [myhhub/stock](https://github.com/myhhub/stock) | 15,705 | 3,188 | Python | Apache-2.0 | 2026-04-02 | A 股多指标计算、筹码分布、K 线形态识别、综合选股与回测系统。 |
| [yutiansut/QUANTAXIS](https://github.com/yutiansut/QUANTAXIS) | 11,450 | 3,482 | Python | MIT | 2026-09-18 | 国内老牌纯本地分布式量化全家桶（行情/回测/模拟/多账户交易/可视化）。 |
| [askmike/gekko](https://github.com/askmike/gekko) | 10,180 | 3,741 | JavaScript | MIT | 2020-02-16 | **[ARCHIVED]** 早期 Node.js 加密交易机器人，仅具历史参考意义。 |
| [sngyai/Sequoia-X](https://github.com/sngyai/Sequoia-X) | 9,417 | 1,816 | Python | 未声明 | 2026-12-21 | A 股多技术形态自动扫描选股系统（收盘自动运行并推送飞书）。 |
| [timercrack/trader](https://github.com/timercrack/trader) | 8,507 | 1,913 | C | Apache-2.0 | 2026-02-28 | 轻量高性能 C 语言期货自动交易系统，适合研究底层低开销实盘架构。 |
| [DeviaVir/zenbot](https://github.com/DeviaVir/zenbot) | 8,240 | 1,946 | JS/Node | MIT | 2022-02-14 | **[ARCHIVED]** 早期 Node.js 高频加密交易机器人，曾以多交易所实盘闻名。 |
| [Drakkar-Software/OctoBot](https://github.com/Drakkar-Software/OctoBot) | 7,065 | 1,349 | Python | GPL-3.0 | 2026-12-21 | 支持网格、定投（DCA）、TradingView Webhook 与 AI 信号的模块化加密交易机器人。 |
| [charliedream1/ai_quant_trade](https://github.com/charliedream1/ai_quant_trade) | 6,853 | 1,268 | Python | Apache-2.0 | 2026-12-19 | 面向学习者的股票 AI 量化一站式学习、模拟与实盘框架。 |
| [Superalgos/Superalgos](https://github.com/Superalgos/Superalgos) | 5,865 | 5,983 | JavaScript | Apache-2.0 | 2026-12-21 | 可视化节点流式策略设计与开源加密交易平台，社区二次开发极活跃。 |
| [Haehnchen/crypto-trading-bot](https://github.com/Haehnchen/crypto-trading-bot) | 3,556 | 1,012 | TypeScript | MIT | 2026-08-02 | TypeScript 生态代表性多交易所加密策略机器人，支持回测与 Web 监控面板。 |
| [thrasher-corp/gocryptotrader](https://github.com/thrasher-corp/gocryptotrader) | 3,469 | 940 | Go | MIT | 2026-12-22 | Go 语言最成熟的多交易所加密量化交易框架，强并发引擎与统一交易所接口封装非常规范。 |
| [enarjord/passivbot](https://github.com/enarjord/passivbot) | 2,215 | 700 | Python/Rust | Unlicense | 2026-12-21 | 专注永续合约自动网格/仓位风控的开源实盘机器人（支持 Hyperliquid/Binance/OKX/Bybit 等）。 |

---

### 赛道 4：低延迟交易底层、撮合引擎、限价订单簿与 FIX 协议

如果你希望在系统架构层面打开视野——理解交易所如何撮合、华尔街如何做到微秒/纳秒级消息传递、标准机构 FIX 协议如何运转——这 **10 个硬核工程** 极具精读价值。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [LMAX-Exchange/disruptor](https://github.com/LMAX-Exchange/disruptor) | 18,519 | 3,971 | Java | Apache-2.0 | 2025-04-02 | **金融低延迟架构鼻祖**。LMAX 交易所开源的无锁环形缓冲区（RingBuffer），通过缓存行填充消除伪共享与机械同理心（Mechanical Sympathy）实现单线程每秒数百万笔订单处理。 |
| [aeron-io/aeron](https://github.com/aeron-io/aeron) | 9,017 | 1,129 | Java/C++ | Apache-2.0 | 2026-12-21 | **高频交易通信总线标准**。超低延迟可靠 UDP 组播/单播与共享内存 IPC 传输库，配套集群共识（Aeron Cluster）广泛用于交易所与机构交易内核。 |
| [OpenHFT/Chronicle-Queue](https://github.com/OpenHFT/Chronicle-Queue) | 3,865 | 570 | Java | Apache-2.0 | 2026-12-22 | **微秒级持久化事件日志**。基于内存映射文件（mmap）实现零 GC 持久化消息队列，是金融系统事件溯源（Event Sourcing）、审计与确定性故障重放的经典范本。 |
| [ctubio/Krypto-trading-bot](https://github.com/ctubio/Krypto-trading-bot) | 3,736 | 824 | C++ | 自定义 | 2024-12-15 | 自托管纯 C++ 高频加密做市机器人，展示极简低开销行情消费与报价撤单回路。 |
| [bmoscon/cryptofeed](https://github.com/bmoscon/cryptofeed) | 3,116 | 820 | Python | 自定义 | 2026-12-18 | 多交易所统一实时 WebSocket 行情、成交与 L2/L3 订单簿增量快照维护引擎，支持直接落库 Redis/QuestDB/Arctic/Kafka。 |
| [exchange-core/exchange-core](https://github.com/exchange-core/exchange-core) | 2,694 | 992 | Java | Apache-2.0 | 2026-12-22 | 基于 LMAX Disruptor、Eclipse Collections 与无 GC 内存结构构建的超高速中央限价撮合引擎（单核百万级 TPS，含完整风控与多市场分区架构）。 |
| [quickfix/quickfix](https://github.com/quickfix/quickfix) | 2,025 | 911 | C++ | 自定义 | 2026-05-20 | 金融行业标准 **FIX 协议** 开源 C++ 引擎（带 Python 绑定），理解机构券商与交易所会话层、序列号重传与订单回报（Tag 35=D/8）的必读源码。 |
| [enewhuis/liquibook](https://github.com/enewhuis/liquibook) | 1,520 | 442 | C++ | 自定义 | 2026-12-09 | 现代 C++ 开源中央限价订单簿（CLOB）撮合引擎，代码结构清晰，适合学习价格-时间优先（FIFO）撮合数据结构。 |
| [quickfix-j/quickfixj](https://github.com/quickfix-j/quickfixj) | 1,166 | 679 | Java | 自定义 | 2026-12-20 | QuickFIX 的纯 Java 工业级实现，大量开源及商用交易所网关直接基于它构建。 |
| [joaquinbejar/OrderBook-rs](https://github.com/joaquinbejar/OrderBook-rs) | 576 | 102 | Rust | MIT | 2026-12-22 | 现代 Rust 线程安全高性能限价订单簿（支持 Python/C 绑定、冰山单/FOK/IOC 等多种订单类型）。*另可对照 C++ 多撮合分布式参考架构 [mkipnis/DistributedATS](https://github.com/mkipnis/DistributedATS)（119 ⭐，串联 QuickFIX + LiquiBook + DDS）。* |

---

### 赛道 5：预测市场（Polymarket / Kalshi）、链上 MEV 与加密套利量化

2025–2026 年发展最迅猛的细分量化赛道（共 18 个）：覆盖预测市场互补套利（YES+NO < $1）、跨平台套利、概率做市、历史数据回测以及链上 MEV 套利架构。

> **安全红线提醒**：链上与预测市场开源机器人存在大量仿冒/投毒仓库，**切勿在未审计代码与锁文件前填入主网私钥**，务必以官方 SDK 与纯研究/测试网验证起步。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [ccxt/binance-trade-bot](https://github.com/ccxt/binance-trade-bot) | 8,851 | 2,249 | Python | GPL-3.0 | 2025-03-12 | 经典币本位跨币对相对强弱轮动套利机器人，逻辑直观易懂。 |
| [mortdeus/solana-copy-sniper-mev-trading-bot](https://github.com/mortdeus/solana-copy-sniper-mev-trading-bot) | 4,526 | 440 | Rust | BSD-3-Clause | 2026-11-16 | Rust 编写的 Solana 链上低延迟 gRPC Shred 流监听与 MEV/套利架构参考。 |
| [Jon-Becker/prediction-market-analysis](https://github.com/Jon-Becker/prediction-market-analysis) | 4,014 | 554 | Python | MIT | 2026-12-10 | **预测市场量化研究数据与分析标杆**，提供目前公开规模最大的预测市场历史交易数据采集与校准分析工具。 |
| [Polymarket/agents](https://github.com/Polymarket/agents) | 3,820 | 838 | Python | MIT | 2024-11-05 | **[ARCHIVED]** Polymarket 官方开源 AI Agent 预测市场交易参考骨架，适合理解事件市场与 LLM 概率估计结合方式。 |
| [iterativv/NostalgiaForInfinity](https://github.com/iterativv/NostalgiaForInfinity) | 3,584 | 769 | Python | GPL-3.0 | 2026-12-22 | 开源界迭代最久、最复杂的 Freqtrade 实战策略代码库，极佳的**多状态入场条件、分批加仓（DCA）与动态止损风控状态机**学习素材。 |
| [alsk1992/CloddsBot](https://github.com/alsk1992/CloddsBot) | 3,195 | 406 | TypeScript | MIT | 2026-12-11 | 跨 1,000+ 预测市场（Polymarket、Kalshi 等）自主发现定价偏差与交易的开源 AI Agent。 |
| [paradigmxyz/artemis](https://github.com/paradigmxyz/artemis) | 2,983 | 571 | Rust | Apache-2.0 | 2024-03-05 | **Paradigm 出品的 Rust MEV 架构教科书**。核心抽象极度简洁优雅：`Collector`（事件源）→ `Strategy`（无状态/状态策略）→ `Executor`（执行器），对任何事件驱动交易系统都有极强架构启发。 |
| [Polymarket/polymarket-cli](https://github.com/Polymarket/polymarket-cli) | 2,928 | 345 | Rust | 未声明 | 2026-05-26 | Polymarket 官方 Rust 命令行工具，便于脚本与 Agent 集成预测市场操作。 |
| [warproxxx/poly_data](https://github.com/warproxxx/poly_data) | 2,372 | 428 | Python | GPL-3.0 | 2026-09-08 | Polymarket 市场、价格与成交明细结构化抓取管线。 |
| [pmxt-dev/pmxt](https://github.com/pmxt-dev/pmxt) | 2,248 | 286 | TypeScript | MIT | 2026-09-30 | **预测市场领域的 “CCXT”**：以统一 TypeScript API 封装 Polymarket、Kalshi 等多个预测市场交易所。 |
| [warproxxx/poly-maker](https://github.com/warproxxx/poly-maker) | 1,556 | 491 | Python | MIT | 2026-07-09 | Polymarket 自动化做市流动性提供机器人，演示二元概率订单簿的双边报价与库存平衡逻辑。 |
| [Roibal/Cryptocurrency-Trading-Bots-Python-Beginner-Advance](https://github.com/Roibal/Cryptocurrency-Trading-Bots-Python-Beginner-Advance) | 1,447 | 449 | Python | MIT | 2023-06-26 | 涵盖三角套利（Triangular Arbitrage）与多交易所价差监控的经典 Python 教学代码集。 |
| [evan-kolberg/prediction-market-backtesting](https://github.com/evan-kolberg/prediction-market-backtesting) | 1,319 | 215 | Python | 自定义 | 2026-05-16 | 基于 **NautilusTrader** 扩展构建的预测市场事件驱动回测框架（极佳的引擎二次扩展范例）。 |
| [Polymarket/py-clob-client](https://github.com/Polymarket/py-clob-client) | 1,228 | 387 | Python | MIT | 2026-05-25 | **[ARCHIVED]** Polymarket 官方 Python CLOB 订单簿客户端源码（可参考签名与限价单协议）。 |
| [ent0n29/polybot](https://github.com/ent0n29/polybot) | 1,111 | 192 | Java | MIT | 2026-02-20 | 拆解并逆向研究预测市场各类套利与高频做市基础设施的 Java 工程。 |
| [MrFadiAi/Polymarket-bot](https://github.com/MrFadiAi/Polymarket-bot) | 960 | 486 | TypeScript | MIT | 2026-12-14 | 在单工程中并排实现 4 种典型预测市场策略（互补套利、做市等）的 TS 参考实现。 |
| [SII-WANGZJ/Polymarket_data](https://github.com/SII-WANGZJ/Polymarket_data) | 938 | 128 | Python | MIT | 2026-01-01 | 整理处理 11 亿条 Polymarket 历史成交记录的超大规模公开预测市场数据集与处理脚本。 |
| [aarora4/Awesome-Prediction-Market-Tools](https://github.com/aarora4/Awesome-Prediction-Market-Tools) | 837 | 411 | Markdown | 未声明 | 2026-10-07 | 预测市场工具、AI Agent、API、套利与分析看板导航总目录。 |

---

### 赛道 6：开源金融终端、投研工作站与金融图表可视化

本赛道覆盖桌面/Web 金融终端、命令行看盘工具及前后端金融可视化库（共 12 个）。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [openbq-org/OpenBB](https://github.com/openbq-org/OpenBB) | 76,753 | 8,055 | Python | 自定义 | 2026-11-29 | **开源投研终端与统一数据平台天花板**。最值得精读其 **Provider 扩展架构**（标准化 Query/Data 模型 + 数十数据源插件热插拔 + REST/Workspace/AI Agent 输出）。 |
| [Fincept-Corporation/FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal) | 34,957 | 4,992 | C++/Python | AGPL-3.0 | 2026-12-17 | 类 Bloomberg 现代开源金融终端：**C++20 + Qt6** 原生桌面渲染 + 内嵌 Python 3.11 + QuantLib + 多源数据连接器与 BYOK AI。*注意 AGPL-3.0 协议。* |
| [plotly/dash](https://github.com/plotly/dash) | 24,553 | 2,373 | Python | MIT | 2026-12-21 | 投行与量化团队广泛使用的纯 Python 交互式金融数据应用与回测看板框架。 |
| [Open-Dev-Society/OpenStock](https://github.com/Open-Dev-Society/OpenStock) | 22,597 | 2,811 | TypeScript | AGPL-3.0 | 2026-12-20 | 现代全栈 TypeScript 开源行情追踪与市场分析 Web 平台，商业行情站开源平替。 |
| [tradingview/lightweight-charts](https://github.com/tradingview/lightweight-charts) | 18,425 | 2,821 | TypeScript | Apache-2.0 | 2026-12-18 | **Web 端金融图表库绝对标准**（TradingView 官方）。HTML5 Canvas 渲染，~45KB gzip，流畅绘制 K 线、净值、回撤、多图层指标与买卖标记。 |
| [ghostfolio/ghostfolio](https://github.com/ghostfolio/ghostfolio) | 9,890 | 1,477 | TypeScript | AGPL-3.0 | 2026-12-21 | 开源个人财富与组合管理平台（Angular + **NestJS** + Prisma），在多币种资产核算与 NestJS 服务端架构方面极佳。 |
| [achannarasappa/ticker](https://github.com/achannarasappa/ticker) | 6,291 | 347 | Go | GPL-3.0 | 2026-06-28 | 高颜值 Go 命令行实时股票/加密/衍生品行情与持仓盯盘终端。 |
| [matplotlib/mplfinance](https://github.com/matplotlib/mplfinance) | 4,487 | 682 | Python | BSD-like | 2024-08-08 | Matplotlib 官方金融 K 线与成交量静态出图库，适合自动化研报 PDF/图片生成。 |
| [tvjsx/trading-vue-js](https://github.com/tvjsx/trading-vue-js) | 2,308 | 668 | JavaScript | MIT | 2024-06-24 | 面向交易员的可高度自定义 Vue K 线图表库，支持在 K 线上叠加任意自定义覆盖层。 |
| [mop-tracker/mop](https://github.com/mop-tracker/mop) | 2,218 | 324 | Go | MIT | 2026-10-22 | 极客风纯终端股票实时追踪器，代码极简，适合参考 Go TUI 实时刷新机制。 |
| [highfestiva/finplot](https://github.com/highfestiva/finplot) | 1,189 | 211 | Python | MIT | 2026-09-24 | 基于 PyQtGraph 的桌面超高速金融绘图库，轻松流畅缩放数十万根 K 线。 |
| [longbridge/longbridge-terminal](https://github.com/longbridge/longbridge-terminal) | 1,091 | 94 | Rust | Apache-2.0 | 2026-12-22 | 长桥官方开源 AI-Native Rust 交易终端 CLI，集实时行情、持仓查询与程序化下单于一体。 |

---

### 赛道 7：多市场数据源、券商执行通道、基本面抓取与交易日历

覆盖美股、A 股、港股、期货、加密货币、宏观经济、SEC 财报及券商实盘 SDK（共 31 个）。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [ccxt/ccxt](https://github.com/ccxt/ccxt) | 45,316 | 9,067 | Python/TS | MIT | 2026-12-21 | 统一封装 100+ 加密交易所与预测市场行情/交易 API，多通道适配器的教科书级设计。 |
| [ranaroussi/yfinance](https://github.com/ranaroussi/yfinance) | 26,223 | 3,551 | Python | Apache-2.0 | 2026-12-19 | 全球最常用免费美股/全球行情、分红拆股与基础财报抓取库（注意海外网络与限流）。 |
| [akfamily/akshare](https://github.com/akfamily/akshare) | 23,843 | 3,630 | Python | MIT | 2026-12-21 | 中文社区最全开源财经数据接口库，覆盖 A/港/美股、期货、期权、基金、债券、宏观与另类数据。 |
| [waditu/tushare](https://github.com/waditu/tushare) | 15,528 | 4,418 | Python | BSD-3-Clause | 2024-03-13 | 老牌 A 股数据工具库（主力已迁至积分/Token 制的 Tushare Pro），数据规整度高。 |
| [simonlin1212/a-stock-data](https://github.com/simonlin1212/a-stock-data) | 12,654 | 2,263 | Python | Apache-2.0 | 2026-12-18 | A 股全栈多源聚合包（16 层、106 端点、37 个数据源），涵盖逐笔、资金面、打板、可转债、公告与宏观，可学多源容错降级。 |
| [shidenggui/easytrader](https://github.com/shidenggui/easytrader) | 10,294 | 3,070 | Python | 未声明 | 2026-10-16 | 国内个人实盘常用封装，支持同花顺客户端 / MiniQMT / 雪球组合跟踪与自动下单。 |
| [JerBouma/FinanceDatabase](https://github.com/JerBouma/FinanceDatabase) | 9,754 | 1,019 | Python | MIT | 2026-12-22 | 全球 30 万+ 股票、ETF、基金、指数、货币与加密标的的结构化元数据检索库（国家/行业/分类）。 |
| [Hithink-Tech-Org/Financial-API](https://github.com/Hithink-Tech-Org/Financial-API) | 7,371 | 694 | Python/API | MIT | 2026-12-18 | **同花顺官方 A 股金融数据服务**，提供实时/历史行情、财报、指数、板块与涨停数据，原生支持 API、**MCP**、CLI 与 Python。 |
| [sammchardy/python-binance](https://github.com/sammchardy/python-binance) | 7,233 | 2,265 | Python | MIT | 2026-12-10 | 币安社区最流行的异步/同步全功能 Python 交易与 WebSocket 行情库。 |
| [Mathieu2301/TickWire](https://github.com/Mathieu2301/TickWire) | 6,197 | 1,079 | TypeScript | ISC | 2026-12-05 | TypeScript 生态开源行情接入、本地技术指标与回测工具包。 |
| [1nchaos/adata](https://github.com/1nchaos/adata) | 5,513 | 723 | Python | Apache-2.0 | 2026-10-31 | 专注个人量化的纯净免费开源 A 股多源聚合数据库，设计强调稳定与无冗余依赖。 |
| [shinnytech/tqsdk-python](https://github.com/shinnytech/tqsdk-python) | 5,202 | 796 | Python | Apache-2.0 | 2026-11-25 | **天勤期货量化开发包**。极度优雅的异步协程驱动设计（`wait_update` + 响应式账户/持仓对象），国内期货实盘与架构设计双重必看。 |
| [Micro-sheep/efinance](https://github.com/Micro-sheep/efinance) | 4,213 | 764 | Python | MIT | 2026-07-17 | 轻量高速获取基金、股票、债券与期货数据的 Python 封装。 |
| [hello245m/free-stockdb](https://github.com/hello245m/free-stockdb) | 3,311 | 499 | Python | MIT | 2026-12-16 | 面向 A 股日 K、分钟 K 与 ETF 分钟数据的本地增量同步、缓存、复权与批量查询引擎。 |
| [pydata/pandas-datareader](https://github.com/pydata/pandas-datareader) | 3,289 | 701 | Python | BSD-3 | 2026-07-21 | PyData 生态经典的远程财经/宏观数据（FRED、Fama-French 因子库、世界银行等）直读 DataFrame 工具。 |
| [openctp/openctp](https://github.com/openctp/openctp) | 3,015 | 607 | C++ | BSD-3-Clause | 2026-12-11 | **多通道统一 CTP 兼容桥**：将股票期权、XTP、TORA、OST、EMT、IBKR TWS 等十余家券商柜台统一映射为标准 CTP 接口，实现跨市场零改动迁移。 |
| [dgunning/edgartools](https://github.com/dgunning/edgartools) | 2,989 | 567 | Python | MIT | 2026-12-21 | **美股 SEC EDGAR 财报解析神器**。直接拉取并结构化解析 10-K、10-Q、8-K、13F 机构持仓与 XBRL 财报，并支持直接输出 Markdown 供 LLM 消化。 |
| [binance/binance-connector-python](https://github.com/binance/binance-connector-python) | 2,969 | 730 | Python | MIT | 2026-12-17 | 币安官方维护的轻量级 Spot/Futures Python REST & WebSocket 连接器。 |
| [mootdx/mootdx](https://github.com/mootdx/mootdx) | 2,476 | 621 | Python | MIT | 2024-07-16 | 通达信本地二进制 `.day` 行情读取与免费行情节点直连封装，A 股离线极速取数常用。 |
| [chengzuopeng/stock-sdk](https://github.com/chengzuopeng/stock-sdk) | 2,045 | 211 | TypeScript | ISC | 2026-12-21 | 零依赖前端/Node 股票数据 SDK，无需 Python 后端即可获取基础行情。 |
| [nntaoli-project/goex](https://github.com/nntaoli-project/goex) | 2,006 | 645 | Go | MIT | 2026-12-12 | Go 语言主流加密交易所统一 REST/WS 接口封装库。 |
| [hyperliquid-dex/hyperliquid-python-sdk](https://github.com/hyperliquid-dex/hyperliquid-python-sdk) | 1,950 | 601 | Python | MIT | 2026-12-04 | 头部去中心化永续合约 CLOB 交易所 Hyperliquid 官方 Python SDK。 |
| [ib-api-reloaded/ib_async](https://github.com/ib-api-reloaded/ib_async) | 1,841 | 268 | Python | BSD-2-Clause | 2026-12-15 | **Interactive Brokers (盈透证券) Python 异步接口现役标准**，全面接替已归档的 `erdewit/ib_insync`（3,276 ⭐），全球美股/期权/期货实盘首选。 |
| [lit26/finvizfinance](https://github.com/lit26/finvizfinance) | 1,814 | 296 | Python | MIT | 2026-11-18 | Finviz 美股多条件选股器、行业热力图、内部人交易与新闻抓取接口。 |
| [mortada/fredapi](https://github.com/mortada/fredapi) | 1,699 | 247 | Python | Apache-2.0 | 2026-01-28 | 美联储 FRED 及**带真实发布时间戳的历史修正数据 ALFRED** 接口（宏观因子防未来函数必备）。 |
| [alpacahq/alpaca-py](https://github.com/alpacahq/alpaca-py) | 1,641 | 443 | Python | Apache-2.0 | 2026-12-21 | Alpaca 券商官方新一代 Python SDK，支持美股、期权、加密行情与免佣金模拟/实盘下单。 |
| [sec-edgar/sec-edgar](https://github.com/sec-edgar/sec-edgar) | 1,430 | 327 | Python | Apache-2.0 | 2025-12-09 | 批量高速异步下载全市场 SEC EDGAR 财报文件的经典采集工具（可与 [sec-edgar-downloader](https://github.com/jadchaar/sec-edgar-downloader) 732 ⭐ 互补）。 |
| [krakenfx/kraken-cli](https://github.com/krakenfx/kraken-cli) | 1,120 | 148 | Rust | MIT | 2026-12-10 | Kraken 官方开源 Rust 终端与 AI Agent 交易工具，支持加密、代币化股票、外汇与期货。 |
| [rsheftel/pandas_market_calendars](https://github.com/rsheftel/pandas_market_calendars) | 1,025 | 231 | Python | MIT | 2026-12-21 | 全球数十家股票与期货交易所精确交易日历、早收盘与节假日引擎（数据质量检查与对齐基石）。 |
| [dpguthrie/yahooquery](https://github.com/dpguthrie/yahooquery) | 926 | 161 | Python | MIT | 2025-05-15 | 并发批量拉取 Yahoo Finance 多标的财报、估值与行情的替代封装（对标 `yfinance`）。 |
| [databento/databento-python](https://github.com/databento/databento-python) | 347 | 63 | Python | Apache-2.0 | 2026-12-21 | 机构级低延迟 L1/L2/L3 市场数据平台官方 SDK，其极紧凑二进制 DBN 格式设计极具工程借鉴价值。 |

---

### 赛道 8：金融时序数据库、列式计算与现代数据基础设施

金融数据本质是大规模追加型列式时间序列，这 **10 个数据引擎** 决定了量化研究与高频系统的吞吐上限。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse) | 51,680 | 9,513 | C++ | Apache-2.0 | 2026-12-22 | **海量行情/因子分析的分布式 OLAP 霸主**。极高压缩比与向量化 SQL 执行，广泛用于中大型私募全市场逐笔 Tick 与多因子特征库。 |
| [duckdb/duckdb](https://github.com/duckdb/duckdb) | 44,249 | 4,390 | C++ | MIT | 2026-12-21 | **本地量化研究神器**。进程内零运维 OLAP 引擎，直读本地/S3 Parquet、原生 `ASOF JOIN`（异频行情/宏观对齐神技），零拷贝互转 Arrow/Polars/Pandas。 |
| [pola-rs/polars](https://github.com/pola-rs/polars) | 40,847 | 3,335 | Rust | MIT | 2026-12-22 | 多线程惰性求值列式 DataFrame 引擎。在横截面分组排序、滚动窗口因子计算上通常比 Pandas 快 10–50 倍且极省内存。 |
| [influxdata/influxdb](https://github.com/influxdata/influxdb) | 31,899 | 3,786 | Rust | Apache-2.0 | 2026-12-21 | 以 Rust + Arrow/DataFusion/Parquet 重构内核的现代时序数据库，适合监控指标与实时行情采集。 |
| [taosdata/TDengine](https://github.com/taosdata/TDengine) | 25,228 | 5,013 | C | AGPL-3.0 | 2026-12-22 | 高压缩比、高吞吐时序数据库，超级表（SuperTable）模型常被国内团队用于存储海量股票/期货 Tick。 |
| [timescale/timescaledb](https://github.com/timescale/timescaledb) | 23,995 | 1,199 | C | 自定义 | 2026-12-20 | PostgreSQL 时序扩展，Hypertable 自动分区 + 连续聚合，适合业务状态库与行情库希望同构的中小团队。 |
| [questdb/questdb](https://github.com/questdb/questdb) | 17,610 | 1,728 | Java/C++ | Apache-2.0 | 2026-12-22 | **金融高频行情开源时序首选**。SIMD 向量化执行、原生支持 `ASOF JOIN` / `SAMPLE BY` / `LATEST ON`，写入吞吐数百万行/秒。 |
| [apache/arrow](https://github.com/apache/arrow) | 17,467 | 4,573 | C++/Rust/Py | Apache-2.0 | 2026-12-22 | 跨语言零拷贝列式内存格式国际标准，是连接 Python、Rust、C++、DuckDB、Polars 与 Parquet 的共同数据总线。 |
| [apache/datafusion](https://github.com/apache/datafusion) | 9,831 | 2,815 | Rust | Apache-2.0 | 2026-12-22 | 可直接嵌入 Rust 量化系统的可扩展列式 SQL 查询引擎（InfluxDB 3 与众多新一代金融数据平台底层内核）。 |
| [man-group/ArcticDB](https://github.com/man-group/ArcticDB) | 3,094 | 314 | C++/Python | 自定义 | 2026-12-22 | **全球顶级量化对冲基金 Man Group 开源的 Serverless DataFrame 数据库**。直连 S3/本地存储，原生支持十亿行级宽表读写与 **快照时间旅行（Time-Travel）**，完美保障研究可复现。 |

---

### 赛道 9：金融账本、复式记账与个人投资组合业绩核算

做量化不仅要懂策略，更要懂**资金账本不变式、多币种持仓成本法、现金流调整收益（TWR/IRR）与分红税费清算**。这 **8 个高 Star 工程** 能极大拓宽金融后台与账本建模视野。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [tigerbeetle/tigerbeetle](https://github.com/tigerbeetle/tigerbeetle) | 17,648 | 964 | Zig | Apache-2.0 | 2026-12-21 | **金融工程架构必读神作**。专为极端可靠性与高并发设计的分布式复式记账账本数据库；其**确定性仿真测试（VOPR）**与存储引擎级双录不变式极具工程震撼力。 |
| [wealthfolio/wealthfolio](https://github.com/wealthfolio/wealthfolio) | 10,048 | 909 | Rust | AGPL-3.0 | 2026-12-22 | Rust + 本地优先的现代个人投资组合、净值与资产配置桌面应用，UI 与本地数据隔离设计俱佳。 |
| [beancount/beancount](https://github.com/beancount/beancount) | 6,329 | 506 | Python | GPL-2.0 | 2026-12-20 | **纯文本复式记账鼻祖**。将一切资产交易、持仓批次（Lot）、多币种换算与成本基数（Cost Basis）用声明式文本+严格不变式校验表达，读懂它就能彻底理清金融账本建模。 |
| [portfolio-performance/portfolio](https://github.com/portfolio-performance/portfolio) | 4,219 | 869 | Java | EPL-1.0 | 2026-12-22 | **组合真实收益核算标杆**。精确计算带出入金干扰的时间加权收益率（TTWROR）、内部收益率（IRR）、股息再投资、税费拖累与基准对比。 |
| [rotki/rotki](https://github.com/rotki/rotki) | 4,117 | 799 | Python | AGPL-3.0 | 2026-12-21 | 隐私优先的开源跨链 DeFi / CEX 组合追踪、收益归因与资本利得税务核算应用。 |
| [beancount/fava](https://github.com/beancount/fava) | 2,649 | 443 | Python/TS | MIT | 2026-12-20 | Beancount 官方社区现代 Web 界面，展示如何把复杂复式账本转化为资产负债表、损益表与交互式净值曲线。 |
| [bex-co/beancount-io](https://github.com/bex-co/beancount-io) | 1,661 | 110 | TypeScript | MIT | 2026-12-22 | 面向人类与 AI Agent 的现代 TypeScript 纯文本复式记账与财务分析系统。 |
| [formancehq/ledger](https://github.com/formancehq/ledger) | 1,526 | 242 | Go | MIT | 2026-12-22 | 可编程开源金融核心账本，内置 **Numscript** 资金流转 DSL，非常适合设计多子账户清算、手续费分账与保证金冻结模型。 |

---

### 赛道 10：计量经济学、波动率建模、时序预测、因果推断与特征工程

策略研发的真正护城河往往在统计严谨度而非模型花哨度。这 **13 个高 Star 统计与时序库** 是宽客日常研发的数学武器库。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [dmlc/xgboost](https://github.com/dmlc/xgboost) | 29,126 | 9,030 | C++/Py | Apache-2.0 | 2026-12-22 | 金融横截面多因子排序（LambdaRank）与非线性特征组合的绝对主力（与 LightGBM / CatBoost 并称表格因子三巨头）。 |
| [optuna/optuna](https://github.com/optuna/optuna) | 15,237 | 1,544 | Python | MIT | 2026-12-11 | 贝叶斯超参数优化框架（TPE / CMA-ES + 提前剪枝），常与策略回测结合（切记只在训练集/交叉验证内调优）。 |
| [statsmodels/statsmodels](https://github.com/statsmodels/statsmodels) | 11,833 | 3,752 | Python | BSD-3-Clause | 2026-12-22 | **Python 计量经济学基石**：OLS/WLS 因子回归、Newey-West 异方差自相关稳健标准误、ADF 单位根、Engle-Granger/Johansen 协整检验与状态空间卡尔曼滤波。 |
| [sktime/sktime](https://github.com/sktime/sktime) | 10,150 | 2,735 | Python | BSD-3-Clause | 2026-12-20 | 统一的时间序列机器学习、滚动窗口评估、分类与预测集成框架。 |
| [pymc-devs/pymc](https://github.com/pymc-devs/pymc) | 9,893 | 2,455 | Python | Apache-2.0 | 2026-12-21 | 贝叶斯概率编程标杆，用于构建随机波动率模型（Stochastic Volatility）、动态贝叶斯 Beta 估计与策略夏普后验分布检验。 |
| [unit8co/darts](https://github.com/unit8co/darts) | 9,634 | 1,127 | Python | Apache-2.0 | 2026-12-22 | 极易上手的统一时序预测与异常检测库，一套接口无缝横向对比 ARIMA、TFT、N-BEATS、TiDE 与树模型概率预测。 |
| [blue-yonder/tsfresh](https://github.com/blue-yonder/tsfresh) | 9,508 | 1,306 | Python | MIT | 2026-12-20 | 自动从时间序列提取数百种统计/频域/熵特征，并内置基于假发现率（Benjamini-Hochberg FDR）的显著性特征筛选。 |
| [catboost/catboost](https://github.com/catboost/catboost) | 9,258 | 1,372 | C++/Py | Apache-2.0 | 2026-12-22 | 对称树梯度提升库，在带行业/板块类别特征且高噪声的金融数据上天然抗过拟合能力突出。 |
| [py-why/dowhy](https://github.com/py-why/dowhy) | 8,456 | 1,091 | Python | MIT | 2026-12-22 | **微软开源因果推断框架**，用于建立因果图、做反事实与安慰剂检验，帮助量化研究员识别“伪相关因子”。 |
| [Nixtla/statsforecast](https://github.com/Nixtla/statsforecast) | 5,037 | 469 | Python | Apache-2.0 | 2026-12-22 | Numba 极速统计与计量预测引擎（AutoARIMA/ETS/GARCH 级联），可并发跑数万条资产序列。 |
| [py-why/EconML](https://github.com/py-why/EconML) | 4,888 | 848 | Python | MIT | 2026-12-21 | 微软研究院计量经济学与机器学习结合库（Double ML、因果森林），适合估计异质事件/宏观政策对不同板块的真实冲击效应。 |
| [Nixtla/neuralforecast](https://github.com/Nixtla/neuralforecast) | 4,360 | 560 | Python | Apache-2.0 | 2026-12-21 | 集成 PatchTST、N-HiTS、iTransformer、TFT 等 30+ 现代深度学习时序预测模型的生产级封装（同家族还有 [Nixtla/mlforecast](https://github.com/Nixtla/mlforecast) 1,323 ⭐）。 |
| [bashtage/arch](https://github.com/bashtage/arch) | 1,730 | 351 | Python | NCSA | 2026-12-14 | **金融波动率建模与防数据窥探必装库**！完整实现 GARCH / EGARCH / GJR-GARCH、协整检验、Stationary Bootstrap 以及 **White 现实检验 / Hansen SPA 检验**（评估多策略筛选是否真有 Alpha）。 |

---

### 赛道 11：技术指标库、因子评估、经典量化策略与量化数学

覆盖指标计算、单因子有效性评估、券商金工研报复现、经典策略原型与量化核心数学（共 15 个，含关联子仓/对比仓共 17 个）。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [TA-Lib/ta-lib-python](https://github.com/TA-Lib/ta-lib-python)（C 内核 [TA-Lib/ta-lib](https://github.com/TA-Lib/ta-lib) 1,779 ⭐） | 12,559 | 2,029 | Cython/C | BSD-2-Clause | 2026-12-18 | 150+ 经典技术指标与 K 线形态识别的工业标准实现，C 内核现支持批处理与流式双模式。 |
| [je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading) | 11,504 | 2,005 | Python | Apache-2.0 | 2026-06-20 | 纯 Python 经典量化策略大全：配对交易、海龟法则、CTA、布林带、伦敦突破、VIX 计算器、Heikin-Ashi 与蒙特卡洛模拟。 |
| [hugo2046/QuantsPlaybook](https://github.com/hugo2046/QuantsPlaybook) | 7,029 | 1,566 | Python/NB | 自定义 | 2026-12-21 | **中文金工研报复现第一宝库**，持续用规范 Python 代码复现头部券商择时、行业轮动、多因子、ETF 轮动与高频量价研报。 |
| [waditu/czsc](https://github.com/waditu/czsc) | 6,741 | 1,829 | Rust/Python | 自定义 | 2026-12-18 | 缠中说禅技术分析与量化研究工具（Rust 重写核心加速），示范如何将主观走势形态结构化并纳入回测检验。 |
| [freqtrade/freqtrade-strategies](https://github.com/freqtrade/freqtrade-strategies) | 5,736 | 1,473 | Python | GPL-3.0 | 2026-12-05 | Freqtrade 官方与社区开源策略合集，覆盖趋势、反转、多周期共振等常见加密策略结构。 |
| [bukosabino/ta](https://github.com/bukosabino/ta) | 5,287 | 1,165 | Python | MIT | 2026-03-18 | 纯 Python（Pandas/NumPy）技术指标库，零 C 编译依赖，容器化/跨平台部署极其省心。 |
| [quantopian/alphalens](https://github.com/quantopian/alphalens) | 4,547 | 1,374 | Python | Apache-2.0 | 2024-02-12 | **单因子检验教科书标准**（Rank IC / ICIR、分组分层收益、换手率、自相关与行业中性分析）。*原仓停更，实际使用可选 `alphalens-reloaded`。* |
| [shashankvemuri/Finance](https://github.com/shashankvemuri/Finance) | 4,448 | 398 | Python | MIT | 2026-09-12 | 集成选股、技术指标、基本面分析与多种策略脚本的综合金融工具集合。 |
| [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | 4,141 | 897 | Python | MIT | 2026-12-10 | **量化交易核心数学函数库**：10 级难度、50 个核心公式、148 个全单测验证的 Python 函数（凯利、Black-Scholes、做市报价、协整与风险度量）。 |
| [tradytics/eiten](https://github.com/tradytics/eiten) | 3,346 | 371 | Python | GPL-3.0 | 2026-12-12 | 统计套利与算法投资策略集合（特征组合 Eigenportfolio、遗传算法组合优化、均值回归等）。 |
| [ta4j/ta4j](https://github.com/ta4j/ta4j) | 2,556 | 811 | Java | MIT | 2026-12-21 | Java 生态最成熟的技术分析指标与策略规则回测库。 |
| [rorysroes/SGX-Full-OrderBook-Tick-Data-Trading-Strategy](https://github.com/rorysroes/SGX-Full-OrderBook-Tick-Data-Trading-Strategy) | 2,388 | 699 | Python/NB | 未声明 | 2022-08-27 | 基于新加坡交易所（SGX）全量订单簿逐笔数据构建微观结构特征（OFI/盘口失衡）与高频策略的经典端到端实战分析。 |
| [cinar/indicator](https://github.com/cinar/indicator) | 1,956 | 292 | Go | AGPL-3.0 | 2026-12-15 | 零依赖 Go 高性能流式技术指标与回测框架。 |
| [JerBouma/AlgorithmicTrading](https://github.com/JerBouma/AlgorithmicTrading) | 1,103 | 199 | Python/NB | MIT | 2023-08-13 | **[ARCHIVED]** 与顶级做市商 Optiver 合作开发的教学项目，清晰演示双地上市套利、期权套利与统计套利三大套利范式。 |
| [sstklen/trump-code](https://github.com/sstklen/trump-code) | 814 | 103 | Python | MIT | 2026-12-21 | 另类事件驱动研究实验（社交媒体推文与美股波动统计检验；可对照早期高 Star 归档项目 [maxbbraun/trump2cash](https://github.com/maxbbraun/trump2cash) 6,552 ⭐）。 |

---

### 赛道 12：组合优化、风险管理、绩效归因与基本面财务分析

覆盖机构级量化工具、组合权重求解、风险归因、绩效 Tearsheet 与基本面估值（共 11 个）。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [goldmansachs/gs-quant](https://github.com/goldmansachs/gs-quant) | 14,826 | 2,083 | Python | Apache-2.0 | 2026-12-16 | **高盛开源的机构级量化工具包**。覆盖时间序列统计、风险因子归因、组合风险分析与衍生品建模，工业级 API 设计标杆。 |
| [ranaroussi/quantstats](https://github.com/ranaroussi/quantstats) | 8,092 | 1,355 | Python | Apache-2.0 | 2026-11-02 | **策略绩效评估与 Tearsheet 报告现代首选**。CAGR、Sharpe/Sortino/Calmar、最大回撤、月度热力图与基准对比一键输出（替代停更的 `pyfolio`）。 |
| [quantopian/pyfolio](https://github.com/quantopian/pyfolio) | 6,454 | 1,897 | Python/NB | Apache-2.0 | 2023-12-23 | Quantopian 经典组合风险与贝叶斯样本外归因库（原仓停更，可学指标体系或用 `quantstats`/`pyfolio-reloaded`）。 |
| [PyPortfolio/PyPortfolioOpt](https://github.com/PyPortfolio/PyPortfolioOpt) | 6,249 | 1,216 | Python | MIT | 2026-07-07 | Python 最经典易用的组合优化库：均值-方差有效前沿、Black-Litterman 观点融合、层次风险平价（HRP）、协方差收缩与离散股数取整。 |
| [JerBouma/FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) | 5,653 | 669 | Python | MIT | 2026-12-22 | **透明基本面与金融分析全能库**。内置 1,400+ 公式完全可审计的财务比率、估值模型、风险/绩效与宏观指标，并**原生提供 MCP Server**。 |
| [dcajasn/Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib) | 4,684 | 753 | Python/C++ | BSD-3-Clause | 2026-11-04 | **高阶风险优化与学术深度最强**。基于 CVXPY 支持 24 种风险度量（CVaR/EVaR/CDaR/UCI）、HRP/HERC/NCO、凯利增长、熵池化与稳健优化。 |
| [skfolio/skfolio](https://github.com/skfolio/skfolio) | 2,804 | 349 | Python | BSD-3-Clause | 2026-12-18 | **最契合现代 ML 流水线的组合优化库**。完全遵循 scikit-learn `fit/predict/Pipeline` API，并原生内置 **Combinatorial Purged Cross-Validation (CPCV)** 防泄露交叉验证。 |
| [pmorissette/ffn](https://github.com/pmorissette/ffn) | 2,707 | 402 | Python | MIT | 2026-12-17 | `bt` 回测引擎底层金融函数库，提供极其干净的净值、回撤、相关性与绩效汇总计算原语。 |
| [axiaoxin-com/investool](https://github.com/axiaoxin-com/investool) | 2,310 | 465 | Go | Apache-2.0 | 2025-06-07 | Go 实现的 A 股基本面体检、财报排雷选股与基金 4433 法则/持仓相似度筛选工具。 |
| [quantopian/empyrical](https://github.com/quantopian/empyrical) | 1,531 | 473 | Python | Apache-2.0 | 2024-07-26 | `zipline` 与 `pyfolio` 共同依赖的经典金融风险/绩效计算核心库，公式精炼清晰，极适合自研回测指标模块时逐行对照。 |
| [cvxgrp/cvxportfolio](https://github.com/cvxgrp/cvxportfolio) | 1,340 | 310 | Python | GPL-3.0 | 2026-04-27 | **斯坦福 Stephen Boyd 团队多期凸优化组合引擎**。将滑点、市场冲击成本、借券费、杠杆与换手约束统一建模为凸优化问题，理论与工程标杆。 |

---

### 赛道 13：衍生品定价、固定收益与量化金融工程

聚焦期权定价、隐含波动率曲面、利率曲线构建、自动微分（AD）与 GPU/Rust 高性能数值模拟（共 7 个）。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [lballabio/QuantLib](https://github.com/lballabio/QuantLib) | 7,948 | 2,439 | C++ | BSD-3-like | 2026-12-21 | **全球量化金融工程与衍生品定价工业标准**。固收利率曲线、期权/奇异衍生品定价、蒙特卡洛与有限差分 PDE，C++ Quant Dev 必学范本。 |
| [google/tf-quant-finance](https://github.com/google/tf-quant-finance) | 5,610 | 705 | Python | Apache-2.0 | 2026-12-21 | Google 开源高性能 TensorFlow 量化金融库，利用 GPU/TPU 并行加速蒙特卡洛模拟、PDE 求解与自动微分计算 Greeks。 |
| [FinancePy-Org/FinancePy](https://github.com/FinancePy-Org/FinancePy) | 3,286 | 506 | Python | GPL-3.0 | 2026-12-21 | 纯 Python + Numba 加速的衍生品定价与风险管理库（债券、利率互换、信用、外汇、股票期权），可读性远优于 C++ QuantLib。 |
| [avhz/RustQuant](https://github.com/avhz/RustQuant) | 1,861 | 221 | Rust | Apache-2.0 | 2026-10-04 | 纯 Rust 量化金融库：随机过程模拟、反向自动微分（AAD）、期权定价、曲线构建与数值优化。 |
| [dedwards25/Python_Option_Pricing](https://github.com/dedwards25/Python_Option_Pricing) | 852 | 164 | Python/NB | MIT | 2025-05-13 | 清晰教学向 Python 期权定价库（Black-Scholes、Black-76、隐含波动率求解与希腊字母推导）。 |
| [vollib/py_vollib](https://github.com/vollib/py_vollib) | 455 | 98 | Python | MIT | 2026-05-29 | 基于 Peter Jäckel 高精度“Let's Be Rational”算法的隐含波动率与期权 Greeks 快速计算标准库。 |
| [attack68/rateslib](https://github.com/attack68/rateslib) | 374 | 74 | Python/Rust | 自定义 | 2026-05-20 | 专注固定收益与利率衍生品定价（国债期货、IRS、跨币种基差曲线），核心亮点是内置高精度自动微分（AD）秒算 DV01 与风险敏感度。 |

---

### 赛道 14：系统化教材代码、经典研究笔记与 Awesome 资源索引

系统建立量化知识框架、持续追踪前沿论文与开源新工具的必收藏宝库（共 16 个）。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) | 31,630 | 4,630 | Markdown | 未声明 | 2026-12-22 | 全球最全的跨语言（Python/R/C++/Rust/Julia/Java）量化金融库、数据源与交易系统总目录。 |
| [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading) | 22,649 | 5,907 | Python/NB | MIT | 2026-12-21 | **量化机器学习第一必读源码库（第 3 版）**。从另类数据、Alpha 因子、GBDT、NLP、深度学习/RL 到组合风控与实盘，端到端全覆盖。 |
| [paperswithbacktest/awesome-systematic-trading](https://github.com/paperswithbacktest/awesome-systematic-trading) | 16,651 | 2,045 | Python/MD | 未声明 | 2026-12-11 | 系统化交易论文、策略、回测库、经典博客与书籍精选导航目录。 |
| [huseinzol05/Stock-Prediction-Models](https://github.com/huseinzol05/Stock-Prediction-Models) | 9,533 | 3,042 | Python/NB | Apache-2.0 | 2023-04-16 | **[ARCHIVED]** 汇总数十种 DL/RL 股价预测模型实验（极具反面教材与对比价值：警惕直接拟合价格曲线产生的“滞后平移假象”）。 |
| [Rockyzsu/stock](https://github.com/Rockyzsu/stock) | 9,242 | 1,699 | Python | BSD-3-Clause | 2026-04-17 | 《30天掌握量化交易》开源中文实战教程，适合快速熟悉 A 股数据处理与基础策略。 |
| [firmai/financial-machine-learning](https://github.com/firmai/financial-machine-learning) | 8,870 | 1,413 | Python | 未声明 | 2025-01-03 | 偏产业应用导向的金融机器学习、风控建模与财务数据分析工具集合。 |
| [georgezouq/awesome-ai-in-finance](https://github.com/georgezouq/awesome-ai-in-finance) | 6,837 | 1,041 | Markdown | CC0-1.0 | 2026-11-12 | 专注金融大模型（FinLLM）、多模态金融 AI 与深度学习交易策略的论文和仓库索引。 |
| [xuchonglang/investing-for-beginners](https://github.com/xuchonglang/investing-for-beginners) | 5,973 | 419 | Markdown | 自定义 | 2026-12-01 | 系统化中文美股、期权与加密货币投资知识框架，帮助理工科工程师快速补齐金融市场常识。 |
| [thuquant/awesome-quant](https://github.com/thuquant/awesome-quant) | 5,786 | 1,132 | Markdown | MIT | 2026-12-17 | 清华量化协会维护的中国市场 Quant 资源索引（本土数据源、竞赛、券商研报与书籍）。 |
| [wangzhe3224/awesome-systematic-trading](https://github.com/wangzhe3224/awesome-systematic-trading) | 5,575 | 874 | HTML/MD | MIT | 2026-12-19 | 覆盖股票、期货、期权、加密的系统化交易工程、低延迟系统与量化研发资源大全。 |
| [LLMQuant/quant-wiki](https://github.com/LLMQuant/quant-wiki) | 4,539 | 360 | Markdown | 未声明 | 2026-04-16 | 开源量化知识维基，覆盖策略思想、因子工程、市场微观结构与 AI 量化百科。 |
| [EliteQuant/EliteQuant](https://github.com/EliteQuant/EliteQuant) | 4,311 | 722 | Markdown | Apache-2.0 | 2024-06-15 | 量化建模、交易与组合管理经典线上资源合集。 |
| [cybergeekgyan/Quant-Developers-Resources](https://github.com/cybergeekgyan/Quant-Developers-Resources) | 4,298 | 517 | Python/MD | 未声明 | 2026-09-19 | 面向 Quant Developer / Researcher / Trader 的系统学习路径、C++/低延迟/数学面试与工程书单。 |
| [letianzj/QuantResearch](https://github.com/letianzj/QuantResearch) | 3,099 | 583 | Python/NB | MIT | 2023-08-26 | 结构清晰的量化研究、期权波动率与事件驱动回测实践笔记集合。 |
| [Hvass-Labs/Finance-Research](https://github.com/Hvass-Labs/Finance-Research) | 1,138 | 231 | Python/NB | MIT | 2026-07-03 | 极其严谨的长期资产配置、估值因子与跨期统计实证研究 Notebook。 |
| [QuantConnect/Research](https://github.com/QuantConnect/Research) | 839 | 201 | Python/NB | Apache-2.0 | 2024-05-17 | QuantConnect 官方团队开源的多市场量化研究 Notebook 合集。 |

---

## 三、核心技术栈横向对比矩阵

### 3.1 主流回测与执行引擎架构权衡矩阵

| 维度 | `vectorbt` | `bt` / `PyBroker` | `NautilusTrader` | `QuantConnect Lean` | `vnpy` / `Freqtrade` | `hftbacktest` |
| --- | --- | --- | --- | --- | --- | --- |
| **核心范式** | 纯向量化矩阵（NumPy+Numba） | 组合调仓树 / ML Walk-Forward | Rust 事件驱动 | C# 事件驱动 + 模块化管道 | Python 事件驱动 / 异步轮询 | Rust Tick/L2 队列事件驱动 |
| **执行速度** | 极快（秒级跑上万参数） | 快（日频多资产毫秒~秒级） | 极快（纳秒级时间戳） | 快（机构级多资产） | 中等（适合分钟~日频实盘） | 极快（全量逐笔订单簿） |
| **防未来函数** | 较弱（高度依赖写法自律） | 强（显式调仓/滚动切分） | 极强（严格事件时钟） | 极强（Point-in-Time） | 强（逐 Bar/Tick 推送） | 极强（含网络与撮合延迟） |
| **交易成本/微观建模** | 固定费率与简单滑点 | 固定/比例手续费与滑点 | 精细撮合/滑点/多账户 | 精细公司行为+保证金+期权 | 实用级费率与挂单模拟 | 限价单队列位置+延迟分布 |
| **研究→实盘同构** | 不负责实盘 | 不负责实盘（纯研究） | **100% 同构** | **100% 同构** | 高（专注实盘衔接） | 支持同构接入实盘做市 |
| **最佳适用场景** | 早期想法验证、大规模参数扫描 | ETF/股票日频权重轮动、ML 防过拟合检验 | 多市场专业策略、加密/外汇/期货实盘 | 美股/期权复杂公司行为、多资产机构研究 | 国内期货/股票（vnpy）、加密自动交易（Freqtrade） | 高频做市、订单簿微观结构策略 |

---

### 3.2 新一代 AI 金融/量化项目架构模式对比

| 项目 | 核心架构范式 | 关键技术栈 | 解决的核心问题 | 实盘适用性评估 |
| --- | --- | --- | --- | --- |
| **TradingAgents / CN** | LangGraph 有向图 + 多角色对抗辩论 | TS / Python + 多 LLM | 把基本面、技术面、舆情拆给独立角色并做多空辩论，降低单 Prompt 确认偏误 | **纯研究/决策参考**（无订单状态机与风控执行保证） |
| **RD-Agent + Qlib** | 假设生成 → 代码实现 → 确定性回测反馈闭环 | Python + LLM + 沙箱 + Qlib | 自动化因子挖掘与模型协同演化，产出可审计的确定性代码制品 | **极适合接入正规量化研发体系**（产出代码而非拍脑袋指令） |
| **QuantDinger** | 多进程微服务分布式 OS | Python + PG + Kafka + Redis | 用租约、Fencing Token 与独立交易 Worker 解决实盘并发、幂等与容错 | **偏向生产级自托管执行架构**（并发安全边界清晰） |
| **Vibe-Trading** | Agent-Native 工作台 + MCP + 证据绑定 | FastAPI + React + MCP | 打通自然语言研究意图 → 结构化回测 → 影子账户/人工确认下单，防数据漂移 | **适合个人混合研究与半自动确认执行** |
| **daily_stock_analysis** | Serverless 定时采集 + 结构化打分推送 | Python + SQLite + Actions | 零运维成本的每日盘后复盘与多渠道告警推送 | **盘后盯盘/监控辅助工具**（非交易引擎） |
| **Kronos** | 金融专用时序基础模型 | PyTorch + 层级 VQ Tokenizer | 直接从原始 OHLCV K 线预训练抽取市场微观结构表征与概率分布 | **模型/特征层组件**（需配合严格回测与风险模型使用） |
| **AI-Trader / nof0** | 多模型统一市场评测竞技场 | Python / Go | 在相同行情和资金约束下横向评测不同 LLM/Agent 策略的实证表现 | **评测基准平台**（用于验证 AI 策略真实有效性） |

---

### 3.3 组合优化与风控库选型对比

| 对比项 | `PyPortfolioOpt` | `Riskfolio-Lib` | `skfolio` | `cvxportfolio` |
| --- | --- | --- | --- | --- |
| **上手门槛** | 最低（文档最友好） | 中（参数极其丰富） | 低（原生 scikit-learn API） | 中高（凸优化理论背景） |
| **支持的风险模型** | 方差、半方差、CVaR、HRP、Black-Litterman | 24 种风险度量（CVaR/EVaR/CDaR/UCI）、HRP/HERC/NCO、熵池化 | 均值-风险、HRP/HERC、风险预算、分布稳健优化（DRO） | 多期马科维茨 + 杠杆/做空/风险约束 |
| **交易成本与多期优化** | 仅单期 L2 正则近似 | 单期为主 | 单期 + 换手/交易成本约束 | **原生多期动态规划与市场冲击建模** |
| **防过拟合交叉验证** | 无内置 | 基础回测 | **内置 Combinatorial Purged CV & 压力测试** | 紧耦合多期回测模拟器 |
| **首选场景** | 快速原型、教学与常规 ETF 配置 | 尾部风险控制、另类资产风控研究 | **现代 Python 量化研究平台首选组合层** | 资金体量较大、需精确控制换手与冲击成本的组合 |

---

### 3.4 金融数据存储引擎按量级选型表

| 数据规模与频率 | 推荐开源方案 | 核心理由 |
| --- | --- | --- |
| **个人日频 / 数十~数千只 ETF & 股票**（MB ~ 数 GB） | **Parquet + DuckDB + Polars** | 零独立进程、原子文件替换、SQL `ASOF JOIN` 极方便、易备份与迁移 |
| **中频分钟线 / 全市场多因子历史版本管理**（数十 GB ~ TB） | **ArcticDB** 或 **DuckDB + 分区 Parquet** | `ArcticDB` 支持快照 Time-Travel 与对象存储直连，防止历史数据修订破坏复现性 |
| **海量全市场逐笔 Tick / 团队级多维 OLAP**（TB 级） | **ClickHouse** 或 **QuestDB** | `ClickHouse` 擅长超大体量历史聚合与因子扫描；`QuestDB` 专注超低延迟写入与时序 `ASOF JOIN` |
| **业务状态表与行情库同构**（中小团队全栈） | **TimescaleDB**（PostgreSQL 扩展） | 单套 PG 运维成本，兼顾关系型强事务与自动时间分区 |

---

## 四、源码架构精读地图（按设计思想拓宽工程视野）

在资料搜集与广泛阅读阶段，**按“架构设计命题”定向拆读代表性仓库**，比从头通读单一大型单体框架收获大得多：

| 你想打开哪方面架构思路？ | 最值得精读的 3–5 个仓库 | 重点看什么设计？ |
| --- | --- | --- |
| **1. 极简优雅的事件流与插件解耦** | `paradigmxyz/artemis` · `vnpy/vnpy` · `ricequant/rqalpha` · `shinnytech/tqsdk-python` · `pmorissette/bt` | `Artemis` 的 `Collector → Strategy → Executor` 三段式抽象；`rqalpha` 的 Mod 生命周期钩子；`tqsdk` 的协程响应式状态同步；`bt` 的树状可组合 `Algo` 策略管道。 |
| **2. 金融级零差错账本与资金状态机** | `tigerbeetle/tigerbeetle` · `beancount/beancount` · `formancehq/ledger` · `portfolio-performance/portfolio` · `OpenByteInc/QuantDinger` | 复式记账不变式、确定性仿真测试（VOPR）、多币种持仓批次与成本基数核算、精确 TWR/IRR 计算、以及 `QuantDinger` 用 PG 租约 + Fencing Token 解决实盘并发重入。 |
| **3. 超低延迟与高吞吐内核工程** | `LMAX-Exchange/disruptor` · `exchange-core/exchange-core` · `OpenHFT/Chronicle-Queue` · `nautechsystems/nautilus_trader` · `nkaz001/hftbacktest` | 无锁环形队列与缓存行填充、零 GC 内存结构、mmap 事件溯源重放、Rust 核心 + PyO3 零拷贝绑定、订单簿排队位置与网络双边延迟建模。 |
| **4. 跨数据源标准化与多通道适配** | `openbq-org/OpenBB` · `ccxt/ccxt` · `pmxt-dev/pmxt` · `openctp/openctp` · `bmoscon/cryptofeed` | 如何把几十个字段/协议/限流各异的上游数据源或交易所归一化为统一模型，同时保留原始报错、限流退避与通道特有元数据。 |
| **5. 科学防过拟合与严谨统计校验** | `skfolio/skfolio` · `edtechre/pybroker` · `bashtage/arch` · `py-why/dowhy` · `QuantConnect/Lean` | Combinatorial Purged CV、Walk-Forward 样本内外滚动、Bootstrap / Hansen SPA 检验、因果安慰剂检验、Point-in-Time 点时防未来函数。 |
| **6. AI Agent 与确定性量化算力的融合** | `microsoft/RD-Agent` · `HKUDS/Vibe-Trading` · `TauricResearch/TradingAgents` · `JerBouma/FinanceToolkit` · `dgunning/edgartools` | 如何用 MCP 把确定性金融计算/财报解析暴露给 LLM；如何用 Evidence-State Binding 绑定数据快照；如何让 LLM 生成确定性代码交由回测引擎验收而非直接裸下单。 |

---

## 五、选型避坑指南与工程红线

1. **警惕「化石级高 Star 项目」**：`backtrader`（24.0k）、`zipline`（20.3k）、`gekko`（10.2k，已归档）、`zenbot`（8.2k，已归档）、`pyfolio`（6.5k）、`alphalens`（4.5k）、`ib_insync`（3.3k，已归档）、`Polymarket/py-clob-client`（1.2k，已归档）均已停更或归档。新工程优先采用其活跃继任者（`ib_async`、`quantstats`、`skfolio`、`vectorbt`、`NautilusTrader`、`zipline-reloaded`）。
2. **警惕开源协议传染性**：`FinceptTerminal`、`OpenStock`、`Ghostfolio`、`Wealthfolio`、`Rotki`、`backtesting.py`、`nofx`、`QuantMind`、`TDengine`、`cinar/indicator` 采用 **AGPL-3.0**（即使仅自托管提供 Web 服务，修改后也须开源）；`freqtrade`、`go-stock`、`lumibot`、`cvxportfolio`、`FinancePy` 为 **GPL-3.0**；`vectorbt`、`OpenBB`、`ArcticDB`、`StockSharp` 使用自定义或商业双协议。构建闭源或商业产品时优先采用 **MIT / Apache-2.0 / BSD** 技术栈。
3. **警惕「AI 炒股多 Agent」的实盘幻觉**：LLM 存在采样随机性（难复现）、训练语料时间泄露（在历史回测中“早已背过历史牛熊和财报”）以及缺乏幂等订单风控状态机三大局限。**正确分工是：LLM 负责研报/新闻消化、策略假设提出与代码生成；确定性程序负责数据校验、回测、组合优化、风控与执行。**
4. **警惕加密/链上/预测市场机器人的供应链安全风险**：社区已多次曝光伪装成高收益套利机器人的恶意仓库，通过混淆脚本或隐藏依赖窃取钱包私钥与 API Key。任何涉及真实资金的项目务必**逐行审计依赖与网络出站**，先在隔离环境与模拟盘充分验证。
5. **死守回测五大金融工程红线**：
   - **未来函数（Look-ahead Bias）**：严禁使用当日收盘信号同日收盘成交，宏观/财报必须按真实发布日（Point-in-Time / ALFRED）对齐。
   - **幸存者偏差（Survivorship Bias）**：历史成分股不能只拿今天仍存活的标的回测。
   - **复权口径混淆（Price-only vs Total-return）**：债券 ETF、高股息标的缺分红再投资复权会系统性低估年化收益 3%–6%。
   - **交易成本与流动性缺失**：忽略手续费、滑点、涨跌停、停牌与市场冲击的高频换手策略回测全是空中楼阁。
   - **多重检验过拟合**：反复调参必出“圣杯”，必须强制引入 Walk-Forward、Purged CV、SPA/Deflated Sharpe 等统计检验。

---

## 六、面向不同目标的分层学习路线与参考技术栈

### 路线 A：自建「个人 AI 辅助量化研究与策略框架」

- **数据层**：借鉴 `OpenBB` Provider 协议 + `yfinance`/`AKShare`/`edgartools`/`同花顺 Financial-API` + `pandas_market_calendars` + **Parquet + DuckDB + Polars**
- **回测与统计校验**：`vectorbt`（矩阵向量化思想）+ `pmorissette/bt`（树状权重调仓流水线）+ `edtechre/pybroker`（Walk-Forward & Bootstrap）+ `bashtage/arch`（波动率与 SPA 防窥探检验）
- **组合优化与报告**：`skfolio`（Purged CV + 现代组合优化）+ `ranaroussi/quantstats`（Tearsheet 归因报告）+ `portfolio-performance` 收益核算思路
- **前端可视化**：`tradingview/lightweight-charts`
- **AI 赋能闭环**：精读 `microsoft/RD-Agent` + `microsoft/qlib`（假设→代码制品→确定性回测演化）+ `HKUDS/Vibe-Trading`（证据绑定）+ `FinanceToolkit` MCP 封装

### 路线 B：构建机构级 / 高性能多资产事件驱动与实盘系统

- **引擎核心**：`nautechsystems/nautilus_trader`（Rust+Python 回测实盘同构）· `QuantConnect/Lean`（多资产与公司行为）· `vnpy/vnpy`（国内期货/股票）· `OpenByteInc/QuantDinger`（分布式微服务与 Fencing Token 实盘容错）
- **低延迟与账本进阶**：`LMAX-Exchange/disruptor` · `aeron` · `Chronicle-Queue` · `exchange-core` · `tigerbeetle` · `quickfix`
- **数据与实盘通道**：`QuestDB` / `ClickHouse` / `ArcticDB` + `ib_async` / `alpaca-py` / `ccxt` / `openctp` / `tqsdk-python`；高频做市精读 `hftbacktest` 与 `hummingbot`

### 路线 C：基本面投研、宏观计量与金融工程进阶

- **基本面 & 财报研究**：`FinanceToolkit` + `edgartools` + `fredapi`（ALFRED）+ `virattt/dexter` / `FinRobot`
- **因子、计量与金工研报**：`machine-learning-for-trading`（第 3 版）+ `QuantsPlaybook` + `statsmodels` + `arch` + `dowhy` + `51bodila/quant-trading-math`
- **衍生品与固收**：`FinancePy`（易读入门）→ `QuantLib` / `RustQuant` / `rateslib` / `tf-quant-finance` / `gs-quant`

---

## 七、总结

综合 2026 年底 GitHub 全部 **14 大赛道、244 个代表性开源项目**的横向梳理，可以沉淀为 **五条最具长期价值的工程洞察**：

1. **关注度与工程护城河呈“双峰并立”**：AI 金融多 Agent 与基础大模型（`TradingAgents`、`daily_stock_analysis`、`ai-hedge-fund`、`Kronos`、`Vibe-Trading`、`AI-Trader`）正在快速重塑投研交互体验，但真正守住策略研究下限与实盘安全上限的，仍然是 `Qlib`、`NautilusTrader`、`Lean`、`vnpy`、`Freqtrade`、`vectorbt`、`DuckDB/Polars/ClickHouse/ArcticDB`、`skfolio`、`QuantStats` 与 `TigerBeetle/Disruptor` 这些确定性工程底座。
2. **跨界阅读「账本、低延迟引擎、统计计量」最容易打开架构格局**：跳出单一“写策略脚本”视角，去读 `TigerBeetle`/`Beancount` 的复式账本不变式、`Artemis`/`tqsdk` 的极简事件流抽象、`Disruptor`/`Chronicle` 的确定性事件溯源、以及 `skfolio`/`arch`/`DoWhy` 的防过拟合统计检验，往往比多看十个雷同的 K 线回测脚本更有启发。
3. **「控制面与计算面解耦 + Python 只当算力」已成跨语言黄金范式**：无论是 `NautilusTrader`（Rust 内核）、`FinceptTerminal`（C++ 桌面）、`QuantDinger`（分布式微服务），还是通过 MCP/HTTP 把无状态 Python 算力暴露给上层 Web/Agent 宿主，都在刻意把**调度、状态、权限、账本、风控**与**纯数学/策略计算**彻底隔离。
4. **AI 赋能的最高杠杆点在「信息压缩」与「确定性代码闭环」**：用多 Agent + `edgartools`/`FinanceToolkit` 加速非结构化信息结构化，用 `RD-Agent`/`AlphaGPT` 范式产出可版本化、可审计、可由确定性回测引擎验收的策略/因子代码制品，才能真正把大模型能力转化为可持续复利的投研生产力。
5. **用模块化组合代替追寻“银弹全能框架”**：没有任何单个仓库能同时做到极致研究速度、极强防过拟合校验、零误差实盘风控与完美可视化；沿着「数据源 → 列式存储 → 计量/因子/AI → 向量化筛选 & Purged CV → 账本与 Tearsheet → 事件驱动实盘」按需组合最佳实践，才是开源量化时代的最优解。
