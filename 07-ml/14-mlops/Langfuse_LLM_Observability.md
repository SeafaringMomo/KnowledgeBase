---
title: Langfuse：开源 LLM 可观测性与评估平台
tags: [技术, mlops, llm, 可观测性]
updated: "2026-12-04"
---

# Langfuse：开源 LLM 可观测性与评估平台

## 简介
Langfuse 是一个**开源的 LLM 工程平台**，把三件在 LLM 应用里经常分散的事合到一个系统里：**链路追踪（tracing）、评估（evaluation）、提示词管理（prompt management）**。

一句话定位：**LLM 应用的 Datadog + 提示词仓库 + 轻量评估台**。

它和传统 APM 的根本差别在于观测对象。APM 看的是请求、错误率、P99；LLM 应用的故障常常是"**一切正常但答非所问**"——HTTP 200、延迟正常、没有异常栈，输出却是错的。这类问题只能靠"把每次调用的输入输出、检索片段、工具结果、token 成本都存下来，再逐条看"来解决。

## 数据模型：三个概念

| 概念 | 含义 | 类比 |
|---|---|---|
| **Observation** | 应用里的单个步骤：LLM 调用、工具调用、检索、embedding | 一个 span |
| **Trace** | 一次完整请求（用户提问 → 最终回答），是同一 `trace_id` 下所有 observation 的集合 | 一条链路 |
| **Session** | 把多条 trace 归到一个会话（多轮对话） | 一次聊天 |

Observation 可以嵌套，用来表达应用结构；`user_id`、`session_id`、`tags`、`metadata` 这类 trace 级属性会挂在每条 observation 上，由 SDK 自动向下传递。

> 存储上是**一张宽表**：每行是 observation 级数据，外加一份 trace 级属性的副本。目的是避免查询时 join——用空间换聚合速度，这是 ClickHouse 场景下的典型取舍。

## 架构：四个存储各司其职

```
UI / API / SDK ──→ Langfuse Web (Next.js)  ──→ PostgreSQL   事务数据（用户、项目、API Key、prompt、dataset）
                       │                    ──→ Redis/Valkey 缓存 + 队列（BullMQ）
                       │                    ──→ ClickHouse   追踪数据（trace、observation、score）
                       │                    ──→ S3/Blob      原始事件 + 多模态附件
                       ↓
                 Langfuse Worker (Express) ──→ 异步消费、跑评估、导出
```

四条存储的分工不是随意选的：

| 存储 | 存什么 | 为什么是它 |
|---|---|---|
| PostgreSQL | 用户、组织、项目、API Key、prompt、dataset、评估配置 | 事务型，需要强一致 |
| ClickHouse | trace / observation / score | 列存，只扫需要的列；多节点扛写入；开源许可 |
| Redis / Valkey | 事件队列 + 读缓存 | 队列削峰；prompt 走读缓存，热提示词不落库 |
| S3 / Blob | 原始摄入事件、图片音频等附件 | 大对象不进数据库 |

### 写入路径值得单独记：先落 S3，再进 ClickHouse

```
SDK 批量发送 → Web 接收后立即写 S3 → Redis 只存一个队列引用
            → Worker 从 S3 取出 → 写入 ClickHouse
```

这样做的目的很明确：**请求高峰不会直接打到数据库**，否则一次流量尖峰就会变成超时和写入失败。代价是链路变长、排障时要多看一层。

另一个细节：**prompt 在 SDK 侧缓存，只在后台重新校验**，首次使用时才从服务端拉。这是 prompt 管理能做到"改提示词不增加延迟"的原因。

### 建在 OpenTelemetry 之上

Langfuse 原生接受 OTLP，官方 SDK 是"OTel 客户端之上的一层薄封装"。这意味着：

- 不是只能用它家 SDK，任何发 OTel span 的框架都能接；
- 同一份 trace 可以同时发往 Langfuse（看 LLM 语义）和 Datadog/Tempo（看基础设施）；
- 换后端不用重写埋点——这是选型时最值钱的一条。

## 核心功能

| 功能 | 具体能力 |
|---|---|
| **Tracing** | LLM / 工具 / 检索 / embedding 全链路；会话、用户、成本；agent 图可视化 |
| **Prompt 管理** | 版本、发布标签（label）、Playground 调试；prompt 与 trace 关联，能看"这一版提示词实际效果如何" |
| **评估** | LLM-as-a-Judge、代码评估器、人工标注队列、用户反馈；可对生产流量按比例采样评分 |
| **Dataset / Experiment** | 把线上坏例子沉淀成回归集，改提示词后批量重跑 |
| **Dashboard / API** | 成本、延迟、质量指标；公开 API 取数 |
| **AI Gateway**（beta） | 代理模型请求并落 trace，同时做路由 |

## 开源与许可：需要看清的边界

| 项 | 情况 |
|---|---|
| 核心许可 | **MIT**，含 tracing / 评估 / prompt 管理 / dataset / dashboard / SSO，无用量限制 |
| 商业部分 | 仓库中的 `ee/` 目录单独授权，自托管需 license key |
| 自托管受限功能 | 审计日志、数据保留策略、项目级角色、服务端脱敏、Instance Management API |
| 部署 | Docker Compose（本地/试用）、Helm on K8s（生产）、AWS/Azure/GCP 方案 |

**归属变化**：2026 年 1 月，ClickHouse 宣布收购 Langfuse，公开承诺"保持开源、可自托管、不改变许可"。这解释了它为什么把分析层压在 ClickHouse 上——两者现在是同一家公司。〔收购日期与承诺转引自 ClickHouse 官方博客及第三方评测，具体条款以官方公告为准〕

## 与同类产品的对照

| 维度 | Langfuse | LangSmith | Arize Phoenix | Helicone |
|---|---|---|---|---|
| 归属 | ClickHouse（2026-01 收购） | LangChain | Arize AI | Mintlify（2026-03 收购） |
| 许可 | MIT（核心）+ EE | 闭源，SDK 为 MIT | ELv2（源码可见，非 OSI） | Apache 2.0 |
| 自托管 | 免费，功能基本对齐云版 | 仅企业版 | 免费，功能对齐 | 可自托管 |
| 接入方式 | OTel + SDK | SDK（LangChain 一等公民） | OpenTelemetry / OpenInference | HTTP 代理（改 base URL） |
| 适合 | 想自己掌控数据、不绑定框架 | 已深度使用 LangChain / LangGraph | 已有 OTel 体系、做 RAG 向量漂移分析 | 想零改造先看成本 |
| 主要短板 | 自托管要养一套 ClickHouse | 自托管门槛高、按席位计费 | ELv2 限制对外提供托管服务 | 代理视角浅，多步 agent 还原不出来 |

> 市场状态变化很快：Helicone 在 2026 年 3 月被收购后进入维护模式，新项目不宜作为长期选择。〔此条来自第三方评测汇总，建议核实后再做架构依赖〕

## 成本与失败模式

**这是选型时最容易被忽略的一半。**

| 失败模式 | 说明 |
|---|---|
| **埋点不完整 → 图表很好看但没用** | 没有 `session_id`，多轮对话就串不起来；没有 `user_id`，成本归因不了；没有 prompt 版本，就无法回答"是不是这次改动变差的" |
| **把 Langfuse 当评估框架** | 它擅长"在线评分 + 数据集回归"，但离线大规模评测（多指标、统计显著性、CI 门禁）仍需要专门的 eval 框架配合 |
| **自托管的隐性成本** | 四个组件（PG + ClickHouse + Redis + S3）都要运维。ClickHouse 的容量规划、备份、升级是真实工作量，不是 `docker compose up` 就完事 |
| **全量采集** | 每条 trace 都存输入输出，高流量下存储和成本都会膨胀；需要采样策略与保留策略 |
| **成本数字不等于账单** | 成本按内置价格表计算，自定义模型、阶梯价、缓存命中都需要自己校准 |
| **敏感数据** | 提示词里常有用户隐私；服务端脱敏属企业版功能，社区版需在采集侧自己处理 |

## 实践建议

1. **先接 OTel，再选后端**。用标准语义约定埋点，Langfuse 只是第一个消费者，不是锁定的终点。
2. **三件套必须在调用点就带上**：`session_id`、`user_id`、prompt 版本标签。事后补是最贵的一种返工。
3. **先采 100%，稳定后按比例采样**；错误样本和慢请求建议全留。
4. **自托管最小可用形态**：Web + Worker + PG + ClickHouse + Redis + S3，K8s 上用 Helm，别用 Compose 上生产。
5. **把"线上坏例子 → dataset → 重跑"这条闭环跑通**，它比看 dashboard 有用得多。
6. **和企业版边界对齐**：需要审计日志、数据保留、细粒度权限时，先确认是不是要买 license。

## 相关笔记

- [MLOps 与模型部署](MLOps_and_Deployment.md) —— 上线、监控、灰度的整体框架
- [Loop Engineering 循环工程](../../12-ai-agent/01-agent/Loop_Engineering.md) —— 单 agent 的循环与终止条件，观测点设计要和它对齐

## 参考资料

- [Langfuse 文档 · Core Concepts](https://langfuse.com/docs/observability/data-model) —— observation / trace / session 定义
- [Langfuse · Platform Architecture](https://langfuse.com/handbook/product-engineering/architecture) —— Web/Worker 与四种存储、摄入路径
- [Langfuse · Self-hosting](https://langfuse.com/self-hosting) —— 部署形态与组件清单
- [Langfuse · Open source LLM observability](https://langfuse.com/resources/engineering/open-source-llm-observability) —— MIT 与 EE 的边界
- [ClickHouse · 收购 Langfuse 公告](https://clickhouse.com/blog/clickhouse-acquires-langfuse-open-source-llm-observability)
- [GitHub · langfuse/langfuse](https://github.com/langfuse/langfuse)

*Last updated: 2026-12-04*
