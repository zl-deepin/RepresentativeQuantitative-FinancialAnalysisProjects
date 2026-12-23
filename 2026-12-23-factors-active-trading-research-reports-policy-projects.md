# 2026 因子工程、主动交易、深度投研、研报自动化与政策研究开源项目专题调研报告

> **调研日期**：2026-12-23
> **数据来源**：GitHub REST Search API 实时采集 + Google 检索交叉核验
> **定位与关联**：本文为 [2026-12-22 量化交易与金融分析全景调研报告（276 个项目 · 16 大赛道）](./2026-12-22-representative-quant-finance-projects.md) 的**专题纵深拓展篇**。本篇进一步跳出常规回测引擎与行情终端，专项深挖**因子编译器与 Barra 风控、主动交易与复盘系统、长程深度投研与图谱 RAG、代码化活研报与数值评测基准、以及央行/财政/立法政策研究**五大方向，新增精选 **60 个**（主表 **57 个** + 关联姊妹/内核仓 3 个）实时核验的高价值代表性开源仓库（两篇合计去重覆盖 **336 个**标杆开源项目）。
> **阅读提示**：本文所有 Star / Fork / 最近更新日期均为 **2026-12-23 当日实时数据**；已归档（`[ARCHIVED]`）或采用强传染协议（AGPL/GPL）的项目均已显式标注。

---

## 目录

- [一、专题全景概览与核心范式跃迁](#一专题全景概览与核心范式跃迁)
  - [1.1 本期五大专题 Top 15 速览榜](#11-本期五大专题-top-15-速览榜)
  - [1.2 五大专题协同投研架构图](#12-五大专题协同投研架构图)
  - [1.3 五大纵深方向的关键范式跃迁](#13-五大纵深方向的关键范式跃迁)
- [二、五大专题深度盘点（60 个新增精选项目）](#二五大专题深度盘点60-个新增精选项目)
  - [专题 1：因子工程——表达式编译器、自动因子挖掘、Barra 风险模型与实证资产定价](#专题-1因子工程表达式编译器自动因子挖掘barra-风险模型与实证资产定价)
  - [专题 2：主动交易——聪明钱/价格行为结构、盘中扫描、交易复盘日志与实盘券商接口](#专题-2主动交易聪明钱价格行为结构盘中扫描交易复盘日志与实盘券商接口)
  - [专题 3：深度投研——长程 Deep Research 智能体、产业链图谱 RAG 与本土多 Agent](#专题-3深度投研长程-deep-research-智能体产业链图谱-rag-与本土多-agent)
  - [专题 4：研报工程——代码化活研报、逻辑传导图、券商研报库与金融 QA 评测基准](#专题-4研报工程代码化活研报逻辑传导图券商研报库与金融-qa-评测基准)
  - [专题 5：政策研究——财政税收微仿真、央行 FOMC 鹰鸽 NLP、立法追踪与宏观数据](#专题-5政策研究财政税收微仿真央行-fomc-鹰鸽-nlp立法追踪与宏观数据)
- [三、核心技术横向对比矩阵](#三核心技术横向对比矩阵)
  - [3.1 四代自动因子挖掘方法论对比](#31-四代自动因子挖掘方法论对比)
  - [3.2 深度投研与图谱 RAG 底座选型对比](#32-深度投研与图谱-rag-底座选型对比)
  - [3.3 政策研究三大工程化路径对比](#33-政策研究三大工程化路径对比)
- [四、源码精读建议与专题级避坑红线](#四源码精读建议与专题级避坑红线)
- [五、总结](#五总结)

---

## 一、专题全景概览与核心范式跃迁

### 1.1 本期五大专题 Top 15 速览榜

| 排名 | 项目 | Star | Fork | 主语言 | 协议 | 最近更新 | 所属专题 | 一句话核心价值 |
| ---: | --- | ---: | ---: | --- | --- | --- | --- | --- |
| 1 | [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | 86,710 | 12,345 | Python | MIT | 2026-12-23 | 深度投研底座 | 字节开源的长程 SuperAgent 深度研究引擎，支持沙箱写码画图、MCP 与私有部署 |
| 2 | [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) | 41,283 | 5,953 | Python | MIT | 2026-12-22 | 产业链图谱 RAG | 轻量高速的图谱增强 RAG，适合穿透企业供应链、股权与上下游传导关系 |
| 3 | [khoj-ai/khoj](https://github.com/khoj-ai/khoj) | 38,519 | 2,610 | Python | AGPL-3.0 | 2026-12-20 | 私有投研大脑 | 自托管私有 AI 研究助手，整合本地研报库、联网检索与定时自动化研究 |
| 4 | [microsoft/graphrag](https://github.com/microsoft/graphrag) | 37,183 | 3,957 | Python | MIT | 2026-12-21 | 产业链图谱 RAG | 微软开源模块化图谱 RAG，通过实体关系社区摘要解决跨几十份年报的全局归纳 |
| 5 | [stanford-oval/storm](https://github.com/stanford-oval/storm) | 32,083 | 3,036 | Python | MIT | 2025-09-30 | 深度研报撰写 | 斯坦福开源多视角模拟专家访谈与严格交叉引用长文综述生成框架 |
| 6 | [assafelovic/gpt-researcher](https://github.com/assafelovic/gpt-researcher) | 31,292 | 4,363 | Python | Apache-2.0 | 2026-12-19 | 深度投研 Agent | 生态最成熟的开源自主深度研究 Agent，支持本地私有文档 + 公网混合检索 |
| 7 | [Alibaba-NLP/DeepResearch](https://github.com/Alibaba-NLP/DeepResearch) | 20,228 | 1,545 | Python | Apache-2.0 | 2026-02-27 | 深度研究框架 | 通义开源的深度研究智能体模型与长链路信息综合框架 |
| 8 | [dzhng/deep-research](https://github.com/dzhng/deep-research) | 20,002 | 2,012 | TypeScript | MIT | 2026-04-11 | 深度研究极简内核 | 极简递归深度+广度研究搜索树实现，代码极短、半小时可通读核心循环 |
| 9 | [langchain-ai/open_deep_research](https://github.com/langchain-ai/open_deep_research) | 12,668 | 1,885 | Python | MIT | 2026-08-10 | 深度研究参考 | LangGraph 状态机驱动的规范版深度研究工作流参考架构（已归档） |
| 10 | [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research) | 9,868 | 1,053 | Python | MIT | 2026-12-22 | 本地隐私深研 | 全面支持本地私有大模型（Ollama/llama.cpp）的合规离线深度研究框架 |
| 11 | [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) | 8,463 | 653 | Python | Apache-2.0 | 2026-11-30 | 预测与研究 Agent | 面向复杂研究与事件预测任务专门优化的长程推理智能体 |
| 12 | [zilliztech/deep-searcher](https://github.com/zilliztech/deep-searcher) | 8,422 | 828 | Python | Apache-2.0 | 2026-09-22 | 私有数据深研 | 结合向量数据库与多步推理的企业私有研报库深度搜索引擎 |
| 13 | [evidence-dev/evidence](https://github.com/evidence-dev/evidence) | 7,214 | 475 | TypeScript | MIT | 2026-12-22 | 代码化活研报 | 「研报即代码」神器：Markdown + DuckDB/SQL 直接生成可刷新交互式数据研报 |
| 14 | [simonlin1212/TradingAgents-astock](https://github.com/simonlin1212/TradingAgents-astock) | 4,254 | 1,051 | Python | Apache-2.0 | 2026-12-19 | A 股特色投研 | 基于 TradingAgents 深度适配 A 股龙虎榜、游资席位与解禁博弈的 7 分析师框架 |
| 15 | [joshyattridge/smart-money-concepts](https://github.com/joshyattridge/smart-money-concepts) | 2,361 | 946 | Python | MIT | 2026-04-03 | 主动交易结构 | 将 ICT 聪明钱价格行为（FVG/BOS/订单块/流动性扫荡）形式化为可回测特征 |

> 本期高含金量垂类工程（虽 Star 未破万但工程/研究价值极高）：`simonlin1212/global-stock-data`（2,103 ⭐）、`trevorstephens/gplearn`（1,905 ⭐）、`owid/owid-grapher`（1,583 ⭐）、`JoinQuant/jqdatasdk`（1,444 ⭐）、`FutunnOpen/py-futu-api`（1,338 ⭐）、`ICT-FinD-Lab/alphagen`（1,321 ⭐）、`OpenSourceAP/CrossSection`（1,113 ⭐）、`unitedstates/congress`（1,070 ⭐）、`0xfdf/toraniko`（1,010 ⭐）、`Eleven-Trading/TradeNote`（1,003 ⭐）、`Menooker/KunQuant`（338 ⭐，因子表达式 C++/GPU 编译器）、`PolicyEngine/policyengine-us`（188 ⭐，财政规则微仿真）、`gtfintechlab/fomc-hawkish-dovish`（77 ⭐，ACL 央行鹰鸽 NLP）。

---

### 1.2 五大专题协同投研架构图

如果把**政策研究、深度投研、因子工程、主动交易与活研报**打通，现代个人或小团队完全可以用开源组件搭出超越单一量价回测的多维闭环：

```mermaid
flowchart TD
    P["1. 政策与宏观催化层<br/>unitedstates/congress / openstates / fomc-hawkish-dovish / PolicyEngine / OWID"] --> R["2. 长程深度投研与图谱穿透<br/>DeerFlow / STORM / GPT-Researcher + LightRAG / GraphRAG + DeepEar"]
    D["多维数据与研报语料<br/>global-stock-data / jqdatasdk / Equibles(MCP) / manymore13/report"] --> R
    D --> F["3. 工业级因子工程与风控<br/>KunQuant(C++编译) / AlphaGen / alpha-gfn / CrossSection(200+异象) / Toraniko(Barra)"]
    R --> RP["4. 代码化活研报与数值核验<br/>Evidence(MD+SQL) / FinQA(PoT思想) / FinanceBench(幻觉基准)"]
    F --> A["5. 主动交易执行与量化复盘<br/>PKScreener / smart-money-concepts -> Futu / Schwab / Longport -> TradeNote(MAE/MFE)"]
    RP --> A
    A -. "盘后归因与失败模式反馈" .-> F
    A -. "新假设与事件追踪" .-> R
```

---

### 1.3 五大纵深方向的关键范式跃迁

1. **因子工程从「手写 Pandas」跃迁到「编译器 + 去冗余自动挖掘 + 开源 Barra 风控」**
   `Menooker/KunQuant` 证明因子表达式本质上是可做公共子表达式消除、算子融合与 SIMD/GPU 代码生成的计算图（提速 100 倍+）；挖掘端从单因子搜索升级为 `AlphaGen` / `alpha-gfn` 的低相关性因子集合搜索；风控端则有 `0xfdf/toraniko`（Polars 驱动）让中小团队也能跑出对标 Barra 的风格/行业剥离。
2. **主动交易系统的核心价值从「盯盘看图」转向「结构形式化 + 执行零摩擦 + 盘后 MAE/MFE 量化复盘」**
   主观交易者最大的瓶颈是不可统计、难以迭代。通过 `smart-money-concepts` 把盘口与价格行为形式化、用 `PKScreener` 做全市场实时条件扫描、再把 `Futu`/`Schwab`/`Longport` 的真实成交自动导入 `TradeNote` 分析最大浮亏（MAE）与最大浮盈（MFE），主观盘感才能沉淀成正期望系统。
3. **深度投研从「单轮检索问答」跃迁到「长程编排 + 产业链图谱 RAG + 多角色专家追问」**
   单轮向量 RAG 面对“某上游原材料涨价对中游三家龙头毛利率的传导链”束手无策；新一代深度投研依靠 `LightRAG`/`GraphRAG` 建立实体关系网络，配合 `DeerFlow`/`STORM` 递归拆解问题、并在沙箱内自主编写验证脚本。
4. **研报生产走向「研报即代码（Report as Code）+ 可执行数值推理（PoT）+ 严格基准评测」**
   静态 PDF/PPT 研报一旦数据更新即成废纸，且大模型极易编造百分比与同比增速。`Evidence`（Markdown + DuckDB SQL）让研报变成可随数据自动刷新的活文档，`FinQA` 的 Program-of-Thought 范式与 `FinanceBench` 评测集则成为守住“零数字幻觉”的工程底线。
5. **政策研究正从「定性拍脑袋」演进为「一手立法数据流 + 央行文本立场量化 + Rules-as-Code 政策微仿真」**
   无论是追踪国会法案进展（`unitedstates/congress`）、量化美联储 FOMC 声明的鹰鸽漂移（`fomc-hawkish-dovish`），还是用 `PolicyEngine` 把税法/补贴写成可计算规则图谱测算情景敏感度，政策 Alpha 正在变得前所未有地可工程化。

---

## 二、五大专题深度盘点（60 个新增精选项目）

### 专题 1：因子工程——表达式编译器、自动因子挖掘、Barra 风险模型与实证资产定价

本专题补齐「因子高性能计算、公式自动挖掘、Barra 风格风险中性化与学术实证基准」四大硬核环节（共 16 个；可与前篇 `Qlib`、`RD-Agent`、`AlphaGPT`、`Alphalens`、`QuantsPlaybook` 联动精读）。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [trevorstephens/gplearn](https://github.com/trevorstephens/gplearn) | 1,905 | 325 | Python | BSD-3-Clause | 2026-08-14 | **遗传规划（GP）自动因子挖掘经典引擎**。scikit-learn 风格 API，通过表达式语法树的交叉、变异与适应度筛选自动发现非线性量价公式。 |
| [ICT-FinD-Lab/alphagen](https://github.com/ICT-FinD-Lab/alphagen) | 1,321 | 348 | Python | 未声明 | 2026-06-04 | **KDD 经典 RL 自动因子挖掘框架**。核心创新是不再孤立搜索单个高 IC 因子，而是以组合表现直接作为奖励，用强化学习协同挖掘**低相关性的多因子集合（Alpha Set）**。 |
| [OpenSourceAP/CrossSection](https://github.com/OpenSourceAP/CrossSection) | 1,113 | 295 | Python | GPL-2.0 | 2026-10-27 | **顶刊 200+ 实证异象因子全集（Chen & Zimmermann）**。复现金融学顶级期刊近 50 年发表的 200+ 股票横截面异象因子，是验证因子衰减与构建基准库的第一手学术宝藏。 |
| [0xfdf/toraniko](https://github.com/0xfdf/toraniko) | 1,010 | 255 | Python | MIT | 2024-08-16 | **开源 Barra 风格多因子权益风险模型**（基于 Polars）。单机 1 分钟内完成多年期市场、行业与风格因子收益 WLS 估计与特异残差分解，风格暴露高度对标 Barra。 |
| [yli188/WorldQuant_alpha101_code](https://github.com/yli188/WorldQuant_alpha101_code) | 886 | 253 | Python | 未声明 | 2019-03-07 | WorldQuant 著名论文《101 Formulaic Alphas》最常被引用的 Python 完整代码实现对照。 |
| [popbo/alphas](https://github.com/popbo/alphas) | 605 | 162 | Python/NB | 未声明 | 2023-04-14 | 同时整理 WorldQuant Alpha101 与国泰君安 Alpha191 因子库，并串联 Alphalens 检验的中文研究对照仓库。 |
| [RndmVariableQ/AlphaAgent](https://github.com/RndmVariableQ/AlphaAgent) | 453 | 81 | Python | 未声明 | 2026-07-03 | 多 Agent 自主 Alpha 因子挖掘框架，引入防公式同质化（原创性检测）与表达式复杂度正则化约束，避免 LLM 陷入无效堆砌。 |
| [cn-vhql/FactorHub](https://github.com/cn-vhql/FactorHub) | 441 | 128 | Python | 未声明 | 2026-07-12 | 现代开源量化因子分析与管理平台，提供单因子 IC/分组测试、去极值标准化与因子生命周期管理界面。 |
| [jerryxyx/AlphaTrading](https://github.com/jerryxyx/AlphaTrading) | 400 | 147 | Python/NB | 未声明 | 2018-08-07 | 清晰的因子选股工作流教学笔记（因子构建、正交化、合成与回测），适合入门梳理多因子端到端流程。 |
| [ShiliangZhang-nku/Barra_CNE6](https://github.com/ShiliangZhang-nku/Barra_CNE6) | 391 | 171 | Python | 未声明 | 2020-01-20 | 面向 A 股的 MSCI **Barra CNE6** 风格因子体系（市值、非线性市值、动量、贝塔、残差波动、流动性、价值、成长等）完整构建参考。 |
| [dolphindb/Tutorials_CN](https://github.com/dolphindb/Tutorials_CN) | 372 | 81 | C++/DSL | Apache-2.0 | 2026-10-09 | **DolphinDB 官方中文量化工程教程库**。极佳的高性能因子计算学习材料，系统讲解海量全市场面板数据、高频 Tick 因子向量化与**流批一体实时因子引擎**设计。 |
| [Menooker/KunQuant](https://github.com/Menooker/KunQuant) | 338 | 65 | C++ | Apache-2.0 | 2026-11-06 | **硬核金融因子表达式编译器与优化器**！将 Alpha101/Alpha158 算子图经过公共子表达式消除（CSE）、算子融合后编译为 AVX SIMD / 多线程 C++ 或 GPU 内核，批处理与流式计算比 Pandas 快 **100 倍+**。 |
| [nshen7/alpha-gfn](https://github.com/nshen7/alpha-gfn) | 127 | 26 | Python/NB | 未声明 | 2026-01-23 | 前沿探索用 **GFlowNet（生成流网络）** 进行公式化因子搜索，按奖励比例采样多样化表达式，直击传统 RL 容易模式坍塌的顽疾。 |
| [UePG-21/Barra-risk-model](https://github.com/UePG-21/Barra-risk-model) | 45 | 14 | Python | 未声明 | 2023-04-11 | 精炼实现 Barra 风险模型核心底层计量步骤：EWMA 协方差、Newey-West 自相关调整、特征根风险调整（Eigen-adjusted）与波动率状态调整（VRA）。 |
| [tidy-finance/py-tidyfinance](https://github.com/tidy-finance/py-tidyfinance)（R 版 [r-tidyfinance](https://github.com/tidy-finance/r-tidyfinance) 30 ⭐） | 30 | 7 | Python | MIT | 2026-12-21 | **现代实证资产定价权威开源教材《Tidy Finance》官方库**，以极规范的可复现代码示范 Fama-MacBeth 回归、投资组合分组排序与 Fama-French / Q 因子建模。 |
| [ajde0606/hornli-hsr](https://github.com/ajde0606/hornli-hsr) | 6 | 1 | Python | MIT | 2025-10-25 | 轻量开源 Barra 特异收益模型（Specific-return model）实现，示范描述符标准化、截面 WLS 与 EWMA 因子协方差构建（可与 [quantskills/skill-risk-model](https://github.com/quantskills/skill-risk-model) 对照阅读）。 |

> **专题架构拆解：为什么 `KunQuant` + `Toraniko` 极值得精读？**
> 绝大多数个人量化系统的因子层死在两点：① 用 Pandas 逐票 `groupby().rolling()` 算几百个因子耗时数十分钟且回测/实盘两套代码；② 挖出来的所谓“高夏普因子”其实只是押注小市值或单一行业风格。精读 `KunQuant` 能打开**“把金融表达式当成编译 IR 做图优化和 SIMD 代码生成”**的底层视角；精读 `Toraniko` + `Barra_CNE6` 则能把**纯 Alpha 与风格/行业风险暴露**彻底切开。

---

### 专题 2：主动交易——聪明钱/价格行为结构、盘中扫描、交易复盘日志与实盘券商接口

主动交易（Discretionary & Semi-Systematic Trading）不是靠黑盒全自动跑高频，而是构建 **「机会扫描 → 价格行为/盘口结构识别 → 多券商低摩擦执行 → 盘后量化复盘」** 四段式增强回路（共 11 个）。

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [joshyattridge/smart-money-concepts](https://github.com/joshyattridge/smart-money-concepts) | 2,361 | 946 | Python | MIT | 2026-04-03 | **主动交易价格行为量化标杆**。将 ICT / Smart Money Concepts 中的公允价值缺口（FVG）、结构破坏（BOS/CHoCH）、订单块（Order Block）与流动性扫荡编码为确定性向量化指标，让主观交易流派可被严格回测验证。 |
| [simonlin1212/global-stock-data](https://github.com/simonlin1212/global-stock-data) | 2,103 | 308 | Python | Apache-2.0 | 2026-12-14 | 面向 AI 助手与主动交易员的美股/全球多维市场数据包：**官方源优先、零鉴权、显式标注合规级别**，覆盖 CBOE 期权情绪（Put/Call）、FINRA 做空量与 BLS 宏观数据。 |
| [JoinQuant/jqdatasdk](https://github.com/JoinQuant/jqdatasdk) | 1,444 | 196 | Python | MIT | 2026-01-29 | 聚宽官方量化数据接口包，非常值得参考其国内主动/量化选股的数据维度设计（龙虎榜、融资融券、资金流向、行业概念与聚宽因子库抽象）。 |
| [FutunnOpen/py-futu-api](https://github.com/FutunnOpen/py-futu-api) | 1,338 | 261 | Python | Apache-2.0 | 2026-04-01 | **富途牛牛 OpenD 官方 Python SDK**。覆盖港股、美股、A 股通与美股期权实时 L2 盘口订阅、条件单与程序化主动执行，亚太跨市场主动交易常用底座。 |
| [Eleven-Trading/TradeNote](https://github.com/Eleven-Trading/TradeNote) | 1,003 | 292 | JavaScript | GPL-3.0 | 2025-04-14 | **开源自托管交易复盘日志标杆**！支持多券商成交记录导入、策略/盘中情绪/错误类型打标签、K 线买卖点回放、**MAE/MFE（最大不利/有利偏移）**分析与日历盈亏统计。 |
| [alexgolec/schwab-py](https://github.com/alexgolec/schwab-py) | 504 | 129 | Python | MIT | 2026-12-07 | 嘉信理财（Charles Schwab，合并 TD Ameritrade 后美股主流主动券商）社区首选 Python API 封装，支持流式报价、期权链与复杂组合单。 |
| [michaelshimeles/terminal](https://github.com/michaelshimeles/terminal) | 433 | 110 | Rust | 未声明 | 2026-11-10 | Rust 编写的 GPU 加速类 Bloomberg 主动交易桌面终端，内置实时图表与美国国会议员交易披露追踪。 |
| [pkjmesra/PKScreener](https://github.com/pkjmesra/PKScreener) | 432 | 201 | Python | MIT | 2026-12-23 | 高活跃开源实时突破与形态选股扫描器（放量突破、箱体盘整、量价反转、多周期共振 + Telegram 实时告警），多进程扫描架构可轻松复用于美股/A 股。 |
| [tigerfintech/openapi-python-sdk](https://github.com/tigerfintech/openapi-python-sdk) | 153 | 29 | Python | 未声明 | 2026-12-06 | 老虎证券官方跨市场（美/港/新/澳股、期货与期权）OpenAPI Python SDK。 |
| [tradicted/tradicted-journal](https://github.com/tradicted/tradicted-journal) | 15 | 4 | TypeScript | MIT | 2026-12-12 | 轻量离线优先桌面交易复盘日志（Electron/React + 本地 SQLite），内置规则遵守清单（Checklist）、风险回报比核算与多组合资金曲线。 |
| [longportapp/openapi](https://github.com/longportapp/openapi) | 12 | 1 | Rust | Apache-2.0 | 2026-11-26 | 长桥证券官方开源 Rust 底层 OpenAPI SDK 底座（配套多语言绑定与 [longbridge-terminal](https://github.com/longbridge/longbridge-terminal)），适合参考现代多语言跨市场券商 SDK 架构。 |

---

### 专题 3：深度投研——长程 Deep Research 智能体、产业链图谱 RAG 与本土多 Agent

2025–2026 年，真正将投研从“写 500 字摘要”推进到“产出带交叉引用、产业链穿透与数据验证图表的万字深度研报”的，是下面这 **15 个高 Star 深度研究与图谱 RAG 工程**：

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | 86,710 | 12,345 | Python | MIT | 2026-12-23 | **字节跳动开源长程 SuperAgent 深度研究底座**！基于 LangGraph，主协调器拆解复杂投研命题 → 子 Agent 并行联网检索、在隔离沙箱内写 Python 计算画图 → 自动编译长研报/PPT，支持本地私密模型与 MCP 挂载。 |
| [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) | 41,283 | 5,953 | Python | MIT | 2026-12-22 | **轻量高速图谱增强 RAG**（EMNLP 2025）。用双层检索（局部实体 + 全局主题图谱）以远低于传统 GraphRAG 的 Token 成本实现**产业链上下游、股权关联与跨研报知识穿透**。 |
| [khoj-ai/khoj](https://github.com/khoj-ai/khoj) | 38,519 | 2,610 | Python | AGPL-3.0 | 2026-12-20 | 开源私有 AI 第二大脑：统一索引本地研报/PDF/Obsidian 笔记与全网搜索，支持自定义投研 Agent 与定时自动化追踪推送。 |
| [microsoft/graphrag](https://github.com/microsoft/graphrag) | 37,183 | 3,957 | Python | MIT | 2026-12-21 | **微软开源图谱 RAG 奠基工程**。对海量年报、访谈纪要与新闻自动抽取实体关系图并做 Leiden 层次社区聚类摘要，专治“跨数十篇文档总结宏观/行业主线”的全局问题。 |
| [stanford-oval/storm](https://github.com/stanford-oval/storm) | 32,083 | 3,036 | Python | MIT | 2025-09-30 | **斯坦福多视角深度综述引擎**。核心亮点是先生成多角色专家视角，模拟“多轮追问访谈”挖掘盲区，再整合成带严密行内引用的深度长文，极适合改造为行业/公司深度调研流水线。 |
| [assafelovic/gpt-researcher](https://github.com/assafelovic/gpt-researcher) | 31,292 | 4,363 | Python | Apache-2.0 | 2026-12-19 | 最成熟的老牌开源自主深度研究 Agent，支持“本地私有财报文档 + 全网实时网页”混合检索、规划器/执行器解耦与多格式研报导出。 |
| [Alibaba-NLP/DeepResearch](https://github.com/Alibaba-NLP/DeepResearch) | 20,228 | 1,545 | Python | Apache-2.0 | 2026-02-27 | 通义开源深度研究智能体模型与推理框架，展示如何训练和编排具备多步检索与深度归纳能力的开源 Research Agent。 |
| [dzhng/deep-research](https://github.com/dzhng/deep-research) | 20,002 | 2,012 | TypeScript | MIT | 2026-04-11 | **最适合快速通读的 Deep Research 极简参考实现**（纯 TypeScript，仅数百行代码即可看清“设定广度 breadth × 深度 depth → 递归生成子查询 → 汇总学习要点 → 输出报告”的完整核心机制）。 |
| [langchain-ai/open_deep_research](https://github.com/langchain-ai/open_deep_research) | 12,668 | 1,885 | Python | MIT | 2026-08-10 | **[ARCHIVED]** LangChain 官方基于 LangGraph 实现的模块化深度研究参考（支持先出大纲、人类审阅批准后再并行深挖各章节）。 |
| [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research) | 9,868 | 1,053 | Python | MIT | 2026-12-22 | **合规私有化深度研究标杆**，全面适配本地模型（Ollama / llama.cpp / Qwen），兼顾高检索准确率与机构内部研报数据不出网。 |
| [langchain-ai/local-deep-researcher](https://github.com/langchain-ai/local-deep-researcher) | 9,449 | 980 | Python | MIT | 2026-10-15 | **[ARCHIVED]** 极简全本地“搜索 → 总结 → 反思知识缺口 → 循环补充检索”研报写作工作流范例。 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) | 8,463 | 653 | Python | Apache-2.0 | 2026-11-30 | 专门针对**复杂深度研究与未来事件预测任务**优化的长程思考智能体框架。 |
| [zilliztech/deep-searcher](https://github.com/zilliztech/deep-searcher) | 8,422 | 828 | Python | Apache-2.0 | 2026-09-22 | Zilliz（Milvus 团队）开源的私有数据深度搜索引擎，示范如何把私有向量知识库与多步问题拆解推理深度结合。 |
| [nickscamara/open-deep-research](https://github.com/nickscamara/open-deep-research) | 6,315 | 729 | TypeScript | 自定义 | 2025-05-07 | 结合 Firecrawl 网页结构化抽取与推理模型的全栈开源 Deep Research Web 应用参考。 |
| [simonlin1212/TradingAgents-astock](https://github.com/simonlin1212/TradingAgents-astock) | 4,254 | 1,051 | Python | Apache-2.0 | 2026-12-19 | **A 股本土生态深度定制的多 Agent 投研框架**。在 TradingAgents 基础上专门接入龙虎榜、游资席位、限售解禁与 A 股特有博弈逻辑，由 7 位分析师对抗辩论输出投研结论。 |

---

### 专题 4：研报工程——代码化活研报、逻辑传导图、券商研报库与金融 QA 评测基准

如何让研报**既具备专业逻辑链条，又做到数据自动刷新、数值零幻觉且可回归评测**？这 **8 个工程**覆盖了研报生产与验收的完整闭环：

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [evidence-dev/evidence](https://github.com/evidence-dev/evidence) | 7,214 | 475 | TypeScript | MIT | 2026-12-22 | **「研报即代码」（BI / Report as Code）神器**！直接用 Markdown 撰写文字并内嵌 SQL 查询（原生直连 DuckDB / Parquet / PostgreSQL），自动编译成交互式图表与 Web 研报，彻底告别静态研报“数据过期难维护”的痛点。 |
| [manymore13/report](https://github.com/manymore13/report) | 574 | 47 | HTML | Apache-2.0 | 2026-12-22 | 每日定时更新的中文券商与行业研究报告聚合检索仓库，便于参考国内研报行业分类体系与搭建私有研报 RAG 语料库。 |
| [czyssrs/FinQA](https://github.com/czyssrs/FinQA) | 420 | 77 | Python | MIT | 2022-06-06 | **金融研报数值推理奠基工作（EMNLP 2021）**。针对财报“表格 + 文本”多步数值计算提出 **Program-of-Thought**（输出可执行算式程序而非直接生成数字），奠定现代金融研报防数值幻觉范式。 |
| [patronus-ai/financebench](https://github.com/patronus-ai/financebench) | 407 | 8 | Python/NB | 未声明 | 2024-12-03 | **业界公认最严苛的公开财报/研报开放域问答评测集（FinanceBench）**。涵盖真实上市公司 10-K/10-Q/8-K 多跳核对问题，是检验自研 Financial RAG 幻觉率的必备回归测试基准。 |
| [HKUSTDial/DeepEar](https://github.com/HKUSTDial/DeepEar) | 304 | 41 | Python | MIT | 2026-08-22 | **顺风耳（港科大开源）**：专注金融深度研究与信号追踪，特色在于将全网舆情与财报信息自动梳理成**可视化投资逻辑传导图（Draw.io）+ 带原文引用溯源的结构化研报**。 |
| [daniel3303/Equibles](https://github.com/daniel3303/Equibles) | 259 | 36 | C# | AGPL-3.0 | 2026-12-23 | 自托管开源金融数据 MCP Server，专门向 AI 研报写作 Agent 供应结构化 SEC 公告与 XBRL 财报指标。 |
| [NExTplusplus/TAT-QA](https://github.com/NExTplusplus/TAT-QA) | 150 | 31 | Python | MIT | 2024-12-09 | 包含 16,552 道真实企业财报“混合表格+正文”问答的大规模金融数值与跨表推理评测集。 |
| [czyssrs/ConvFinQA](https://github.com/czyssrs/ConvFinQA) | 129 | 37 | Python | MIT | 2022-11-09 | FinQA 多轮对话进阶版（EMNLP 2022），评测模型在连续追问（Chain of Numerical Reasoning）场景下的财务指标一致性。 |

---

### 专题 5：政策研究——财政税收微仿真、央行 FOMC 鹰鸽 NLP、立法追踪与宏观数据

政策研究在投资体系中往往具有**高赔率、长半衰期**的特征，但开源生态高度分散。以下 **7 个标杆工程**展示了如何把政策研究真正“工程化、可量化”：

| 项目 | Star | Fork | 语言 | 协议 | 最近更新 | 定位与核心值得参考点 |
| --- | ---: | ---: | --- | --- | --- | --- |
| [owid/owid-grapher](https://github.com/owid/owid-grapher) | 1,583 | 255 | TypeScript | 自定义 | 2026-12-23 | **Our World in Data 开源核心图表与数据平台**。全球顶级宏观经济、能源转型、人口结构与公共政策长周期跨国对比可视化范本，其数据版本管理与交互设计极具借鉴价值。 |
| [unitedstates/congress](https://github.com/unitedstates/congress) | 1,070 | 229 | Python | CC0-1.0 | 2026-12-09 | **美国联邦国会一手立法与表决数据采集引擎**（法案全文、修正案、委员会审议、议员投票与听证记录），追踪芯片/新能源补贴、国防预算与反垄断法案落地概率的源头数据工程。 |
| [openstates/openstates-scrapers](https://github.com/openstates/openstates-scrapers) | 929 | 523 | Python | GPL-3.0 | 2026-12-22 | 覆盖全美 50 州议会法案与监管立法的标准化多源爬虫框架，极适合学习大规模异构政府官网的结构化采集与容错设计。 |
| [PSLmodels/Tax-Calculator](https://github.com/PSLmodels/Tax-Calculator) | 329 | 169 | Python | 自定义 | 2026-11-22 | 美国开源政策仿真实验室（PSL）联邦个人所得税与薪资税微仿真引擎，可定量模拟减税/税改提案对居民可支配收入分布与联邦财政赤字的真实宏观影响。 |
| [usgpo/bill-status](https://github.com/usgpo/bill-status) | 206 | 62 | XML/Schema | 未声明 | 2024-09-18 | 美国政府出版局（GPO）官方立法状态批量 XML 数据规范与状态机定义，是构建严谨“法案推进概率预测模型”的数据字典。 |
| [PolicyEngine/policyengine-us](https://github.com/PolicyEngine/policyengine-us)（内核 [policyengine-core](https://github.com/PolicyEngine/policyengine-core) 23 ⭐） | 188 | 234 | Python | AGPL-3.0 | 2026-12-23 | **「政策即代码（Rules as Code）」顶级工程范本**！将复杂税法、补贴与福利政策编译为可执行的声明式有向依赖规则图，直接运行人群微观仿真——该范式可直接迁移至**关税阶梯、行业补贴、碳税或集采降价政策的定量情景推演**。 |
| [gtfintechlab/fomc-hawkish-dovish](https://github.com/gtfintechlab/fomc-hawkish-dovish) | 77 | 27 | Python/NLP | 自定义 | 2024-12-17 | **ACL 2023《Trillion Dollar Words》官方代码与标注集**。对美联储 FOMC 声明、会议纪要与官员讲话做**鹰派（Hawkish）/ 鸽派（Dovish）/ 中性**精细分类，是构建央行货币政策文本冲击指数与研究利率预期差的标准开源起点。 |

---

## 三、核心技术横向对比矩阵

### 3.1 四代自动因子挖掘方法论对比

| 维度 | 第一代：遗传规划（GP） | 第二代：强化学习（RL） | 第三代：生成流网络（GFlowNet） | 第四代：LLM 多 Agent 闭环 |
| --- | --- | --- | --- | --- |
| **代表工程** | `trevorstephens/gplearn` | `ICT-FinD-Lab/alphagen` · `AlphaGPT` | `nshen7/alpha-gfn` | `microsoft/RD-Agent` · `AlphaAgent` · `QuantaAlpha` |
| **搜索机制** | 语法树交叉变异 + 精英保留 | 策略网络逐步拼接逆波兰算子序列 | 按奖励分布比例采样生成多样化路径 | 基于金融假设/研报先验生成表达式或代码 |
| **核心优势** | 原理极简、无大模型调用成本 | 可直接以**因子组合池整体表现**为奖励 | 天然鼓励探索**多峰、低相关性**因子解 | **经济学可解释性最强**，可融合财报/另类数据 |
| **主要短板** | 易过拟合、表达式冗长难解释、同质化高 | 易模式坍塌（收敛到少数相似公式） | 训练调参较敏感、社区生态尚在早期 | 依赖 LLM 推理成本与严格防泄露沙箱设计 |
| **算力加速搭档** | NumPy / Numba | `Qlib` / `KunQuant` | `Qlib` / PyTorch | `KunQuant`（C++/GPU）+ `Toraniko`（Barra 检验） |

---

### 3.2 深度投研与图谱 RAG 底座选型对比

| 维度 | `bytedance/deer-flow` | `stanford-oval/storm` | `assafelovic/gpt-researcher` | `LightRAG` / `GraphRAG` | `local-deep-research` |
| --- | --- | --- | --- | --- | --- |
| **核心范式** | 长程 SuperAgent + 沙箱执行 | 多专家视角模拟访谈综述 | Planner + 并行检索 + 撰稿 | 实体关系图谱 + 社区摘要 | 全本地模型多步迭代深研 |
| **最擅长投研场景** | 需写 Python 跑数画图、出长报告/PPT 的综合课题 | 陌生行业/公司全貌尽调，避免流于表面 | 公网新闻 + 本地 PDF 财报混合快速研究 | **产业链上下游传导、股权/竞品关系穿透、跨几十份研报归纳** | 严格要求数据不出网的机构私有化研究 |
| **确定性计算能力** | **强（内置隔离代码沙箱）** | 弱（偏文本综述与引用） | 中（依赖外部工具扩展） | 弱（专注知识组织与检索） | 中（可挂载本地工具） |
| **开源协议** | MIT | MIT | Apache-2.0 | MIT | MIT |

---

### 3.3 政策研究三大工程化路径对比

| 路径 | 代表工程 | 输入数据 | 产出物 | 在投资研究中的直接用法 |
| --- | --- | --- | --- | --- |
| **1. 立法与监管进度流** | `unitedstates/congress` · `openstates` · `usgpo/bill-status` | 议案全文、修正案、委员会审议与投票状态 | 结构化政策推进时间线与通过概率追踪 | 事件驱动跟踪行业补贴、税收优惠、国防/基建预算与反垄断催化节点 |
| **2. 央行与政策文本 NLP** | `gtfintechlab/fomc-hawkish-dovish`（+ `ProsusAI/finBERT`） | FOMC 声明、会议纪要、央行官员演讲、政府工作报告 | 鹰鸽倾向时间序列指数、政策预期差冲击（Shock） | 量化货币政策拐点、结合国债收益率/VAR 模型测算资产久期敏感度 |
| **3. 规则代码化微仿真** | `PolicyEngine` · `PSLmodels/Tax-Calculator` | 法律/税制/关税/补贴条款 + 行业或人群微观样本 | 参数化政策情景推演表（收入/利润/需求弹性） | 将“如果关税上调 X% / 补贴退坡 Y%”转化为可复现的定量财务敏感度测算 |

---

## 四、源码精读建议与专题级避坑红线

### 4.1 按 5 个高阶命题定向精读源码

1. **想把因子计算提速 100 倍**：精读 `Menooker/KunQuant`（金融表达式编译图优化与 SIMD 代码生成）+ `dolphindb/Tutorials_CN`（流批一体因子面板范式）。
2. **想彻底吃透 Barra 多因子风险归因**：精读 `0xfdf/toraniko`（Polars 极速工程实现）+ `ShiliangZhang-nku/Barra_CNE6`（A 股因子定义）+ `UePG-21/Barra-risk-model`（EWMA/Newey-West/特征根调整数学细节）。
3. **想把主观盘感变成可统计闭环**：精读 `joshyattridge/smart-money-concepts`（价格行为规则形式化）+ `Eleven-Trading/TradeNote`（成交记录导入与 MAE/MFE 复盘数据模型）。
4. **想自建机构级 AI 深度投研与活研报系统**：先读 `dzhng/deep-research`（半小时吃透递归深研核心）→ 进阶读 `bytedance/deer-flow` + `stanford-oval/storm` + `HKUDS/LightRAG` → 报告呈现读 `evidence-dev/evidence`（Markdown + DuckDB SQL 活研报）→ 验收对齐 `patronus-ai/financebench` 与 `czyssrs/FinQA`。
5. **想打开政策与宏观量化新维度**：精读 `PolicyEngine/policyengine-core`（Rules-as-Code 声明式规则引擎设计）+ `gtfintechlab/fomc-hawkish-dovish`（央行鹰鸽文本标注与分类管线）+ `owid/owid-grapher`（宏观长周期可视化与数据版本管线）。

### 4.2 五条专题级工程避坑红线

1. **因子挖掘中的「风格伪装」与「多重检验陷阱」**：用 GP/RL/LLM 日挖上千因子时，若不做 Barra 风格与行业中性化（`Toraniko`）及样本外衰减检查，90% 以上的高 IC 因子本质都是小市值/动量暴露或过拟合噪音。
2. **主动交易指标的「重绘（Repainting）与未来函数」陷阱**：诸如 Swing High/Low、Order Block、流动性扫荡等价格行为指标（如 SMC 类库）在确认高低点时通常需要右侧若干根 K 线确认——**回测中严禁把“事后才确认的拐点”当成当下可成交信号**。
3. **Deep Research 的「二手信息污染」与「幻觉引用」陷阱**：通用深度研究 Agent 联网搜索时极易抓取互相抄袭的营销自媒体文章并当作“多源佐证”。投研场景必须给**一手权威源（SEC EDGAR / 交易所公告 / 央行官网 / 政府公报）**设置最高检索权重，并用 `FinanceBench` 思路强制核验所有核心数字。
4. **研报数值计算的「口径漂移」陷阱**：不同季度/不同券商研报对 Non-GAAP 净利润、自由现金流、TTM 估值与前复权基准的定义并不一致。用 `FinQA` 的 Program-of-Thought + 确定性计算沙箱时，必须显式锁定财务科目口径与货币单位。
5. **政策研究的「预期差（Priced-in）」盲区**：单看政策文本“利好/利空”或“鹰派/鸽派”往往不够——市场交易的是**相对事前一致预期的边际变化**（例如 FOMC 虽偏鹰但“不如点阵图/期货隐含利率那么鹰”，资产反而上涨），务必结合市场隐含定价（如利率期货、预测市场或基准收益残差）交叉验证。

---

## 五、总结

本次针对**因子、主动交易、深度投研、研报工程、政策研究**五大方向的纵深拓展，补齐了前篇全景调研之外的 **60 个高价值新增工程**（两篇累计去重覆盖 **336 个**代表性仓库），核心可凝练为五点结论：

1. **因子研究正在工业化与编译器化**：`KunQuant` 解决算力瓶颈，`AlphaGen`/`alpha-gfn`/`RD-Agent` 解决低相关性因子发现，`Toraniko`/`Barra_CNE6` 解决风格风险剥离，`CrossSection`/`Tidy Finance` 提供严谨学术基准。
2. **主动交易值得借鉴“形式化 + 量化复盘”双引擎**：`smart-money-concepts`、`PKScreener` 与 `TradeNote`（MAE/MFE 复盘）打通了“主观经验 → 规则检验 → 行为统计进化”的正循环。
3. **深度投研的决胜架构是「长程编排 + 产业链图谱 + 沙箱计算」**：`DeerFlow` + `STORM` + `LightRAG/GraphRAG` 组合远胜单轮问答式 ChatBot，尤其适配需要跨年报、跨产业链多跳求证的买方研究。
4. **研报的未来是「活文档 + 可执行公式 + 基准回归」**：用 `Evidence` 把研报写成可随 DuckDB/Parquet 自动刷新的代码，用 `FinQA`/`FinanceBench` 约束零数字幻觉，彻底把分析师从重复贴图核数中解放出来。
5. **政策研究完全可以走向“可计算、可追踪”**：结合 `unitedstates/congress` 的一手立法流、`fomc-hawkish-dovish` 的央行语义指数与 `PolicyEngine` 的 Rules-as-Code 规则推演思路，能为宏观择时与产业主题投资开辟一条极难被纯量价策略内卷的新 Alpha 维度。
