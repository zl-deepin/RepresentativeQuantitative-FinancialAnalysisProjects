# 2026 量化策略、因子工程、策略迭代、LLM 量化与自动交易高 Star 开源项目深度拓展调研报告（`>= 380` ⭐ 精选）

> **调研日期**：2026-12-23
> **数据来源**：GitHub REST Search API 五轮实时检索 + Google 交叉核验（所有 Star / Fork / 协议 / 最近更新日期均为 **2026-12-23 当日实时核验值**）
> **收录门槛与规模**：严格执行 **`Star >= 380`** 门槛并剔除所有泛软件/模型量化/噪音仓库，同时与本仓前两篇报告（[2026-12-22 全景报告 276 项](./2026-12-22-representative-quant-finance-projects.md) + [2026-12-23 因子/主动交易/深研/政策专题 60 项](./2026-12-23-factors-active-trading-research-reports-policy-projects.md)，合计 336 项）**100% 严格去重**，本次新增精选 **150 个**（Star 区间 `384 – 44,620`）高价值量化、策略、因子、迭代、LLM 量化与自动交易代表性开源工程，按 **8 大实战赛道**系统拆解（三篇报告累计去重覆盖 **486 个**开源金融与量化标杆仓库）。
> **合规与选型提示**：已归档（`[ARCHIVED]`）或采用强传染协议（`AGPL-3.0` / `GPL-3.0`）的仓库均已在表中显式标明，供架构选型与源码研读时快速规避风险。

---

## 目录

- [一、全景概览与核心演进趋势](#一全景概览与核心演进趋势)
  - [1.1 本期跨赛道 Top 25 高 Star 速览榜](#11-本期跨赛道-top-25-高-star-速览榜)
  - [1.2 从“写策略”到“工业化迭代与自治执行”的现代量化闭环架构](#12-从写策略到工业化迭代与自治执行的现代量化闭环架构)
  - [1.3 本轮 150 项高星工程折射的六大核心工程趋势](#13-本轮-150-项高星工程折射的六大核心工程趋势)
- [二、8 大实战赛道深度盘点（150 个新增 `>= 380` ⭐ 项目）](#二8-大实战赛道深度盘点150-个新增--380--项目)
  - [赛道 1：LLM 量化智能体、Agent Skills、交易 MCP 协议与防未来函数评测（32 个）](#赛道-1llm-量化智能体agent-skills交易-mcp-协议与防未来函数评测)
  - [赛道 2：因子工程、GPU/Polars 极速因子清洗、指标编译与自动 Alpha 工厂（14 个）](#赛道-2因子工程gpupolars-极速因子清洗指标编译与自动-alpha-工厂)
  - [赛道 3：策略自动化迭代、实验追踪、进化算法、在线学习与深度强化学习（18 个）](#赛道-3策略自动化迭代实验追踪进化算法在线学习与深度强化学习)
  - [赛道 4：中国 A 股/期货本土量化、缠论、通达信 Rust/Go 协议与 QMT/CTP 实盘生态（23 个）](#赛道-4中国-a-股期货本土量化缠论通达信-rustgo-协议与-qmtctp-实盘生态)
  - [赛道 5：跨语言专业回测、机构级风控定价与系统化多策略框架（18 个）](#赛道-5跨语言专业回测机构级风控定价与系统化多策略框架)
  - [赛道 6：期权波动率、统计套利、配对交易与多市场经典选股策略库（11 个）](#赛道-6期权波动率统计套利配对交易与多市场经典选股策略库)
  - [赛道 7：多市场自动交易机器人、统一执行网关、券商/交易所协议与低延迟接口（22 个）](#赛道-7多市场自动交易机器人统一执行网关券商交易所协议与低延迟接口)
  - [赛道 8：订单流终端、PineScript 运行时、开源图表工作站与量化体系学习蓝图（12 个）](#赛道-8订单流终端pinescript-运行时开源图表工作站与量化体系学习蓝图)
- [三、关键工程决策横向对比矩阵](#三关键工程决策横向对比矩阵)
  - [3.1 LLM 量化 Agent 架构四代演进与关键补丁对比](#31-llm-量化-agent-架构四代演进与关键补丁对比)
  - [3.2 策略持续迭代与抗过拟合 MLOps 技术栈选型](#32-策略持续迭代与抗过拟合-mlops-技术栈选型)
  - [3.3 中国 A 股/期货行情协议与实盘执行通道对比](#33-中国-a-股期货行情协议与实盘执行通道对比)
  - [3.4 跨语言高性能回测/执行与订单流终端对比](#34-跨语言高性能回测执行与订单流终端对比)
- [四、高价值源码精读清单与避坑红线](#四高价值源码精读清单与避坑红线)
- [五、面向自研多资产量化平台的可直接借鉴落地点](#五面向自研多资产量化平台的可直接借鉴落地点)

---

## 一、全景概览与核心演进趋势

### 1.1 本期跨赛道 Top 25 高 Star 速览榜

| 排名 | 项目 | Star | Fork | 主语言 | 协议 | 最近更新 | 核心标签 | 一句话核心价值 |
| ---: | --- | ---: | ---: | --- | --- | --- | --- | --- |
| 1 | [ray-project/ray](https://github.com/ray-project/ray) | 44,620 | 8,455 | Python | Apache-2.0 | 2026-12-23 | 分布式算力与调参 | 机构级大规模量化并行计算与 RL 标准底座（Apache-2.0） |
| 2 | [mlflow/mlflow](https://github.com/mlflow/mlflow) | 29,376 | 6,792 | Python | Apache-2.0 | 2026-12-23 | 策略迭代实验追踪 | 量化因子/模型/Agent 策略迭代的工业级实验追踪与模型注册表（Apache-2.0） |
| 3 | [shap/shap](https://github.com/shap/shap) | 25,944 | 3,840 | Python/NB | MIT | 2026-12-22 | 因子归因与可解释性 | 博弈论 Shapley 值机器学习归因标准库（MIT） |
| 4 | [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | 24,373 | 2,774 | Python | Apache-2.0 | 2026-12-23 | 弹性量化流水线编排 | 现代 Python 工作流编排引擎（Apache-2.0），用于构建盘前数据同步、盘后因子重算、模型滚动重训与失败自动重试的弹性生产调度 DAG |
| 5 | [dagster-io/dagster](https://github.com/dagster-io/dagster) | 16,581 | 2,514 | Python | Apache-2.0 | 2026-12-22 | 资产血缘数据编排 | 软件定义资产（SDA）驱动的数据与研究编排平台（Apache-2.0） |
| 6 | [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | 11,208 | 1,567 | Python | MIT | 2026-12-23 | LLM 交易 Skills | 头部美股/量化 Claude Code 交易技能套件 |
| 7 | [TraderAlice/OpenAlice](https://github.com/TraderAlice/OpenAlice) | 7,583 | 1,187 | TypeScript | AGPL-3.0 | 2026-12-21 | 多资产 AI 交易台 | 「一人华尔街」多资产 AI 交易智能体（AGPL-3.0 协议） |
| 8 | [LuckyOne7777/LLM-Trading-Lab](https://github.com/LuckyOne7777/LLM-Trading-Lab) | 7,571 | 1,551 | Python | 未声明 | 2026-06-24 | 实盘微盘实验 | 真实资金 LLM 托管微盘股组合实证仓库 |
| 9 | [DEAP/deap](https://github.com/DEAP/deap) | 6,474 | 1,171 | Python | LGPL-3.0 | 2026-04-17 | 分布式遗传进化引擎 | Python 最权威的演化计算框架（GA / GP / NSGA-II 多目标进化）（LGPL-3.0） |
| 10 | [online-ml/river](https://github.com/online-ml/river) | 6,150 | 829 | Python | BSD-3-Clause | 2026-12-22 | 在线增量学习 | Python 流式在线机器学习标杆（BSD-3-Clause） |
| 11 | [fmzquant/strategies](https://github.com/fmzquant/strategies) | 6,090 | 1,904 | Markdown/多语言 | 未声明 | 2025-04-30 | 多语言经典策略宝库 | 发明者量化（FMZ）官方高 Star 策略源码合集，囊括 JavaScript/Python/C++/PineScript/麦语言编写的网格、趋势、套利与做市经典范例 |
| 12 | [chrisleekr/binance-trading-bot](https://github.com/chrisleekr/binance-trading-bot) | 5,643 | 1,166 | TypeScript | Apache-2.0 | 2026-12-23 | 插件化自动交易+AI | 长期霸榜且持续活跃的 TypeScript 币安自动交易机器人（Apache-2.0）：支持插件化策略、历史回测、实时 Web 看板并已新增 AI Agent 接入能力 |
| 13 | [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | 4,798 | 711 | Python | 自定义 | 2026-12-09 | Claude 交易生态 | Claude 量化与交易生态资源总目 |
| 14 | [gbeced/pyalgotrade](https://github.com/gbeced/pyalgotrade) | 4,682 | 1,380 | Python | 自定义 | 2026-11-13 | 经典 Python 事件引擎 | [ARCHIVED] 早期 Python 事件驱动回测引擎先驱，架构极度简洁清晰（Strategy/Broker/Feed/Analyzer 四层分离），适合作为轻量回测器教学范本 |
| 15 | [grananqvist/Awesome-Quant-Machine-Learning-Trading](https://github.com/grananqvist/Awesome-Quant-Machine-Learning-Trading) | 4,187 | 715 | Markdown/多语言 | 未声明 | 2025-05-21 | ML 量化资源权威目录 | 聚焦机器学习与深度学习在量化交易中落地的高 Star 精选文献、库与工程总目录 |
| 16 | [knowm/XChange](https://github.com/knowm/XChange) | 4,101 | 1,993 | Java | MIT | 2026-12-23 | Java 60+ 交易所统一库 | Java 生态版 CCXT（MIT）：统一抽象 60+ 数字资产交易所的行情、账户与交易接口，是 JVM 量化/套利系统的事实标准连接层 |
| 17 | [mpquant/Ashare](https://github.com/mpquant/Ashare) | 3,976 | 675 | Python | 未声明 | 2025-12-24 | 极简 A 股双源行情 | 极简零依赖的 A 股实时日线/分钟线行情 API，内置新浪 + 腾讯双数据核心自动故障切换，代码极其精炼，适合直接作为兜底行情源借鉴 |
| 18 | [cuemacro/finmarketpy](https://github.com/cuemacro/finmarketpy) | 3,832 | 522 | Python | Apache-2.0 | 2026-04-16 | 宏观多资产事件研究 | 机构宏观/外汇/多资产回测与事件研究库（Apache-2.0，前身 PyThalesians） |
| 19 | [himself65/finance-skills](https://github.com/himself65/finance-skills) | 3,722 | 418 | JavaScript | MIT | 2026-11-04 | AI 投研 Skills | 轻量模块化 AI 金融分析技能库，重点封装财报拆解、估值对比与市场复盘的标准指令契约 |
| 20 | [shidenggui/easyquant](https://github.com/shidenggui/easyquant) | 3,713 | 1,254 | Python | 未声明 | 2025-03-27 | A 股事件量化框架 | 国内早期高影响力 Python 股票量化框架（与 `easytrader` 同作者），结构极简地示范了行情推送引擎与多策略事件回调解耦 |
| 21 | [pst-group/pysystemtrade](https://github.com/pst-group/pysystemtrade) | 3,712 | 1,116 | Python | GPL-3.0 | 2026-11-02 | 系统化期货 CTA 圣经 | Rob Carver 名著《Systematic Trading》官方开源 Python 全栈系统（GPL-3.0） |
| 22 | [jones2000/HQChart](https://github.com/jones2000/HQChart) | 3,442 | 834 | JavaScript | Apache-2.0 | 2026-12-09 | 国产全市场 K 线引擎 | 工业级开源全市场 K 线与筹码图表引擎（Apache-2.0） |
| 23 | [LLMQuant/quant-mind](https://github.com/LLMQuant/quant-mind) | 3,312 | 529 | Python | MIT | 2026-08-15 | 量化知识检索引擎 | Agent-Native 量化投研知识抽取与检索框架（MIT） |
| 24 | [marketcalls/openalgo](https://github.com/marketcalls/openalgo) | 3,202 | 1,551 | Python | AGPL-3.0 | 2026-12-23 | 多券商开源执行网关 | 极高活跃度的开源统一算法交易执行中枢（AGPL-3.0） |
| 25 | [jarrodwatts/jev-trader](https://github.com/jarrodwatts/jev-trader) | 3,183 | 602 | TypeScript | MIT | 2026-10-13 | 链上逐块 AI 自动交易 | 在高性能链 Monad 上实现 「每个区块一次 AI 自动交易决策」（MIT），展示超低延迟链上状态读取 + AI 信号执行的极限原型 |

---

### 1.2 从“写策略”到“工业化迭代与自治执行”的现代量化闭环架构

前两篇调研分别搭建了「全生命周期基础设施」与「深度投研/基本面/政策研究」版图；本期 **150 个高星工程**重点补齐了最贴近实战赚钱与长期演进的三大断层——**工业级策略迭代治理、中国本土行情/QMT/缠论执行栈、以及带严格风控闸门与防未来函数评测的新一代 LLM 量化闭环**：

```mermaid
flowchart TD
    D["1. 高速多源与本土协议层<br/>CNEquity(86日更PIT) / eltdx(Rust+MCP) / tdxrs / Ashare / dukascopy-node / aktools"] --> F["2. 极速因子清洗、指标编译与订单流特征<br/>AlphaPurify(Polars) / spectre(GPU) / kand(Rust+WASM) / MyTT / chan.py / 11charts(Footprint)"]
    F --> I["3. 工业级策略迭代与自动寻优中枢<br/>Ray(分布式调参) + MLflow(实验版本) + Dagster(资产血缘) + DEAP(遗传进化) + River(在线抗漂移) + SHAP(因子归因)"]
    F --> L["4. LLM 量化智能体与防篡改记忆<br/>LangAlpha / Trading-R1 / QuantGPT / Loopera / OpenAlice + tradememory-protocol(SHA-256) + risk-aware-trading-agents(防未来函数)"]
    I --> V["5. 严格回测验真、组合优化与衍生品风控<br/>pysystemtrade(CTA) / arbitragelab(OU/Copula) / optopsy / NVIDIA cuOpt(GPU组合) / qsx-strategy-score / ORE & Strata"]
    L --> V
    V --> E["6. 统一执行网关、Fail-Closed 闸门与多市场实盘<br/>openalgo / EasyXT(MiniQMT) / ctpbee(期货CTP) / okx agent-trade-kit / alpaca-mcp-server / rust-ibapi / astra-quant(62道风控)"]
    E -. "实盘成交与滑点归因回流" .-> I
    E -. "结果加权记忆召回(Outcome Recall)" .-> L
```

---

### 1.3 本轮 150 项高星工程折射的六大核心工程趋势

1. **LLM 量化正在走出“玩具多 Agent 聊天室”，走向「防未来函数评测 + 审计记忆链 + 硬件级 Fail-Closed 风控闸门」**
   2025 年早期大量 LLM 交易仓库存在“模型记忆泄露未来新闻”与“无风控直接下单”的致命缺陷。2026 下半年涌现的 `risk-aware-trading-agents`（严格 PIT 新闻回测榜单）、`tradememory-protocol`（结果加权记忆召回 + SHA-256 不可篡改审计链）、`astra-quant-agent`（62 道 Fail-Closed 硬风控闸门）与 `TauricResearch/Trading-R1`（强化学习推理模型）标志着 LLM 量化进入严肃工程化阶段。
2. **主流券商、交易所与数据源全面官方化 MCP Server**
   不再依赖脆弱爬虫或非官方胶水：`alpacahq/alpaca-mcp-server`（美股/ETF/期权/加密）、`okx/agent-trade-kit`（OKX 官方全产品）、`akfamily/aktools`（AKShare 官方）、`electkismet/eltdx`（Rust 通达信行情 MCP）与 `rootSunc/CNEquity`（A 股 86 个 PIT 日更数据集原生 MCP）已形成「确定性数据/执行工具层 + 上层任意 AI Agent」的清晰分层。
3. **「策略迭代基础设施（MLOps for Quant）」比单个神奇策略更值钱**
   专业量化团队的壁垒早已不是一两个指标，而是迭代吞吐率与防过拟合纪律：`Ray`（分布式搜索）+ `Dagster`（数据血缘与重算）+ `MLflow`（参数/代码/数据快照版本化）+ `SHAP`（因子贡献漂移监控）+ `River`（在线抗概念漂移）+ `AmpyFin` / `qsx-strategy-score`（策略自动验真晋级）构成了可持续复利的策略工厂。
4. **Rust / Polars / PyTorch GPU 全面改写“本土老协议”与因子清洗性能天花板**
   从通达信协议的 `pytdx` → Rust 重写版 `tdxrs` / `eltdx`，从 Pandas 因子清洗 → Polars 驱动的 `AlphaPurify` 与 PyTorch GPU 驱动的 `spectre`，从传统 TA-Lib → Rust+Python+WASM 三端统一的 `kand`，以及 NVIDIA `cuOpt` GPU 组合优化，单机投研吞吐量在 2026 年实现了 10×~100× 级跃升。
5. **系统化期货 CTA、期权卖方自动化与严格统计套利重新成为高胜率开源热点**
   除趋势与多因子外，以 `pysystemtrade`（Rob Carver 波动率目标 CTA 体系）、`arbitragelab`（OU 最优边界 + Copula + 卡尔曼滤波）、`volatility-trading`（五类已实现波动率估计子）和 `thetagang` / `zeus-options-terminal` 为代表的非方向性收益与衍生品工程在开源社区持续高热度沉淀。
6. **订单流微观可视化与 Pine Script 跨平台运行时打破了闭源终端垄断**
   `11charts-app` 与浏览器端 `tradoor` 把曾属于数千美元闭源软件（Bookmap / Sierra Chart）的 Footprint、CVD、TPO 与盘口流动性热力图彻底开源；`LuxAlgo/PineTS` 更是允许把海量 TradingView Pine Script 策略直接运行在本地 Node.js 与自研浏览器终端中。

---

## 二、8 大实战赛道深度盘点（150 个新增 `>= 380` ⭐ 项目）

### 赛道 1：LLM 量化智能体、Agent Skills、交易 MCP 协议与防未来函数评测

2026 年爆发最快的量化开源方向（共 **32 个**，最低 `385 ⭐`，最高 `11,208 ⭐`）：从 `Trading-R1` 推理强化学习、`tradememory-protocol` 防篡改决策记忆链、`risk-aware-trading-agents` 防未来函数新闻榜单，到 **Alpaca / OKX / AKShare / Polymarket / MetaTrader 5** 官方与社区标准化交易 MCP Server。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | 11,208 | 1,567 | Python | MIT | 2026-12-23 | **头部美股/量化 Claude Code 交易技能套件**。覆盖大盘择时、技术图表形态、宏观经济日历、多因子条件选股与盈亏复盘，适合研究如何把离散金融分析拆成可组合 Agent Skills。 |
| [TraderAlice/OpenAlice](https://github.com/TraderAlice/OpenAlice) | 7,583 | 1,187 | TypeScript | AGPL-3.0 | 2026-12-21 | **「一人华尔街」多资产 AI 交易智能体**（AGPL-3.0 协议）。覆盖美股、加密、大宗商品、外汇与宏观，打通研究、信号与执行全流程，适合借鉴多资产统一上下文与工具编排。 |
| [LuckyOne7777/LLM-Trading-Lab](https://github.com/LuckyOne7777/LLM-Trading-Lab) | 7,571 | 1,551 | Python | 未声明 | 2026-06-24 | **真实资金 LLM 托管微盘股组合实证仓库**。完整公开大模型在真实美股微盘组合中的每日决策日志、调仓记录与净值对照，是评估纯 LLM 交易上限与失效模式的绝佳样本。 |
| [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | 4,798 | 711 | Python | 自定义 | 2026-12-09 | **Claude 量化与交易生态资源总目**。系统聚合面向 Claude Code 的金融 MCP Server、链上/美股交易 Skills、回测插件与提示词工作流。 |
| [himself65/finance-skills](https://github.com/himself65/finance-skills) | 3,722 | 418 | JavaScript | MIT | 2026-11-04 | 轻量模块化 AI 金融分析技能库，重点封装财报拆解、估值对比与市场复盘的标准指令契约。 |
| [LLMQuant/quant-mind](https://github.com/LLMQuant/quant-mind) | 3,312 | 529 | Python | MIT | 2026-08-15 | **Agent-Native 量化投研知识抽取与检索框架**（MIT）。把研报、论文公式、因子定义和策略假设结构化沉淀，解决 LLM 量化研究「无长期知识复利」的痛点。 |
| [TNT-Likely/PanWatch](https://github.com/TNT-Likely/PanWatch) | 2,718 | 481 | Python | MIT | 2026-12-21 | 基于 TradingAgents 架构构建的 **A 股/港股/美股 AI 盯盘与持仓洞察系统**（MIT），具备实时异动告警、盘面归因与组合风险提示。 |
| [6551Team/opennews-mcp](https://github.com/6551Team/opennews-mcp) | 2,454 | 196 | Python | MIT | 2026-09-14 | **实时财经新闻聚合 + AI 评级 + 交易信号 MCP Server**（MIT）。标准化向任意大模型/Agent 暴露低延迟结构化快讯与情绪打分流。 |
| [ginlix-ai/LangAlpha](https://github.com/ginlix-ai/LangAlpha) | 2,433 | 411 | Python | Apache-2.0 | 2026-12-23 | **「金融市场版 Claude Code」**（Apache-2.0）。将代码智能体的自主规划、工具调用与沙箱执行能力引入行情分析、因子研究与策略开发闭环。 |
| [oficcejo/aiagents-stock](https://github.com/oficcejo/aiagents-stock) | 2,166 | 611 | Python | 未声明 | 2026-10-10 | 面向 A 股的复合多 AI 分析师团队盯盘系统：集成**游资龙虎榜跟踪、板块轮动预警、关键点位实时监控**，并预留 MiniQMT 实盘对接通道。 |
| [akfamily/aktools](https://github.com/akfamily/aktools) | 1,611 | 261 | Python | MIT | 2026-12-23 | **AKShare 官方 HTTP API 与 MCP Server**（MIT）。让非 Python 语言（Go/Rust/TS）及 Claude/Cursor 等 AI Agent 零胶水直连 AKShare 庞大中国金融数据库。 |
| [mnemox-ai/tradememory-protocol](https://github.com/mnemox-ai/tradememory-protocol) | 1,477 | 174 | Python | MIT | 2026-12-22 | **AI 交易 Agent 决策审计链 + 持久化记忆协议**（MIT）。独创**结果加权记忆召回（Outcome-Weighted Recall）**与 **SHA-256 防篡改决策审计链**，架构思路极具启发性。 |
| [HammerGPT/Hyper-Alpha-Arena](https://github.com/HammerGPT/Hyper-Alpha-Arena) | 1,225 | 283 | Python | Apache-2.0 | 2026-11-03 | 面向 Hyperliquid 与 Binance 永续合约的 **AI 自动交易竞技场**（Apache-2.0），支持多模型同台实盘/模拟盘对抗与实时收益榜单追踪。 |
| [alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server) | 1,218 | 398 | Python | MIT | 2026-11-24 | **Alpaca 官方开源 MCP Server**（MIT）。券商级范本：示范如何通过标准 MCP 安全暴露股票、ETF、期权与加密资产的行情查询、回测分析与下单接口。 |
| [LLMQuant/awesome-trading-agents](https://github.com/LLMQuant/awesome-trading-agents) | 1,110 | 213 | Markdown/多语言 | CC0-1.0 | 2026-11-28 | 系统追踪 LLM Trading Agents、金融 MCP Server 与 Agent Skills 的高活跃专题目录（CC0 协议）。 |
| [kyky2347/ALTA](https://github.com/kyky2347/ALTA) | 1,085 | 128 | Python | Apache-2.0 | 2026-11-05 | **Autonomous LLM Trading Asterism**（Apache-2.0）。强调**证据优先研究（Evidence-First）与全链路可审计**的多智能体交易研究平台，防范模型臆造数据。 |
| [KylinMountain/TradingAgents-AShare](https://github.com/KylinMountain/TradingAgents-AShare) | 924 | 249 | Python | 自定义 | 2026-12-17 | 基于 TradingAgents 深度本土化的 **15 智能体 A 股机构协作与实时辩论系统**，支持全流程可视化、OpenClaw / Claude Code 集成与 Docker 一键部署。 |
| [ariadng/metatrader-mcp-server](https://github.com/ariadng/metatrader-mcp-server) | 894 | 284 | Python | MIT | 2026-03-28 | **MetaTrader 5 MCP Server**（MIT）。打通大模型与外汇/CFD/贵金属 MT5 终端的实时报价、账户仓位查询与程序化交易桥接。 |
| [TauricResearch/Trading-R1](https://github.com/TauricResearch/Trading-R1) | 849 | 127 | Python | Apache-2.0 | 2026-11-25 | **TradingAgents 原班团队推出的推理型金融交易模型 Trading-R1**（Apache-2.0）。探索用 GRPO/推理强化学习训练专为金融交易决策优化的思考链模型。 |
| [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) | 824 | 370 | Python | Apache-2.0 | 2026-12-23 | `daily_stock_analysis` 作者新作（Apache-2.0）：覆盖 **A/美/港/日/韩/台/印 7 国市场**，结合 YAML 声明式多因子、公告排雷与 14 工具 STDIO MCP，支持公开历史验真。 |
| [YoungCan-Wang/WyckoffTradingAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) | 801 | 224 | Python | AGPL-3.0 | 2026-12-23 | **开源威科夫（Wyckoff）量价结构 AI 交易 Agent 与 A 股选股器**（AGPL-3.0）。将吸筹/派发/弹簧测试等量价结构与 Agent 工作流深度融合。 |
| [caiovicentino/polymarket-mcp-server](https://github.com/caiovicentino/polymarket-mcp-server) | 786 | 157 | Python | MIT | 2026-11-25 | **Polymarket 45 工具全功能 MCP Server**（MIT）。涵盖赔率监控、盘口分析、仓位跟踪与自动下单，是预测市场 AI 代理接入的代表实现。 |
| [galleonlabs/hypergrok-trading-desk](https://github.com/galleonlabs/hypergrok-trading-desk) | 771 | 172 | Python | MIT | 2026-12-22 | 为 AI Agent 编排 **7 大机构交易台角色与 17 项专业 Skills**（MIT，面向 Hyperliquid）：研究阶段零密钥可读，执行阶段严格隔离签名私钥。 |
| [wshobson/maverick-mcp](https://github.com/wshobson/maverick-mcp) | 746 | 180 | Python | MIT | 2026-12-22 | 完全本地运行的股票市场 MCP Server（MIT），整合 Yahoo Finance 数据、技术指标、组合跟踪与 Python 策略回测，零云端依赖。 |
| [YichengYang-Ethan/oracle3-prediction-market-agent](https://github.com/YichengYang-Ethan/oracle3-prediction-market-agent) | 642 | 85 | Python | Apache-2.0 | 2026-12-22 | **Oracle3 预测市场无套利检验引擎 + MCP Server**（Apache-2.0）。自动扫描扣除手续费后的概率无套利违背与跨事件定价偏差。 |
| [jackson-cmd/risk-aware-trading-agents](https://github.com/jackson-cmd/risk-aware-trading-agents) | 572 | 98 | Python | MIT | 2026-12-18 | **严格防未来函数（Point-in-Time）新闻回测的 AI 交易 Agent 公开榜单**（MIT）。直击 LLM 交易评测中“模型背过未来新闻”的最大痛点，方法论必读。 |
| [okx/agent-trade-kit](https://github.com/okx/agent-trade-kit) | 545 | 89 | TypeScript | MIT | 2026-12-17 | **OKX 官方开源 Agent Trade Kit（MCP Server）**（MIT）。支持 AI Agent 标准化对接现货、永续、交割期货、期权与网格策略机器人。 |
| [lzwme/finance-quant-skills](https://github.com/lzwme/finance-quant-skills) | 544 | 91 | Python | 未声明 | 2026-11-10 | 聚焦中国 A 股量化投研、指标筛选与复盘场景的开源 Agent Skills 维护仓库。 |
| [0xethanq/astra-quant-agent](https://github.com/0xethanq/astra-quant-agent) | 437 | 123 | Python | 自定义 | 2026-12-23 | 自托管 OKX V5 永续合约 AI 量化终端：核心亮点是内置 **62 道 Fail-Closed 熔断风控闸门**与多剧本（Multi-Playbook）回测工作台，极适合学习 AI 实盘风控边界。 |
| [koreal6803/finlab-ai](https://github.com/koreal6803/finlab-ai) | 430 | 73 | Python | 未声明 | 2026-12-23 | 台股/美股知名量化平台 FinLab 官方 Agent Skill，让 Claude Code / Codex 直接基于真实复权历史数据执行策略回测与迭代。 |
| [Blave-TW/blave-agent](https://github.com/Blave-TW/blave-agent) | 410 | 37 | Python | Apache-2.0 | 2026-12-23 | 面向 Claude Code 等 AI Agent 的跨平台（macOS/Windows）开源量化基础设施桌面工作区（Apache-2.0）。 |
| [monarchjuno/tradingcodex](https://github.com/monarchjuno/tradingcodex) | 385 | 65 | Python | Apache-2.0 | 2026-07-24 | 将 Codex 编排为多角色投研协作团队的开源工作流模板（Apache-2.0）。 |

---

### 赛道 2：因子工程、GPU/Polars 极速因子清洗、指标编译与自动 Alpha 工厂

覆盖因子表达、清洗加速、多语言零拷贝指标引擎与自动化 Alpha 挖掘闭环（共 **14 个**，`415–2,909 ⭐`）：包含 GPU 加速 `spectre`、Polars 清洗 `AlphaPurify`、Rust/WASM 三端指标 `kand`、百行通达信公式编译器 `MyTT`、深度动量 `Momentum Transformer` 与假设驱动/BRAIN 自动因子工厂 `loopera` / `QuantGPT`。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [mpquant/MyTT](https://github.com/mpquant/MyTT) | 2,909 | 741 | Python | 未声明 | 2026-06-13 | **百行纯 Python 零 TA-Lib 移植通达信/同花顺/文华麦语言公式**！仅单文件实现 MACD/RSI/BOLL/ATR/KDJ 等全部经典指标，极易嵌入任何轻量化跨平台系统。 |
| [PandaAI-Tech/panda_factor](https://github.com/PandaAI-Tech/panda_factor) | 2,843 | 443 | Python | AGPL-3.0 | 2026-06-18 | **PandaAI 开源工业级 AI 量化因子工程平台**（AGPL-3.0）。覆盖因子表达式编写、可视化工作流编排、多维因子体检与 AI 辅助因子生成。 |
| [anandanand84/technicalindicators](https://github.com/anandanand84/technicalindicators) | 2,451 | 579 | JavaScript | MIT | 2022-11-03 | TypeScript/JavaScript 生态最主流的金融技术指标与 K 线形态识别库（MIT），适合在前端 Web 终端零延迟实时计算并渲染技术指标。 |
| [facioquo/stock-indicators-dotnet](https://github.com/facioquo/stock-indicators-dotnet) | 1,267 | 285 | C# | Apache-2.0 | 2026-12-23 | C#/.NET 生态文档与数值测试最严谨的金融指标库（Apache-2.0），包含数十种均线、波动率、通道与成交量指标的精度对齐参考。 |
| [cedricporter/funcat](https://github.com/cedricporter/funcat) | 1,038 | 437 | Python/NB | Apache-2.0 | 2019-08-04 | 经典开源项目（Apache-2.0），用操作符重载将通达信/同花顺/文华麦语言的简洁公式语法直接移植到 Python 向量计算中。 |
| [Heerozh/spectre](https://github.com/Heerozh/spectre) | 985 | 164 | Python | GPL-3.0 | 2026-12-21 | **基于 PyTorch 的 GPU 加速并行因子分析与回测引擎**（GPL-3.0）。把截面/时序因子计算图映射到 GPU 张量运算，大幅缩短海量因子回测迭代周期。 |
| [sdcoffey/techan](https://github.com/sdcoffey/techan) | 906 | 155 | Go | MIT | 2026-09-04 | Go 语言生态最知名的流式技术分析与交易指标库（MIT），适合在 Go 编写的低延迟行情服务中实时增量计算指标。 |
| [greyblake/ta-rs](https://github.com/greyblake/ta-rs) | 882 | 165 | Rust | MIT | 2024-07-12 | 纯 Rust 实现的轻量流式技术分析库（MIT），零堆分配增量状态机设计适合高频实时 Tick/K 线特征更新。 |
| [eliasswu/AlphaPurify](https://github.com/eliasswu/AlphaPurify) | 656 | 109 | Python | MIT | 2026-11-30 | **基于 Polars 的极速量化因子清洗与回测库**（MIT）。专注去极值（MAD/分位数）、行业/市值中性化、正交化与缺失值处理，比传统 Pandas 流程提速一个量级。 |
| [kieranjwood/trading-momentum-transformer](https://github.com/kieranjwood/trading-momentum-transformer) | 648 | 255 | Python | MIT | 2026-03-19 | 顶会论文 **《Trading with the Momentum Transformer》**官方实现（MIT）。结合变动点检测（CPD）与 Attention 机制输出可解释时间序列动量权重，显著改善趋势反转回撤。 |
| [kand-ta/kand](https://github.com/kand-ta/kand) | 559 | 28 | Rust | Apache-2.0 | 2026-01-22 | **Rust + Python + WebAssembly 三端极速现代技术指标引擎**（Apache-2.0）。同一份 Rust 内核既可服务 Python 因子研究，又能编译进浏览器端零拷贝计算。 |
| [Loopera-ai/loopera](https://github.com/Loopera-ai/loopera) | 556 | 84 | Markdown/多语言 | 自定义 | 2026-11-20 | **假设驱动的基本面因子研究 AI Agent**。强调「提出经济学假设 → 证据门控检验（Evidence-Gated Validation）→ 研究复盘记忆」，拒绝暴力数据挖掘。 |
| [Miasyster/QuantGPT](https://github.com/Miasyster/QuantGPT) | 542 | 140 | Python | MIT | 2026-11-23 | **Agent 驱动的自动化 Alpha 工厂**（MIT）。LLM 自主构思公式表达式、提交 WorldQuant BRAIN 回测并根据 Sharpe/Fitness/Turnover 指标闭环迭代优化。 |
| [bfolkens/py-market-profile](https://github.com/bfolkens/py-market-profile) | 415 | 134 | Python | 自定义 | 2026-11-07 | 专注计算 **Market Profile / Volume Profile（POC / VAH / VAL 成交量分布）**的轻量 Python 特征库，适合构建盘口支撑阻力与量价微结构因子。 |

---

### 赛道 3：策略自动化迭代、实验追踪、进化算法、在线学习与深度强化学习

量化系统最容易被忽视但决定长期生死的「**迭代底座**」（共 **18 个**，`429–44,620 ⭐`）：覆盖分布式调参（`Ray`）、回测实验版本治理（`MLflow`）、资产血缘编排（`Dagster` / `Prefect`）、因子可解释性归因（`SHAP`）、遗传规划进化（`DEAP`）、流式在线抗漂移学习（`River`）、GPU 组合优化（`NVIDIA cuOpt`）以及自动晋级实盘框架（`AmpyFin` / `qsx-strategy-score`）。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [ray-project/ray](https://github.com/ray-project/ray) | 44,620 | 8,455 | Python | Apache-2.0 | 2026-12-23 | **机构级大规模量化并行计算与 RL 标准底座**（Apache-2.0）。通过 `Ray Core / Ray Data / Ray Tune / RLlib` 支撑全市场数千只标的因子并行计算、超参搜索与多策略回测集群。 |
| [mlflow/mlflow](https://github.com/mlflow/mlflow) | 29,376 | 6,792 | Python | Apache-2.0 | 2026-12-23 | **量化因子/模型/Agent 策略迭代的工业级实验追踪与模型注册表**（Apache-2.0）。系统记录每次回测的参数、数据版本、夏普/IC 指标、Artifact 与晋级状态，终结“文件夹版本地狱”。 |
| [shap/shap](https://github.com/shap/shap) | 25,944 | 3,840 | Python/NB | MIT | 2026-12-22 | **博弈论 Shapley 值机器学习归因标准库**（MIT）。用于拆解 GBDT/深度学习多因子模型在每日截面选股中的单因子边际贡献，识别隐性过拟合与风格漂移。 |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | 24,373 | 2,774 | Python | Apache-2.0 | 2026-12-23 | 现代 Python 工作流编排引擎（Apache-2.0），用于构建盘前数据同步、盘后因子重算、模型滚动重训与失败自动重试的弹性生产调度 DAG。 |
| [dagster-io/dagster](https://github.com/dagster-io/dagster) | 16,581 | 2,514 | Python | Apache-2.0 | 2026-12-22 | **软件定义资产（SDA）驱动的数据与研究编排平台**（Apache-2.0）。原生支持数据血缘追踪、分区回填（Backfill）与数据质量断言，高度契合量化数据湖+因子库生产化。 |
| [DEAP/deap](https://github.com/DEAP/deap) | 6,474 | 1,171 | Python | LGPL-3.0 | 2026-04-17 | **Python 最权威的演化计算框架（GA / GP / NSGA-II 多目标进化）**（LGPL-3.0）。广泛用于遗传规划自动因子公式进化与多目标策略参数帕累托前沿搜索。 |
| [online-ml/river](https://github.com/online-ml/river) | 6,150 | 829 | Python | BSD-3-Clause | 2026-12-22 | **Python 流式在线机器学习标杆**（BSD-3-Clause）。针对金融市场**非平稳性与概念漂移（Concept Drift）**，支持逐 Bar/逐 Tick 增量更新模型参数并内置 ADWIN 漂移检测器。 |
| [Yvictor/TradingGym](https://github.com/Yvictor/TradingGym) | 1,936 | 371 | Python | MIT | 2024-02-11 | 轻量开源的强化学习与规则算法回测仿真环境（MIT），提供直观的逐笔撮合渲染与离散/连续动作空间封装。 |
| [asavinov/intelligent-trading-bot](https://github.com/asavinov/intelligent-trading-bot) | 1,918 | 414 | Python | MIT | 2026-12-06 | 端到端自动特征工程、滚动模型训练、信号生成与实盘执行一体化框架（MIT），结构清晰，适合作为中小规模 ML 策略迭代样板。 |
| [ScottfreeLLC/AlphaPy](https://github.com/ScottfreeLLC/AlphaPy) | 1,796 | 281 | Python | Apache-2.0 | 2026-10-05 | 面向金融交易系统的 **Python AutoML 自动化流水线**（Apache-2.0），串联特征工程、多模型集成、交叉验证与策略信号评估。 |
| [TreborNamor/strategy-workbench-ml](https://github.com/TreborNamor/strategy-workbench-ml) | 1,031 | 274 | Python | MIT | 2026-12-02 | **HyperView 离线策略回测与参数寻优 CLI 工作台**（MIT），专注本地高频次迭代测试与参数稳健性对比。 |
| [sadighian/crypto-rl](https://github.com/sadighian/crypto-rl) | 966 | 239 | Python | 未声明 | 2022-01-12 | 提供**全量加密限价订单簿（LOB）录制回放 + DDQN 深度强化学习做市/交易训练**，适合研究微观订单簿状态表征与奖励函数设计。 |
| [jianweiweng05/qsx-strategy-score](https://github.com/jianweiweng05/qsx-strategy-score) | 846 | 40 | Python | MIT | 2026-12-21 | **开源回测防过拟合验真工具**（MIT）：对比 Buy & Hold 基准、检验择时统计显著性证据，帮助研究员在策略晋级实盘前剔除伪 Alpha。 |
| [NVIDIA-AI-Blueprints/portfolio-optimization](https://github.com/NVIDIA-AI-Blueprints/portfolio-optimization) | 522 | 129 | Python/NB | Apache-2.0 | 2026-12-15 | **NVIDIA cuOpt 官方 GPU 加速组合优化蓝图**（Apache-2.0）。将大规模 Mean-CVaR、基数约束与再平衡组合优化提速数个数量级，并附完整回测对比。 |
| [AI4Finance-Foundation/FinRL_Podracer](https://github.com/AI4Finance-Foundation/FinRL_Podracer) | 506 | 122 | Python | 自定义 | 2024-03-15 | FinRL 团队推出的**云原生 GPU 集群弹性并行金融强化学习训练架构**，示范如何把交易环境采样与策略梯度更新解耦扩展。 |
| [touhoufan2024/qlibAssistant](https://github.com/touhoufan2024/qlibAssistant) | 483 | 123 | Python | MIT | 2026-05-30 | 基于微软 Qlib 的 **A 股每日自动化数据更新、滚动预测与选股推送辅助工具**（MIT），补齐 Qlib 研究到每日轻量跟踪的最后一公里。 |
| [TorchTrade/torchtrade](https://github.com/TorchTrade/torchtrade) | 431 | 56 | Python | MIT | 2026-12-08 | **新一代 PyTorch 原生模块化强化学习算法交易框架**（MIT），贴合现代 TorchRL 生态设计状态/动作/风控模块。 |
| [AmpyFin/ampyfin](https://github.com/AmpyFin/ampyfin) | 429 | 134 | Python | MIT | 2026-08-06 | **端到端集成训练、回测并自动晋级已验证策略（Promote Validated Strategies）至实盘的迭代框架**（MIT），直接落地“研究→验真→上线”闭环。 |

---

### 赛道 4：中国 A 股/期货本土量化、缠论、通达信 Rust/Go 协议与 QMT/CTP 实盘生态

深度聚焦中国本土市场微结构与实盘最后一公里（共 **23 个**，`392–3,976 ⭐`）：涵盖 A 股 PIT 本地数据湖 `CNEquity`、短线情绪复盘台 `vibe-astock`、Rust/Go 新一代通达信协议（`tdxrs` / `eltdx` / `tdx-api` / `injoyai/tdx`）、三大高星缠论框架（`chan.py` / `chanlun-pro` / `chanvis`）、MiniQMT/大 QMT 封装（`EasyXT` / `xtquant_big_convert`）及期货 CTP 轻量框架 `ctpbee` 与 `northstar`。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [mpquant/Ashare](https://github.com/mpquant/Ashare) | 3,976 | 675 | Python | 未声明 | 2025-12-24 | 极简零依赖的 A 股实时日线/分钟线行情 API，内置**新浪 + 腾讯双数据核心自动故障切换**，代码极其精炼，适合直接作为兜底行情源借鉴。 |
| [shidenggui/easyquant](https://github.com/shidenggui/easyquant) | 3,713 | 1,254 | Python | 未声明 | 2025-03-27 | 国内早期高影响力 Python 股票量化框架（与 `easytrader` 同作者），结构极简地示范了行情推送引擎与多策略事件回调解耦。 |
| [jones2000/HQChart](https://github.com/jones2000/HQChart) | 3,442 | 834 | JavaScript | Apache-2.0 | 2026-12-09 | **工业级开源全市场 K 线与筹码图表引擎**（Apache-2.0）。支持沪深/港/美/期货/加密、通达信/麦语言指标公式、筹码分布图与多端画线工具。 |
| [Vespa314/chan.py](https://github.com/Vespa314/chan.py) | 2,486 | 906 | Python | MIT | 2026-12-17 | **目前最系统、活跃度极高的开放式 Python 缠论量化框架**（MIT）。完整实现分型/笔/线段/中枢/背驰、**多级别联立区间套**、可视化画图与策略对接。 |
| [khscience/OSkhQuant](https://github.com/khscience/OSkhQuant) | 1,764 | 461 | Python | 自定义 | 2026-12-22 | **看海量化开源桌面回测平台**：免开户免 QMT，将 BaoStock / Tushare / 通达信数据统一导入本地 **DuckDB**，Python 写策略一键生成完整回测报告。 |
| [rainx/pytdx](https://github.com/rainx/pytdx) `[ARCHIVED]` | 1,555 | 1,051 | Python | 未声明 | 2020-04-15 | 中国开源量化界里程碑级的通达信二进制行情协议 Python 解析库，衍生出了整个 Go/Rust 通达信行情生态。 |
| [wondertrader/wtpy](https://github.com/wondertrader/wtpy) | 1,500 | 403 | Python | MIT | 2025-08-06 | C++ 高性能量化底座 WonderTrader 的官方 Python 子框架（MIT），支持 CTA/SEL/HFT/UFT 四大引擎策略开发与无缝实盘切换。 |
| [pegasusTrader/PandoraTrader](https://github.com/pegasusTrader/PandoraTrader) | 1,498 | 418 | C++ | 未声明 | 2025-10-18 | 资深宽客十年打磨的纯 C++ 高频量化交易平台，覆盖行情接入、策略引擎、订单路由与风控管理，适合精读国内 C++ 实盘系统设计。 |
| [simonlin1212/vibe-astock](https://github.com/simonlin1212/vibe-astock) | 1,300 | 334 | TypeScript | Apache-2.0 | 2026-12-14 | **Vibe AStock（Apache-2.0）**：专注 A 股短线异动盯盘与情绪周期复盘（**连板天梯、题材轮动、明日验证**、交易日志与 230 数据端点），原生适配 AI 编程助手。 |
| [rootSunc/CNEquity](https://github.com/rootSunc/CNEquity) | 1,228 | 141 | Python | Apache-2.0 | 2026-12-21 | **开源中国 A 股本地数据湖（Apache-2.0）**：内置 **86 个日更数据集**（行情/财务/期货/资金流/公告/指数历史成分），主打**行级溯源、严格 PIT 防未来函数与原生 MCP，免 Token**。 |
| [yijixiuxin/chanlun-pro](https://github.com/yijixiuxin/chanlun-pro) | 1,146 | 408 | Python | Apache-2.0 | 2026-12-23 | 更新极频繁的 Python 缠论量化与多市场行情分析系统（Apache-2.0），内建 Web 图表看板、多周期同步与自动化信号监控。 |
| [ctpbee/ctpbee](https://github.com/ctpbee/ctpbee) | 1,029 | 237 | Python | MIT | 2026-12-18 | **轻量优雅的中国期货 CTP 实盘交易框架**（MIT）。相比大型平台大幅降低架构复杂度，极适合快速构建期货单策略或轻量实盘执行微服务。 |
| [oficcejo/tdx-api](https://github.com/oficcejo/tdx-api) | 1,018 | 331 | Go | 未声明 | 2026-06-27 | 基于 Go 编写、可 Docker 一键部署的通达信实时行情 HTTP API 服务，内置 32 个接口覆盖五档盘口、10 周期 K 线与分时数据。 |
| [injoyai/tdx](https://github.com/injoyai/tdx) | 866 | 275 | Go | MIT | 2026-12-23 | 纯 Go 实现的活跃通达信协议解析库（MIT），并发性能出色，适合搭建高吞吐 A 股本地行情采集网关。 |
| [electkismet/eltdx](https://github.com/electkismet/eltdx) | 865 | 316 | Rust | 自定义 | 2026-12-21 | **Rust + Python 双语言通达信 A 股行情协议库 + MCP Server**！支持快照、分时、逐笔成交、集合竞价与 HTTP/WebSocket 服务化输出。 |
| [ling-0729/KHunter](https://github.com/ling-0729/KHunter) | 855 | 233 | Python | 自定义 | 2026-12-22 | 集数据管理、多条件策略选股、择时交易、风控与回测验证于一体的开箱即用 A 股个人量化系统。 |
| [litaolemo/xtquant_big_convert](https://github.com/litaolemo/xtquant_big_convert) | 835 | 408 | Python | MIT | 2026-10-28 | 将券商**大 QMT（投研端）接口无缝转接兼容 MiniQMT `xtquant` 协议**（MIT），解决实盘策略在大小 QMT 之间迁移的工程痛点。 |
| [quant-king299/EasyXT](https://github.com/quant-king299/EasyXT) | 764 | 225 | Python | MIT | 2026-12-11 | **基于 MiniQMT `xtquant` 的高质量二次封装库**（MIT）。统一行情与交易接口、内置参数校验与异常自愈处理，大幅降低 QMT 实盘踩坑率。 |
| [ibaihuo/chanvis](https://github.com/ibaihuo/chanvis) | 641 | 223 | Vue | BSD-3-Clause | 2024-07-02 | 基于 TradingView 本地 SDK 的缠论/几何交易前后端可视化工具（BSD-3-Clause），适合参考笔段中枢图形叠加渲染。 |
| [dromara/northstar](https://github.com/dromara/northstar) | 599 | 204 | JavaScript | GPL-3.0 | 2026-12-19 | **Dromara 开源社区出品的 Java AI 量化交易平台**（GPL-3.0，对标文华/MC/金字塔），支持期货/股指历史回放、模拟与全自动/半自动实盘。 |
| [JustinGongjj/chan-structure-workstation](https://github.com/JustinGongjj/chan-structure-workstation) | 550 | 9 | JavaScript | 自定义 | 2026-11-19 | 确定性零外部依赖的缠论结构引擎 + A/港/美多市场量化交易工作站，强调结构识别严格无未来函数。 |
| [jiangtaovan/tdxrs](https://github.com/jiangtaovan/tdxrs) | 534 | 158 | Rust | MIT | 2026-11-06 | **通达信行情解析库的 Rust 高性能重构版**（MIT，PyO3/maturin 原生 Python 接口），无缝兼容 `pytdx` API 并实现本地解析数量级提速。 |
| [electkismet/AxData](https://github.com/electkismet/AxData) | 392 | 144 | Python | 自定义 | 2026-12-09 | 聚合通达信、巨潮资讯、腾讯、新浪、东财、财联社等公开源的轻量开源中国量化数据库框架。 |

---

### 赛道 5：跨语言专业回测、机构级风控定价与系统化多策略框架

横向覆盖 Python / C++ / Java / C# / Kotlin / R 多语言生态（共 **18 个**，`473–6,090 ⭐`）：重点收录期货 CTA 圣经 `pysystemtrade`、机构风险/衍生品双璧 `OpenSourceRisk/Engine (ORE)` 与 `OpenGamma Strata`、现代 C++20 `DataFrame`、JVM 高吞吐 `roboquant`、宏观事件研究 `finmarketpy` 与 .NET 同构引擎 `bytex`。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [fmzquant/strategies](https://github.com/fmzquant/strategies) | 6,090 | 1,904 | Markdown/多语言 | 未声明 | 2025-04-30 | **发明者量化（FMZ）官方高 Star 策略源码合集**，囊括 JavaScript/Python/C++/PineScript/麦语言编写的网格、趋势、套利与做市经典范例。 |
| [gbeced/pyalgotrade](https://github.com/gbeced/pyalgotrade) `[ARCHIVED]` | 4,682 | 1,380 | Python | 自定义 | 2026-11-13 | **[ARCHIVED]** 早期 Python 事件驱动回测引擎先驱，架构极度简洁清晰（Strategy/Broker/Feed/Analyzer 四层分离），适合作为轻量回测器教学范本。 |
| [cuemacro/finmarketpy](https://github.com/cuemacro/finmarketpy) | 3,832 | 522 | Python | Apache-2.0 | 2026-04-16 | **机构宏观/外汇/多资产回测与事件研究库**（Apache-2.0，前身 PyThalesians）。擅长围绕央行议息/非农等宏观事件构建季节性与事件驱动策略回测。 |
| [pst-group/pysystemtrade](https://github.com/pst-group/pysystemtrade) | 3,712 | 1,116 | Python | GPL-3.0 | 2026-11-02 | **Rob Carver 名著《Systematic Trading》官方开源 Python 全栈系统**（GPL-3.0）！期货 CTA 必读：完整实现波动率目标仓位、跨品种相关性手数缩放、预测值组合与展期执行。 |
| [hosseinmoein/DataFrame](https://github.com/hosseinmoein/DataFrame) | 3,002 | 362 | C++ | BSD-3-Clause | 2026-12-22 | **C++20/23 高性能金融统计与 ML DataFrame 库**（BSD-3-Clause）。内置海量时间序列滚动统计、金融指标与零开销列式视图，是 C++ 量化研究利器。 |
| [coding-kitties/investing-algorithm-framework](https://github.com/coding-kitties/investing-algorithm-framework) | 2,306 | 334 | Python | Apache-2.0 | 2026-12-19 | 覆盖策略编写、多源数据、回测、组合再平衡与云端/本地自动化部署的现代 Python 量化框架（Apache-2.0）。 |
| [ranaroussi/qtpylib](https://github.com/ranaroussi/qtpylib) | 2,269 | 517 | Python | Apache-2.0 | 2026-12-03 | `yfinance`/`QuantStats` 作者开发的轻量事件驱动算法交易库（Apache-2.0），深度集成 IBKR TWS 与 MySQL/ZeroMQ 行情分发。 |
| [enzoampil/fastquant](https://github.com/enzoampil/fastquant) | 1,766 | 259 | Python/NB | MIT | 2026-12-12 | 主打「3 行代码完成技术指标与机器学习策略回测优化」的极速原型验证工具（MIT），适合快速排除无效交易灵感。 |
| [AlexWan/OsEngine](https://github.com/AlexWan/OsEngine) | 1,071 | 447 | C# | 自定义 | 2026-12-23 | 活跃维护的 C# 开源多市场算法交易平台，内置可视化策略优化器、多数据源录制回放与数十家股票/期货/加密连接器。 |
| [tradingtechnologies/Strata](https://github.com/tradingtechnologies/Strata) | 1,019 | 337 | Java | Apache-2.0 | 2026-12-22 | **OpenGamma 开源机构级市场风险与衍生品定价引擎**（Apache-2.0，Java）。覆盖利率曲线校准、掉期/期权定价、敏度分析与机构账簿估值。 |
| [BYTEX-TRADE/bytex](https://github.com/BYTEX-TRADE/bytex) | 990 | 470 | C# | Apache-2.0 | 2026-12-22 | 现代 .NET/C# 事件驱动算法交易引擎（Apache-2.0），强调一份策略代码在回测、模拟与实盘间零改动同构运行。 |
| [quarkfin/qf-lib](https://github.com/quarkfin/qf-lib) | 977 | 140 | Python | Apache-2.0 | 2026-08-31 | **Quarkfin 开源的机构级 Python 量化工具集与事件驱动回测框架**（Apache-2.0）。抽象了严格的数据提供者、订单执行仿真、多资产组合与合规报告模块。 |
| [joshuaulrich/quantmod](https://github.com/joshuaulrich/quantmod) | 910 | 237 | R | GPL-3.0 | 2026-11-22 | R 语言量化金融生态最经典的建模、图表与历史回测数据框架（GPL-3.0），与 `PerformanceAnalytics` 共同构成 R 宽客标准栈。 |
| [OpenSourceRisk/Engine](https://github.com/OpenSourceRisk/Engine) | 855 | 327 | C++ | 自定义 | 2026-12-02 | **Open Source Risk Engine（ORE，C++，基于 QuantLib）**！华尔街级别的开源交易对手信用风险（CVA/DVA/XVA）、FRTB 市场风险与蒙特卡洛敞口仿真引擎。 |
| [QuantJourneyOrg/quantjourney-bt](https://github.com/QuantJourneyOrg/quantjourney-bt) | 757 | 275 | Python | Apache-2.0 | 2026-12-22 | 聚焦现代 Python 工程实践的机构风格多资产回测引擎（Apache-2.0），强调多因子组合构建与清晰绩效诊断。 |
| [rburkholder/trade-frame](https://github.com/rburkholder/trade-frame) | 686 | 194 | C++ | 自定义 | 2026-10-13 | 基于现代 C++17 构建的股票/期货/外汇/ETF/期权自动交易与行情库，提供完整组合账本与 IBKR/IQFeed 实盘对接范例。 |
| [ArturSepp/QuantInvestStrats](https://github.com/ArturSepp/QuantInvestStrats) | 678 | 82 | Python | MIT | 2026-12-23 | 资深量化研究员维护的 **Python 策略组合回测、风险归因与机构级 Factsheet 报告生成库**（MIT），涵盖多资产趋势/波动率目标实证代码。 |
| [neurallayer/roboquant](https://github.com/neurallayer/roboquant) | 473 | 75 | Kotlin | Apache-2.0 | 2026-09-18 | **Kotlin/JVM 高性能多资产算法交易平台**（Apache-2.0）。单机每秒可回放数百万条行情事件，兼具强静态类型安全与简洁 DSL。 |

---

### 赛道 6：期权波动率、统计套利、配对交易与多市场经典选股策略库

聚焦非方向性 Alpha、期权 Greeks 自动化与严格统计套利建模（共 **11 个**，`384–2,967 ⭐`）：囊括统计套利算法百科 `arbitragelab`（OU 最优边界/Copula/Kalman）、波动率估计子全集 `volatility-trading`、IBKR 自动卖期权收租 `thetagang`、期权回测与风控终端 `optopsy` / `optionlab` / `zeus-options-terminal` 及 12 国 CANSLIM 选股器。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [jamesmawm/High-Frequency-Trading-Model-with-IB](https://github.com/jamesmawm/High-Frequency-Trading-Model-with-IB) | 2,967 | 683 | Python | MIT | 2025-05-29 | 经典 IBKR API **高频配对交易与均值回归策略完整源码**（MIT），详细示范 Tick 级价差追踪、协整入场与仓位风控。 |
| [brndnmtthws/thetagang](https://github.com/brndnmtthws/thetagang) | 2,780 | 386 | Python | AGPL-3.0 | 2026-12-07 | 面向 Interactive Brokers 的 **自动化期权卖方策略（Wheel / 卖 Put / 备兑 Call 赚取 Theta 衰减）机器人**（AGPL-3.0），含完整展期与风控逻辑。 |
| [jasonstrimpel/volatility-trading](https://github.com/jasonstrimpel/volatility-trading) | 1,983 | 418 | Python | GPL-3.0 | 2024-10-21 | 完整实现 **Euan Sinclair 名著《Volatility Trading》**全部经典已实现波动率估计子（Parkinson / Garman-Klass / Rogers-Satchell / Yang-Zhang）与锥形分布。 |
| [goldspanlabs/optopsy](https://github.com/goldspanlabs/optopsy) | 1,547 | 237 | Python | AGPL-3.0 | 2026-12-04 | 轻快专注的 **Python 期权策略统计与多腿组合回测库**（AGPL-3.0），支持按 DTE（到期天数）、Delta 与行权价区间批量筛选验证期权策略。 |
| [PyPatel/Options-Trading-Strategies-in-Python](https://github.com/PyPatel/Options-Trading-Strategies-in-Python) | 1,119 | 263 | Python | 未声明 | 2024-04-22 | 系统汇集常见期权组合结构（跨式、宽跨、铁鹰、蝶式、日历价差等）的定量收益分布与技术指标结合示例。 |
| [KidQuant/Pairs-Trading-With-Python](https://github.com/KidQuant/Pairs-Trading-With-Python) | 872 | 146 | Python/NB | 未声明 | 2024-04-01 | 清晰演示 Engle-Granger 协整检验、ADF 平稳性验证、动态对冲比率与 Z-Score 均值回归配对交易的经典实战教程库。 |
| [jackson-cmd/zeus-options-terminal](https://github.com/jackson-cmd/zeus-options-terminal) | 777 | 59 | Python | 自定义 | 2026-12-23 | **自托管一站式期权交易与风控终端**：实时持仓组合 Greeks（Delta/Gamma/Vega/Theta）、情景盈亏、到期/止盈止损预警与模拟盘演练。 |
| [hudson-and-thames/arbitragelab](https://github.com/hudson-and-thames/arbitragelab) | 719 | 233 | Python | BSD-3-Clause | 2024-05-19 | **Hudson & Thames 开源统计套利与配对交易权威库**（BSD-3-Clause）！完整涵盖距离法、协整、**OU 过程最优止盈止损边界、Copula 尾部套利与卡尔曼滤波动态对冲**。 |
| [rgaveiga/optionlab](https://github.com/rgaveiga/optionlab) | 603 | 120 | Python | GPL-3.0 | 2026-12-21 | 简洁高效的 Python 期权策略收益概率（POP）、预期收益、蒙特卡洛路径与 Black-Scholes 盈亏曲线评估引擎（GPL-3.0）。 |
| [xang1234/stock-screener](https://github.com/xang1234/stock-screener) | 459 | 152 | Python | Apache-2.0 | 2026-12-23 | 覆盖 **12 国股市（美/中/港/日/印/韩/台等）的欧奈尔 CANSLIM & Minervini 趋势模板选股器**（Apache-2.0），内置 80+ 基本面与相对强度过滤条件。 |
| [mcf-long-short/ibkr-options-volatility-trading](https://github.com/mcf-long-short/ibkr-options-volatility-trading) | 384 | 79 | Python | MIT | 2025-01-23 | 基于 IBKR TWS API 的 **Long/Short Straddle 期权波动率交易自动化范例**（MIT），适合参考隐波与实现波溢价交易落地。 |

---

### 赛道 7：多市场自动交易机器人、统一执行网关、券商/交易所协议与低延迟接口

直击「策略信号 → 实盘稳定执行」的工程落地层（共 **22 个**，`385–5,643 ⭐`）：涵盖多券商统一网关 `openalgo`、IBKR 容器化与 Rust 客户端（`ib-gateway-docker` / `ibeam` / `rust-ibapi`）、Go 高并发框架（`bbgo` / `banbot` / `ninjabot` / `quickfixgo`）、C++ 低延迟网关（`ccapi` / `roq-api` / `viabtc_exchange_server`）、资金费率套利 `godzilla` 及官方交易所 SDK。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [chrisleekr/binance-trading-bot](https://github.com/chrisleekr/binance-trading-bot) | 5,643 | 1,166 | TypeScript | Apache-2.0 | 2026-12-23 | 长期霸榜且持续活跃的 **TypeScript 币安自动交易机器人**（Apache-2.0）：支持插件化策略、历史回测、实时 Web 看板并已新增 AI Agent 接入能力。 |
| [knowm/XChange](https://github.com/knowm/XChange) | 4,101 | 1,993 | Java | MIT | 2026-12-23 | **Java 生态版 CCXT（MIT）**：统一抽象 60+ 数字资产交易所的行情、账户与交易接口，是 JVM 量化/套利系统的事实标准连接层。 |
| [marketcalls/openalgo](https://github.com/marketcalls/openalgo) | 3,202 | 1,551 | Python | AGPL-3.0 | 2026-12-23 | **极高活跃度的开源统一算法交易执行中枢**（AGPL-3.0）！屏蔽不同券商 API 差异，提供统一 REST/WebSocket/Webhook 与风控层，架构极具参考价值。 |
| [jarrodwatts/jev-trader](https://github.com/jarrodwatts/jev-trader) | 3,183 | 602 | TypeScript | MIT | 2026-10-13 | 在高性能链 Monad 上实现 **「每个区块一次 AI 自动交易决策」**（MIT），展示超低延迟链上状态读取 + AI 信号执行的极限原型。 |
| [Open-Trader/opentrader](https://github.com/Open-Trader/opentrader) | 2,986 | 367 | TypeScript | Apache-2.0 | 2025-06-29 | TypeScript 构建的高颜值开源 **DCA（定投）与网格（Grid）自动交易机器人**（Apache-2.0），前后端分离架构清晰、自带可视化配置界面。 |
| [viabtc/viabtc_exchange_server](https://github.com/viabtc/viabtc_exchange_server) | 2,825 | 1,502 | C | MIT | 2021-12-17 | 纯 C 编写的高性能中心化交易所撮合与实时行情推送引擎（MIT），适合深入理解内存订单簿、资金冻结与并发撮合底层实现。 |
| [jmfernandes/robin_stocks](https://github.com/jmfernandes/robin_stocks) | 2,134 | 541 | Python | MIT | 2026-02-11 | 美股零售券商 Robinhood 最知名的 Python 自动化交易接口库（MIT），涵盖美股、ETF、期权与加密下单及持仓查询。 |
| [c9s/bbgo](https://github.com/c9s/bbgo) | 1,686 | 391 | Go | AGPL-3.0 | 2026-12-23 | **Go 语言编写的现代高性能自动交易框架**（AGPL-3.0），内建丰富做市/网格/动量策略模板、多所并发会话管理与实时 WebUI。 |
| [rodrigo-brito/ninjabot](https://github.com/rodrigo-brito/ninjabot) | 1,642 | 203 | Go | MIT | 2026-11-01 | 极简高效的 **Go 语言量化回测与币安实盘机器人框架**（MIT），适合体会 Go 协程并发处理多币对事件流的低内存优势。 |
| [gnzsnz/ib-gateway-docker](https://github.com/gnzsnz/ib-gateway-docker) | 1,344 | 256 | Shell | MIT | 2026-12-21 | 生产级 **IB Gateway / TWS + IBC 自动登录保活 Docker 镜像**（MIT），是几乎所有海外量化团队将 IBKR 实盘容器化部署的必备基建。 |
| [quickfixgo/quickfix](https://github.com/quickfixgo/quickfix) | 908 | 367 | Go | 自定义 | 2026-12-16 | **Go 语言标准金融 FIX 协议引擎**，用于对接机构级券商、流动性提供商（LP）与交易所的低延迟标准报文通信。 |
| [Voyz/ibeam](https://github.com/Voyz/ibeam) | 868 | 161 | Python | Apache-2.0 | 2026-12-03 | **Interactive Brokers Client Portal Web API 自动认证与长连接维护守护进程**（Apache-2.0），解决无头服务器运行 IBKR REST API 的会话保活难题。 |
| [okxapi/python-okx](https://github.com/okxapi/python-okx) | 863 | 322 | Python | 未声明 | 2026-09-07 | OKX 交易所官方维护的 Python V5 全业务 SDK，覆盖现货、杠杆、永续/交割合约、期权、大宗与跟单 API。 |
| [kelvinau/crypto-arbitrage](https://github.com/kelvinau/crypto-arbitrage) | 856 | 199 | Python | MIT | 2026-12-22 | 持续维护的 Python **三角套利（Triangular）与跨交易所套利自动交易机器人**（MIT），适合参考多腿价差发现与原子对冲逻辑。 |
| [crypto-chassis/ccapi](https://github.com/crypto-chassis/ccapi) | 753 | 233 | C++ | MIT | 2026-12-22 | **极致性能的 Header-Only C++ 多交易所行情与交易库**（MIT），提供 Python/Java/C#/Go/JS 绑定，兼顾微秒级延迟与多语言集成。 |
| [banbox/banbot](https://github.com/banbox/banbot) | 690 | 140 | Go | AGPL-3.0 | 2026-12-23 | **Go 高性能多标的、多策略、多周期、多账户事件驱动自动交易引擎**（AGPL-3.0），深度借鉴 Freqtrade 体验并发挥 Go 高并发优势。 |
| [bybit-exchange/pybit](https://github.com/bybit-exchange/pybit) | 686 | 15 | Python | 自定义 | 2026-12-23 | Bybit 官方 Python3 HTTP/WebSocket SDK，完整支持统一交易账户（UTA）现货、永续合约与 USDC 期权。 |
| [roq-trading/roq-api](https://github.com/roq-trading/roq-api) | 518 | 110 | C++ | MIT | 2026-12-10 | **机构级低延迟交易网关 Roq 的开源 C++ 接口规范**（MIT），采用 FlatBuffers 零拷贝序列化与共享内存架构，展示专业 HFT 网关抽象。 |
| [Ashutosh0x/rust-finance](https://github.com/Ashutosh0x/rust-finance) | 433 | 131 | Rust | MIT | 2026-08-21 | **纯 Rust 编写的超低延迟交易终端与 AI 守护进程**（MIT），探索 Rust 异步并发在实时盘口与智能决策引擎中的融合。 |
| [wboayue/rust-ibapi](https://github.com/wboayue/rust-ibapi) | 417 | 116 | Rust | MIT | 2026-12-15 | **纯 Rust 编写的 Interactive Brokers TWS/Gateway 异步与阻塞双模式客户端**（MIT），适合构建零 GC 抖动的美股/期货/期权执行服务。 |
| [godzilla-foundation/godzilla-community](https://github.com/godzilla-foundation/godzilla-community) | 400 | 69 | C++ | Apache-2.0 | 2026-12-11 | **开源 C++/Python 自托管永续合约资金费率套利与做市基础设施**（Apache-2.0），专注期现基差与资金费率 Delta-Neutral 收割。 |
| [tradingstrategy-ai/trading-strategy](https://github.com/tradingstrategy-ai/trading-strategy) | 385 | 64 | Python | 自定义 | 2026-12-11 | 面向去中心化交易所（DEX）的 Python 量化分析与自动交易框架，提供历史链上流动性池、滑点建模与回测执行管线。 |

---

### 赛道 8：订单流终端、PineScript 运行时、开源图表工作站与量化体系学习蓝图

补齐微观盘口可视化、TradingView 生态迁移与系统学习路径（共 **12 个**，`397–4,187 ⭐`）：重点包括 Footprint/TPO/盘口热力图订单流终端（`11charts-app` / `tradoor`）、开源 Pine Script 运行时 `PineTS`、免费历史 Tick 采集 `dukascopy-node`、开源自托管图表 `OpenCharts` / `wickline` 与 `whale-quant` / `FinPaperRadar`。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [grananqvist/Awesome-Quant-Machine-Learning-Trading](https://github.com/grananqvist/Awesome-Quant-Machine-Learning-Trading) | 4,187 | 715 | Markdown/多语言 | 未声明 | 2025-05-21 | 聚焦**机器学习与深度学习在量化交易中落地**的高 Star 精选文献、库与工程总目录。 |
| [datawhalechina/whale-quant](https://github.com/datawhalechina/whale-quant) | 3,006 | 335 | Python/NB | 未声明 | 2026-11-22 | 国内顶级开源学习组织 Datawhale 出品的系统化 **Python 量化金融与策略实战开源课程**，体系扎实、持续更新。 |
| [pAulseperformance/awesome-pinescript](https://github.com/pAulseperformance/awesome-pinescript) | 2,025 | 292 | Python | MIT | 2026-12-21 | TradingView **Pine Script 指标、策略模式、回测防重绘（Repainting）技巧与工程资源**最全索引（MIT）。 |
| [Barca0412/Introduction-to-Quantitative-Finance](https://github.com/Barca0412/Introduction-to-Quantitative-Finance) | 1,938 | 199 | Python | MIT | 2026-12-23 | 湖南大学金融科技协会开源的量化金融知识站，特色内置 **FinPaperRadar 每日金融 AI 顶会论文追踪**（MIT）。 |
| [11charts/11charts-app](https://github.com/11charts/11charts-app) | 1,157 | 445 | Markdown/多语言 | 自定义 | 2026-12-22 | **免费开源专业订单流（Order Flow）分析终端**：原生支持 **Footprint 足迹图、Delta 聚类、CVD 累计成交量差、TPO 市场轮廓、DOM 盘口深度与 Tick 级逐笔回放**！ |
| [LuxAlgo/PineTS](https://github.com/LuxAlgo/PineTS) | 1,084 | 270 | TypeScript | AGPL-3.0 | 2026-12-23 | **LuxAlgo 开源的 TradingView Pine Script 运行时（Node.js & 浏览器）**（AGPL-3.0）！可直接把海量 TradingView Pine 策略迁移到本地回测与执行系统。 |
| [Leo4815162342/dukascopy-node](https://github.com/Leo4815162342/dukascopy-node) | 1,042 | 156 | TypeScript | 自定义 | 2026-12-02 | 极受欢迎的 Dukascopy **免费高频历史与实时 Tick 级数据下载 CLI / Node 库**，覆盖外汇、美股、ETF、指数 CFD 与商品，极适合构建高精度微结构回测库。 |
| [xingwudao/xquant-beginner](https://github.com/xingwudao/xquant-beginner) | 923 | 186 | TypeScript | 自定义 | 2026-11-02 | 《XQuant：人人都是量化交易员》现代开源教程：手把手示范用 AI 与 Python 跑通策略回测、风险评估、执行与因子研究。 |
| [tradoor-terminal/tradoor](https://github.com/tradoor-terminal/tradoor) | 605 | 126 | TypeScript | AGPL-3.0 | 2026-12-23 | **浏览器端高性能开源订单流交易终端**（AGPL-3.0），提供 Footprint 足迹图、TPO 与实时**订单簿流动性热力图（Bookmap 风格）**，Web Canvas 性能优化极佳。 |
| [dylanpersonguy/OpenCharts](https://github.com/dylanpersonguy/OpenCharts) | 533 | 173 | TypeScript | MIT | 2026-12-13 | 基于 Lightweight Charts 深度扩展的**开源自托管 TradingView 替代品**（MIT），内置丰富技术指标与画图工具，极适合前端 K 线组件借鉴。 |
| [keptaduona/wickline](https://github.com/keptaduona/wickline) | 527 | 111 | JavaScript | MIT | 2026-12-23 | 免费开源全市场实时图表应用（MIT），支持股票/期货/外汇/加密多周期、100+ 内置指标与期权链视图。 |
| [TalyxTerminal/TalyxTerminal](https://github.com/TalyxTerminal/TalyxTerminal) | 397 | 64 | Python | Apache-2.0 | 2026-12-19 | 本地优先的模块化开源金融终端（Apache-2.0），将交互图表、量化研究面板与 AI Agent 整合为可扩展插件体系。 |

---

## 三、关键工程决策横向对比矩阵

### 3.1 LLM 量化 Agent 架构四代演进与关键补丁对比

| 演进维度 | 早期多 Agent 辩论原型 | 2026 新一代工程化 LLM 量化范式 | 本期代表标杆 |
| --- | --- | --- | --- |
| **工具与数据接入** | 手写非标脚本或网页抓取，易碎且难复用 | 标准化 **MCP Server + Agent Skills**，读写严格分离 | `alpaca-mcp-server`、`okx/agent-trade-kit`、`aktools`、`CNEquity`、`claude-trading-skills` |
| **回测评测严谨度** | 直接让大模型看历史日期，存在严重未来信息泄露 | **严格 Point-in-Time 新闻隔离回测 + 公开对照榜单** | `risk-aware-trading-agents`、`ALTA`（Evidence-First）、`alphasift` |
| **记忆与自我进化** | 仅靠上下文窗口或无权重向量检索，反复犯同类错 | **结果加权召回 + 防篡改决策审计链 + 知识图谱沉淀** | `tradememory-protocol`、`LLMQuant/quant-mind`、`Loopera` |
| **实盘执行风控** | 大模型直接输出下单 JSON，幻觉即可导致爆仓 | **确定性 Fail-Closed 多重风控闸门 + 推理 RL 专用模型** | `astra-quant-agent`（62 道闸门）、`hypergrok-trading-desk`、`Trading-R1` |

---

### 3.2 策略持续迭代与抗过拟合 MLOps 技术栈选型

| 迭代环节 | 推荐开源组件（本期新增） | 解决的核心量化痛点 | 适用团队规模 |
| --- | --- | --- | --- |
| **数据血缘与定时回填** | `dagster-io/dagster` / `PrefectHQ/prefect` | 避免上游行情复权修正后下游因子表未级联重算，支持分区幂等回填 | 个人进阶 / 机构团队 |
| **极速因子清洗与计算** | `eliasswu/AlphaPurify`（Polars）/ `Heerozh/spectre`（GPU）/ `kand-ta/kand` | 摆脱 Pandas 慢循环，统一去极值、中性化与批量因子检验 | 全规模 |
| **自动公式与参数进化** | `DEAP/deap` / `Miasyster/QuantGPT` / `ray-project/ray`（Ray Tune） | 遗传规划搜索非线性表达式、多目标（收益/回撤/换手）帕累托前沿并行寻优 | 个人进阶 / 机构团队 |
| **抗概念漂移在线更新** | `online-ml/river` / `TorchTrade/torchtrade` | 市场风格切换时在线增量更新权重并自动触发分布漂移告警 | 中高频 / 轮动策略 |
| **实验版本与因子归因** | `mlflow/mlflow` + `shap/shap` | 精确绑定「代码 Git SHA + 数据快照 + 参数 + 绩效」，用 SHAP 诊断单因子失效 | 全规模（强烈推荐） |
| **策略验真与自动晋级** | `jianweiweng05/qsx-strategy-score` / `AmpyFin/ampyfin` | 用统计显著性与基准对比过滤过拟合曲线，自动化管理策略上线/降权/淘汰 | 个人进阶 / 机构团队 |

---

### 3.3 中国 A 股/期货行情协议与实盘执行通道对比

| 维度 | 代表项目（本期新增） | 语言 | 协议 | 核心优势与注意点 |
| --- | --- | --- | --- | --- |
| **A 股极速通达信协议** | `electkismet/eltdx` / `jiangtaovan/tdxrs` / `oficcejo/tdx-api` / `injoyai/tdx` | Rust / Go / Python | MIT / 自定义 | 相比传统 `rainx/pytdx` 提速一个量级；支持快照、逐笔、集合竞价及 MCP/HTTP 服务化输出 |
| **A 股 PIT 本地数据湖** | `rootSunc/CNEquity` / `khscience/OSkhQuant` / `electkismet/AxData` | Python (DuckDB) | Apache-2.0 | `CNEquity` 内置 86 个日更数据集与历史成分股，免 Token 解决幸存者偏差与 PIT 复权痛点 |
| **A 股短线/缠论专项** | `Vespa314/chan.py` / `yijixiuxin/chanlun-pro` / `simonlin1212/vibe-astock` | Python / TS | MIT / Apache-2.0 | 覆盖多级别缠论区间套、连板天梯与题材轮动情绪周期，直接服务 A 股本土交易逻辑 |
| **A 股实盘通道（QMT）** | `quant-king299/EasyXT` / `litaolemo/xtquant_big_convert` | Python | MIT | 大幅简化 MiniQMT `xtquant` 参数与异常处理，并解决大 QMT 与 MiniQMT 接口兼容切换问题 |
| **国内期货实盘（CTP）** | `ctpbee/ctpbee` / `wondertrader/wtpy` / `dromara/northstar` | Python / C++ / Java | MIT / GPL-3.0 | `ctpbee` 极致轻量适合单策略微服务；`wtpy` 兼顾 C++ 低延迟；`northstar` 提供全/半自动完整终端 |

---

### 3.4 跨语言高性能回测/执行与订单流终端对比

| 类型 | 代表项目 | 语言 | 协议 | 最值得借鉴的工程设计 |
| --- | --- | --- | --- | --- |
| **系统化期货 CTA 引擎** | `pst-group/pysystemtrade` | Python | GPL-3.0 | 波动率目标（Volatility Targeting）、品种相关性分散乘数（IDM）与换月连续合约拼接 |
| **机构级风险与定价内核** | `OpenSourceRisk/Engine`（ORE） / `tradingtechnologies/Strata` | C++ / Java | Apache-2.0 / 自定义 | 利率期限结构校准、衍生品 Greeks 归因、CVA/XVA 敞口与蒙特卡洛压力测试 |
| **多券商统一执行中枢** | `marketcalls/openalgo` / `knowm/XChange` / `crypto-chassis/ccapi` | Python / Java / C++ | AGPL / MIT | 统一订单状态机、标准化券商适配器插槽、Header-Only 零开销异步通信 |
| **低延迟执行与网关** | `roq-trading/roq-api` / `wboayue/rust-ibapi` / `quickfixgo/quickfix` | C++ / Rust / Go | MIT | FlatBuffers 共享内存通信、无锁异步事件循环与机构 FIX 报文状态机 |
| **微观订单流可视化终端** | `11charts/11charts-app` / `tradoor-terminal/tradoor` / `LuxAlgo/PineTS` | TS / Web | 自定义 / AGPL-3.0 | 浏览器端高帧率渲染 Footprint / CVD / 盘口热力图，以及开源 Pine Script AST 执行引擎 |

---

## 四、高价值源码精读清单与避坑红线

### 4.1 按架构目标推荐优先精读的 10 个核心仓库

1. **`pst-group/pysystemtrade`**（3,712 ⭐）—— 搞懂多品种商品/金融期货 CTA 真正赚钱的秘密：**不在预测多准，而在波动率目标化仓位、预测值裁剪（Forecast Capping）与跨品种风险预算**。
2. **`hudson-and-thames/arbitragelab`**（719 ⭐）—— 精读 **OU 过程最优开平仓阈值求解**与 **Copula 尾部依赖配对交易**，大幅超越简陋的 `±2σ` Z-Score 均值回归。
3. **`mnemox-ai/tradememory-protocol`**（1,477 ⭐）—— 学习如何用 **SHA-256 哈希链 + 盈亏结果加权记忆**，让 AI 交易 Agent 从实盘亏损中真正习得教训且每笔决策可审计追溯。
4. **`jackson-cmd/risk-aware-trading-agents`**（572 ⭐）—— 精读其 **Point-in-Time 新闻隔离回测框架**，建立评估任意 LLM 策略是否“偷看未来”的黄金标尺。
5. **`0xethanq/astra-quant-agent`**（437 ⭐）—— 拆解其 **62 道 Fail-Closed 风控闸门清单**，直接复用到任何 AI 自动交易或实盘桥接系统的熔断层。
6. **`eliasswu/AlphaPurify` + `Heerozh/spectre`**（656 ⭐ / 985 ⭐）—— 对比 **Polars CPU 多线程** 与 **PyTorch GPU 张量** 两种现代因子清洗/回测加速范式。
7. **`kieranjwood/trading-momentum-transformer`**（648 ⭐）—— 精读变动点检测（CPD）与 Attention 结合的**可解释深度时间序列动量**，学习深度学习如何在低信噪比金融时序中控制过拟合。
8. **`Vespa314/chan.py` + `electkismet/eltdx`**（2,486 ⭐ / 865 ⭐）—— A 股深度研究必读：前者提供最严谨的多级别缠论递归与区间套实现，后者提供 Rust+Python+MCP 新一代通达信逐笔与快照协议。
9. **`marketcalls/openalgo` + `quant-king299/EasyXT`**（3,202 ⭐ / 764 ⭐）—— 学习如何将多券商/MiniQMT 实盘执行抽象成高可用、易容错的统一执行网关层。
10. **`NVIDIA-AI-Blueprints/portfolio-optimization`**（522 ⭐）—— 学习在大规模标的池下如何引入 GPU 加速求解 **Mean-CVaR 与复杂业务约束组合优化**。

### 4.2 工程落地五大避坑红线

1. **严防开源协议传染**：本期收录的 `OpenAlice`、`openalgo`、`thetagang`、`optopsy`、`PineTS`、`tradoor`、`bbgo`、`banbot`、`panda_factor`、`WyckoffTradingAgent` 等采用 **AGPL-3.0 / GPL-3.0**。商业或闭源产品切勿直接拷贝源码，应仅借鉴论文/架构思想或严格以独立进程/HTTP 外部服务隔离调用；优先直接集成 `MIT` / `Apache-2.0` / `BSD` 协议仓库。
2. **警惕历史高星但已归档/停更仓库**：如 `gbeced/pyalgotrade`（已归档）、部分 2020–2023 年停更的旧加密机器人与旧版教程仓，仅适合学习设计思路，生产选型请优先挑选 **2026 年仍高频更新** 的仓库。
3. **LLM 自动交易绝不可跳过确定性风控层**：无论模型推理能力多强（哪怕是 `Trading-R1`），下单前必须经过纯确定性代码校验（单笔资金上限、总杠杆上限、涨跌停/T+1 规则、日内亏损熔断、重复发单幂等锁），严禁把实盘私钥/下单权无闸门交给自由文本输出。
4. **切忌“回测高夏普即上线”**：必须叠加 **PIT 数据防未来函数**（参考 `CNEquity` / `risk-aware-trading-agents`）、**成本与滑点惩罚**、**统计验真**（参考 `qsx-strategy-score`）与 **实验全量留痕**（参考 `MLflow`），否则 90% 的回测收益只是多重检验过拟合。
5. **跨平台与本土市场差异不可硬搬海外框架**：美股/加密机器人默认支持 `T+0`、做空、无涨跌停与 24/7 连续盘；迁移至中国 A 股与商品期货时，必须显式重写 `T+1`、10%/20%/30% 涨跌停封板流动性冻结、印花税/过户费、期货夜盘交易时钟与交割月自然人限仓约束。

---

## 五、面向自研多资产量化平台的可直接借鉴落地点

结合自研多资产量化终端（如 **QuantMatrix CN**）的演进路线，从本期 150 项高星工程中最值得优先吸收的 **6 项高 ROI 能力**如下：

1. **AI 决策防篡改记忆与结果加权复盘（借鉴 `tradememory-protocol` + `risk-aware-trading-agents`）**：为 AI 投研/策略建议建立 SHA-256 决策台账与 T+5/T+20 事后盈亏打分，既防止提示词漂移，也让系统基于真实胜率动态调整 Agent 发言权重。
2. **交易前确定性 Fail-Closed 熔断闸门矩阵（借鉴 `astra-quant-agent` + `openalgo`）**：将实盘/仿真发单桥的合规检查扩展为可配置的多层硬风控规则清单（单日亏损熔断、异常波动停机、单标的集中度、连续亏损冷静期）。
3. **策略迭代版本追踪与自动验真打分（借鉴 `MLflow` + `qsx-strategy-score` + `AmpyFin`）**：把每次回测的策略源码哈希、参数、数据集指纹与对比基准的统计显著性检验（是否显著战胜 Buy & Hold）结构化入库，形成“研发 → 验真 → 晋级模拟盘 → 淘汰”完整生命周期。
4. **期货 CTA 波动率目标缩放与统计套利 OU 最优边界（借鉴 `pysystemtrade` + `arbitragelab`）**：升级跨品种套利与商品期货策略引擎，引入波动率目标仓位缩放、相关性分散乘数及 OU 过程解析最优开平仓阈值。
5. **A 股本土数据源与缠论/订单流增强（借鉴 `CNEquity` + `eltdx`/`tdxrs` + `chan.py` + `11charts`）**：引入更快的通达信协议采集容灾、严格历史成分 PIT 防幸存者偏差机制，以及 Footprint/CVD 盘口微观成交量失衡视图。
6. **开源 Pine Script 策略迁移能力（借鉴 `LuxAlgo/PineTS` + `MyTT`）**：让用户将日常在 TradingView 或通达信积累的指标与策略脚本无缝导入本地量化终端回测与监控。
