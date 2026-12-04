---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 281 条内容中筛选出 12 条重要资讯。

---

**Agentic CRM 与竞品**
1. [Salesforce 推出智能体身份与记忆](#item-crm-vendors-1) ⭐️ 8.0/10
2. [Salesforce 智能体拟按量计费](#item-crm-vendors-2) ⭐️ 7.0/10
3. [Salesforce 发布 ChatGPTforce](#item-crm-vendors-3) ⭐️ 7.0/10

**企业 AI 平台与运行时**
1. [Unity Catalog 新增可组合指标](#item-ai-platform-1) ⭐️ 7.0/10
2. [Genie Code 串联 ML 全流程](#item-ai-platform-2) ⭐️ 7.0/10
3. [Agent Substrate 与 gVisor 捐赠](#item-ai-platform-3) ⭐️ 7.0/10
4. [亚马逊云科技面向 Agent 强化云平台](#item-ai-platform-4) ⭐️ 6.0/10
5. [腾讯上线 WorkBuddy 开放平台](#item-ai-platform-5) ⭐️ 6.0/10

**本体、语义层与知识图谱**
1. [Aura 文档智能正式可用](#item-ontology-1) ⭐️ 8.0/10
2. [AWS 推出上下文图](#item-ontology-2) ⭐️ 7.0/10

**AI 评测、治理与安全**
1. [OpenAI 披露对齐评测方法](#item-governance-1) ⭐️ 7.0/10
2. [Akamai 辨析智能体身份](#item-governance-2) ⭐️ 6.0/10

---

## Agentic CRM 与竞品

<a id="item-crm-vendors-1"></a>
### [Salesforce 推出智能体身份与记忆](https://www.salesforce.com/news/stories/agent-identity-business-context/) ⭐️ 8.0/10

Salesforce 宣布两项企业智能体基础设施能力 Agent Identity 与 Agent Memory：前者为每个智能体配置独立身份和 Scoped Access，以区分人与智能体的操作，并限制智能体不超过其所代表员工的权限；后者通过共享记忆，让人和多个智能体持续复用业务及客户上下文。Agent Identity 将通过 Salesforce Headless Toolkit 连接现有对象、字段、流程、校验和业务规则，并支持第三方 AI 体验中的智能体在 Salesforce 内执行操作。相关能力适用于多智能体权限治理、操作审计，以及跨客服和员工场景保持上下文连续性；但现有材料未说明具体上线时间、适用产品范围、价格或客户验证，智能体数量增长 67% 和半数智能体处于孤岛状态的数据也属于厂商陈述。

rss · Salesforce News · 12月3日 13:00

**「背景」** Salesforce 称，当前不少智能体沿用其所代表员工的登录身份，企业因而难以区分人类与智能体的操作，也难以单独管理权限。与此同时，各智能体团队往往分别建设集成、检索管道和记忆系统，容易形成重复建设及不一致的客户上下文；Agent Identity 与 Agent Memory 正是针对这两类身份治理和上下文连续性问题提出的基础设施能力。

**「竞争启示」** 这套设计将智能体基础设施拆分为身份与权限层、业务上下文与记忆层：前者复用既有 CRM 安全控制和业务规则，后者为人与多个智能体提供持续上下文。对 CRM+AI 产品而言，独立的智能体身份以及不超过委托人权限的约束，是支持第三方智能体接入并保留可审计性的具体设计参考。

**标签**: `#Salesforce`, `#智能体身份治理`, `#共享记忆`, `#权限控制`, `#多智能体架构`

---

<a id="item-crm-vendors-2"></a>
### [Salesforce 智能体拟按量计费](https://news.google.com/rss/articles/CBMimwFBVV95cUxOVi1Bal8wNGt4a3pfSHV3aUgwTm1YcVh0VGdySlVHWjVFYkVFQTBWazJkb21MQV9HbzZfYjRxclJUNnJZV0pVWGJ3Njh3MWxaQmpJRHNIaDJUYU1vVFVtUVd3QnZiQXR5RFJ4OWhoMWJtSHFYemc3TllTUmJZOWtIUGRERjBMNVFSTHNjSklqYVFoUEozSzRyX1pOVQ?oc=5) ⭐️ 7.0/10

Salesforce CEO Marc Benioff 表示，独立 AI 智能体将按照实际完成的工作量或使用量收费，而非沿用传统软件的按席位模式。现有材料仅披露这一计费方向，未说明适用产品、计量单位、具体价格、推出时间或可用范围，因此不能视为已经上线的正式定价方案。该模式主要适用于由智能体自主处理销售、客服等任务，且企业希望成本随任务执行量变化的场景。

rss · GN 竞品 CRM EN · 12月3日 07:30

**「背景」** 按席位计费通常与获授权的用户数量挂钩，而按使用量计费则将费用与智能体实际执行的工作关联。现有材料未披露具体计量单位、价格、适用产品或上线时间，因此尚无法判断该模式与 Salesforce 现有产品定价的具体关系。

**「竞争启示」** 从按席位转向按工作量计费，意味着 Agentic CRM 的商业模式可能需要围绕可核算的任务、调用或结果设计计量体系；产品设计还需同步提供用量监控、预算控制和费用归因能力。

**标签**: `#Salesforce`, `#AI智能体`, `#按量计费`, `#商业模式`, `#Agentic CRM`

---

<a id="item-crm-vendors-3"></a>
### [Salesforce 发布 ChatGPTforce](https://news.google.com/rss/articles/CBMi5gFBVV95cUxNUjVNLVJrNEJxUjNwNG15SGpGdjRRUkZIdFk3cTY5SW9nSWdxUHo4b0ZPblVRN29kLTRNcTRBbWV0MUlfX1Jadno0WGlnTHFZMzdEVlRrYmpfZDI5YnF5OElIYzFoVDRBWDljZ2hBeGJMbjM5ZHM5RGFFZVpXZ19jU3d3Tzh1WndtZndyczUzWmlDbGYySjRSTnk1d2owZHlSN0xTVVdkSF8xWEtFQlN4d2lJRmJhRS0zQ0ZBV2FjSjI0Y2djZ1hTbmRja3JyQnFidlN5azBSZXowYUFCVHZwVW5LNHgxZw?oc=5) ⭐️ 7.0/10

Salesforce 与 OpenAI 宣布推出 ChatGPTforce，计划把 Salesforce 的 AI CRM 能力引入 ChatGPT；相关报道还将其描述为双方扩大 AI CRM 集成合作。现有材料未披露具体功能、架构、定价、可用时间、覆盖地区或客户案例，因此尚无法确认其是否已经开放使用；从发布定位看，它面向企业在 ChatGPT 入口中调用 CRM 能力的场景。

rss · GN 竞品 CRM EN · 12月3日 04:15

**「背景」** Salesforce 与 OpenAI 的合作并非始于 ChatGPTforce：Salesforce 早在 2023 年发布 Einstein GPT 时，就宣布将 OpenAI 的企业级 ChatGPT 技术与 Salesforce 私有 AI 模型结合，用于生成与 CRM 数据相关的内容。此次条目所述合作则把入口进一步延伸到 ChatGPT，但现有材料不足以确认具体功能与可用范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.salesforce.com/news/press-releases/2023/03/07/einstein-generative-ai/?bc=HA">Salesforce Announces Einstein GPT, the World’s First... - Salesforce</a></li>

</ul>
</details>

**标签**: `#Salesforce`, `#OpenAI`, `#ChatGPTforce`, `#Agentic CRM`, `#产品集成`

---

## 企业 AI 平台与运行时

<a id="item-ai-platform-1"></a>
### [Unity Catalog 新增可组合指标](https://www.databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents) ⭐️ 7.0/10

Databricks 宣布 Unity Catalog Semantics 的两项新能力：Unity Catalog 关系约束，以及指标视图之间的查询时连接，使包括 Genie 在内的 AI Agent 能直接通过 SQL 发现并组合由不同团队独立治理的指标。博客称，指标视图现在可与普通表、视图或其他指标视图连接，SQL 引擎会保证每个源行在每个分组中至多贡献一次，以避免连接导致的聚合膨胀及 chasm trap、fan trap。Unity Catalog metric views 已于今年 4 月发布；Databricks 宣称已有许多客户采用，但本文未披露客户名称、效果数据、价格或具体可用范围。该能力适用于需要跨销售、客服工单和产品使用数据进行临时分析，而又不希望预先建立大量组合语义模型的企业场景。

rss · Databricks Blog · 12月3日 21:17

**「背景」** Unity Catalog 指标视图是 Databricks 用 SQL 集中定义和治理业务指标的语义层能力。11 月 11 日的 Horizon 日报曾报道，其指标视图可发布为 Power BI 语义模型，但当时跨表联接仍由 Databricks 执行；本次能力进一步面向查询时分析，允许智能体在 SQL 中连接指标视图、普通表或其他视图，并由引擎处理联接导致的聚合重复问题。\[tool-2-1\]

**「平台启示」** 这一设计将指标与关系的治理留在目录层，把具体分析范围推迟到查询时确定，使不同团队维护的语义资产可以由 Agent 动态组合。将聚合正确性保障下沉到 SQL 引擎，而不是限定在特定语义模型接口或拖拽式工具中，也有助于让 Agent、BI 工具和人工 SQL 查询共享同一套受治理指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.databricks.com/blog/unity-catalog-metric-views-now-power-bi-one-unified-governed-semantic-layer-all-your-reporting">2026-11-11 — Unity Catalog 指标接入 Power BI</a></li>

</ul>
</details>

**标签**: `#Databricks`, `#Unity Catalog`, `#AI Agent`, `#语义层`, `#指标治理`

---

<a id="item-ai-platform-2"></a>
### [Genie Code 串联 ML 全流程](https://www.databricks.com/blog/build-end-end-ml-workflows-genie-code) ⭐️ 7.0/10

Databricks 展示了 Genie Code 如何通过分阶段自然语言提示，将原始数据实验推进到模型调优、解释、部署、自动重训和健康监控，示例使用包含 145 列的 Lending Club 贷款数据构建违约预测分类器。按厂商介绍，Genie Code 由 Genie Ontology 提供上下文，可结合 Unity Catalog、工作区资产以及 MLflow、Feature Store 和 Model Serving，在“crawl、walk、run”三个阶段协助复用资产、跟踪实验并搭建生产流程，同时保留人工检查代码和决策的环节。该文章属于工作流演示，适用于企业数据科学与 MLOps 场景，但未提供价格、可用范围、权限治理细节或生产环境效果数据。

rss · Databricks Blog · 12月3日 19:20

**「背景」** Genie Code 是 Databricks 面向数据团队的 AI 开发助手，覆盖实验、模型开发、生产流水线和 BI 仪表板等工作流。其上下文基础 Genie Ontology 为智能体提供组织数据与业务关系图，使其能够结合企业环境理解资产，而非仅依据当前提示生成代码。

**「平台启示」** 这一设计将 AI 编程助手置于目录与资产关系层之上，再连接实验跟踪、特征管理、模型服务和监控工具；对企业 AI 平台而言，相比孤立生成代码，先检索可复用的数据、特征、流水线和模型，再由用户审核并逐阶段推进，更适合形成可治理的端到端开发流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.databricks.com/aws/en/genie/genie-ontology/">Genie Ontology | Databricks on AWS</a></li>
<li><a href="https://www.databricks.com/product/genie/code">AI Agent for Data Teams | Databricks Genie Code</a></li>

</ul>
</details>

**标签**: `#Databricks`, `#Genie Code`, `#MLOps`, `#自然语言开发`, `#模型部署与监控`

---

<a id="item-ai-platform-3"></a>
### [Agent Substrate 与 gVisor 捐赠](https://news.google.com/rss/articles/CBMiXkFVX3lxTE9UOVdrU3RpaGVpeTlPR1dBV3RVbk01dzJ2bVRWbzBZOUNHbFpVNHR5dHVHNXBKX0ZMYlhGa1IzQW9LZlZ5eVAzU0ZBS3ZZcWVHYjNNelpNVDVtRXdnLXc?oc=5) ⭐️ 7.0/10

据 InfoQ 中文条目，谷歌已将 Agent Substrate 与 gVisor 捐赠给 CNCF，面向大规模 AI 智能体提供更安全的运行基础设施。该组合可用于企业智能体运行时的隔离与安全治理场景，但现有材料未说明项目在 CNCF 的治理阶段、可用版本、部署范围、价格、性能边界或客户案例，因此尚无法判断其成熟度与实际效果。

rss · InfoQ 中文（经 Google News） · 12月3日 06:07

**「背景」** Google Cloud 官方信息显示，Agent Substrate、gVisor 与 OpenRL 已进入 CNCF Sandbox，其中 Agent Substrate 1.0 已在 GKE 正式可用。其设计背景是智能体可能执行生成的 Shell 命令和未经审核的软件包，因此通过 gVisor 隔离不受信任的智能体代码。

**「平台启示」** 同时捐赠智能体运行底座与隔离组件，为企业 Agent 平台提供了“运行编排层与安全沙箱分层建设”的架构参考；具体接口、隔离强度及规模化成本仍需等待项目文档验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.google.com/blog/products/containers-kubernetes/open-infrastructure-for-autonomous-agents-comes-to-cncf">Open infrastructure for autonomous agents ... | Google Cloud Blog</a></li>

</ul>
</details>

**标签**: `#Agent运行时`, `#智能体安全`, `#CNCF`, `#gVisor`, `#开源基础设施`

---

<a id="item-ai-platform-4"></a>
### [亚马逊云科技面向 Agent 强化云平台](https://news.google.com/rss/articles/CBMiUEFVX3lxTE55WEVEUXJyUHo2VEpCT2tjTms4VUJvZ1kxTE8yVGdSc0lTbGJuREZneWtLN19pX09tWV90NzFGUlVURDJBZmxzdGZDY0EzNnRy?oc=5) ⭐️ 6.0/10

36 氪报道称，亚马逊云科技正围绕 Agent 重构或强化云平台能力，方向涉及企业 AI 平台与智能体运行时。现有材料仅有文章标题，未披露具体产品名、版本、架构、价格、客户案例或可用范围，也无法确认相关能力已经上线还是仍处于规划阶段；若后续落地，其潜在适用场景包括企业智能体的开发、部署与运行管理。

rss · 36氪（经 Google News） · 12月3日 14:23

**「背景」** 36 氪的相关报道将这一方向与亚马逊云科技和 OpenAI 共同研发的企业 Agent 平台联系起来，称该平台将深度集成亚马逊云科技服务；另一篇报道则把 Bedrock Managed Agents 描述为结合 OpenAI 模型与 Agent 能力，以及亚马逊云科技基础设施、安全和服务生态的生产部署方案。当前条目本身仅有标题，尚不足以确认这些内容是否属于同一次发布，也无法核实具体产品状态与开放范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://36kr.com/p/3787649261034759">ChatGPT 拎包入住 云 计算 一 哥，你的下 一 任好同事可能是 AI-36氪</a></li>
<li><a href="https://36kr.com/p/3787351214857479">刚刚，“ 云 计算 一 哥”版龙虾发布，奥特曼打着官司也要 云 站台-36氪</a></li>

</ul>
</details>

**标签**: `#亚马逊云科技`, `#企业AI平台`, `#Agent运行时`, `#云平台`

---

<a id="item-ai-platform-5"></a>
### [腾讯上线 WorkBuddy 开放平台](https://news.google.com/rss/articles/CBMiTkFVX3lxTFAyTEpIWk0wMks4WmFWLXk5a2pocmJRdTN0dEVGOWs2SDh0ME5LcHlTQklJbVdzdjQxTk9zRGExY0kwbEpfdWIwZkN0UlRNZw?oc=5) ⭐️ 6.0/10

36 氪标题信息显示，腾讯已上线 WorkBuddy 开放平台，目标是把 Agent 能力扩展到更多企业工作场景。现有材料未披露平台的智能体构建与编排、工具调用、权限治理、运行时、定价、开放范围及客户案例，也未说明具体适用的业务场景。

rss · 36氪（经 Google News） · 12月3日 05:54

**「背景」** WorkBuddy 官网将其定位为腾讯云代码助手推出的 AI Agent 办公工具，称其可自主规划并交付多模态复杂任务，同时支持多个 Agent 并行工作。此次开放平台上线可视为其从办公工具向更多企业工作场景延伸，但现有材料尚未披露具体接入方式、权限治理或运行时机制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.workbuddy.cn/">WorkBuddy - AI Agent 办公新范式</a></li>

</ul>
</details>

**标签**: `#腾讯`, `#WorkBuddy`, `#智能体平台`, `#开放平台`, `#企业AI`

---

## 本体、语义层与知识图谱

<a id="item-ontology-1"></a>
### [Aura 文档智能正式可用](https://neo4j.com/blog/news/document-intelligence-is-now-generally-available-build-a-knowledge-graph-from-your-documents-in-neo4j-aura/) ⭐️ 8.0/10

Neo4j 宣布 Document Intelligence 已在 AuraDB 的 Free、Professional 和 Business Critical 层级正式可用，可将文本、PDF 和 Word 文件抽取为知识图谱，无需自行编写抽取代码；公告未披露额外价格。相比今年 6 月每个任务最多处理 20 份文档的预览版，正式版可按厂商说法托管导入数千份文档，并新增图像与表格抽取、与 AuraDB 既有数据的实体解析，以及用于启动和监控导入任务的 API。该能力还会保留指向来源段落的链接，并支持 Amazon S3、Google Cloud Storage 和 Azure Blob Storage，适合供应商合同与政策分析、GraphRAG 及智能体上下文检索等跨文档场景。

rss · Neo4j Blog · 12月3日 14:00

**「背景」** Document Intelligence 于同年 6 月进入预览；Horizon 2026 年 10 月 23 日日报曾记录其用 20 份 KYC 文档构建知识图谱的示例，其中“无代码”主要指实体与关系的抽取及构图环节。此次正式版将每项任务的处理规模从 20 份文档扩展至数千份，并新增图像与表格抽取、与 AuraDB 既有数据的实体解析及导入 API。 

**「建模启示」** 其建模流程先依据业务问题和文档样本提出图模型，再由用户通过对话或画布调整实体、关系与属性，体现了“机器生成初稿、业务人员审核”的语义建模分层。材料中的供应商示例还说明，应将合同建模为独立节点而非直接连接供应商与产品，以表达续约条款和不同协议下的义务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://neo4j.com/blog/graph-database/finding-the-ultimate-beneficial-owner-in-a-pile-of-kyc-documents-with-document-intelligence/">2026-10-23 — Neo4j 演示 KYC 文档受益人追查</a></li>

</ul>
</details>

**标签**: `#Neo4j AuraDB`, `#知识图谱`, `#文档智能`, `#GraphRAG`, `#智能体上下文`

---

<a id="item-ontology-2"></a>
### [AWS 推出上下文图](https://news.google.com/rss/articles/CBMiiAFBVV95cUxQVlJlVVRuejl0MGlXZ1kyRGpsa0JBVXV3ZnZEVGpMamp4UEdjcmZiME1rQlhIOVYwOFBURFpLTG5hVWdPVmctbWF1UWVSUmhJUi1PQU1CMnFFZXlMOWF1NW5BdFJHbWhpQlV2Q2UzeEtjTFJyNVhZckR4d053TDRCXzdSbG5rbnht?oc=5) ⭐️ 7.0/10

IT Brief Australia 的聚合标题称，AWS 推出了一项“上下文图”能力，旨在帮助 AI 智能体理解和利用数据。现有材料未提供正式产品名、技术架构、可用状态、价格、覆盖范围或客户案例，因此目前只能确认其宣称的方向；该能力可能面向需要智能体基于企业数据执行任务的场景，但具体适用方式仍待 AWS 披露。

rss · GN 上下文引擎 EN · 12月3日 04:18

**「背景」** 从标题看，AWS 将“上下文图”定位为帮助 AI 智能体理解和使用数据的能力，属于为智能体补充数据关系与语境的技术方向。不过，现有材料未说明它与传统知识图谱或语义层的关系，也未披露具体架构、发布状态和适用范围。

**标签**: `#AWS`, `#上下文图`, `#AI智能体`, `#知识图谱`, `#上下文引擎`

---

## AI 评测、治理与安全

<a id="item-governance-1"></a>
### [OpenAI 披露对齐评测方法](https://openai.com/index/how-we-measure-alignment) ⭐️ 7.0/10

OpenAI 介绍了衡量模型对齐的方法，包括静态评测、训练与部署期间的持续监控，以及对抗性审计。文章同时讨论各方法能够发现的问题及其局限，但现有材料未披露具体指标、流程、工具或实证结果。该框架可用于企业 AI 模型上线前的质量与安全门禁，以及上线后的持续监测和风险审计。

rss · OpenAI News · 12月3日 12:00

**「背景」** OpenAI 将“对齐”衡量界定为：评估模型在可能遇到的不同情境中，能否按预期行为以及可以被信任到何种程度；其认为，可测量性是判断对齐工作是否取得进展的前提。

**「治理启示」** 企业 AI 平台可将对齐治理拆分为上线前评测、训练与运行期监控、独立对抗审计三层，避免依赖单次静态测试；同时需要明确每层方法的能力边界，防止把通过评测等同于持续安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/how-we-measure-alignment/">How we measure alignment | OpenAI</a></li>

</ul>
</details>

**标签**: `#AI对齐`, `#模型评测`, `#部署监控`, `#对抗性审计`, `#AI治理`

---

<a id="item-governance-2"></a>
### [Akamai 辨析智能体身份](https://news.google.com/rss/articles/CBMijgFBVV95cUxQY0lnX2RQUE14TjNJS0UyeVpRR01DTXdvVk8wTlB3VjVXRWNPYnZtRV8zWEg1Yk5rT2ZRNHNJOFE0QnBPOWw1enpUSmZKQVR5MUJZVy1QZEhqOWx3NzV5NlpoVHBrX251dUFETHgzSEg0Zy1BWmhia1VPZWdwUm9DeXlzWXFMUlVTREZOUktn?oc=5) ⭐️ 6.0/10

Akamai 发布文章《Signed vs. Signaled: What an AI Agent’s Identity Proves》，讨论 AI 智能体的签名身份与信号化身份分别能够证明什么。现有材料仅包含标题，未披露具体协议、产品能力、版本、价格、客户案例或实施数据，因此无法确认其是否提出了已上线方案。该议题适用于企业规划智能体身份验证、权限控制与审计机制时，区分密码学签名和外部身份信号的证明边界。

rss · GN 智能体治理与评测 EN · 12月3日 14:18

**「背景」** Akamai 将 AI 智能体身份区分为“签名”与“信号化”两类证明思路，核心问题是不同身份依据各自能够证明什么。当前条目仅有标题，未提供具体协议、验证流程、产品能力或案例，因此尚无法判断其是否提出了可直接用于企业智能体权限与审计体系的方法。

**标签**: `#智能体身份`, `#身份验证`, `#数字签名`, `#AI治理`

---