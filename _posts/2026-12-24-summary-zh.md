---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

> 从 183 条内容中筛选出 12 条重要资讯。

---

**Agentic CRM 与竞品**
1. [Salesforce Apex Actions 用户模式执行](#item-crm-vendors-1) ⭐️ 6.0/10
2. [Expedia Cruises 推出 AI CRM](#item-crm-vendors-2) ⭐️ 6.0/10

**企业 AI 平台与运行时**
1. [HPE 用 AWS Quick 查询多云账单](#item-ai-platform-1) ⭐️ 7.0/10
2. [AWS Quick 智能体式 BI 迁移](#item-ai-platform-2) ⭐️ 7.0/10

**本体、语义层与知识图谱**
1. [浩鲸科技通过本体能力评测](#item-ontology-1) ⭐️ 7.0/10

**企业知识资产与 Know-how**
1. [Spring AI 一体化实践指南](#item-knowledge-1) ⭐️ 6.0/10

**Agent 协议与开发生态**
1. [Things 3.26 接入 MCP](#item-protocols-1) ⭐️ 6.0/10

**AI 评测、治理与安全**
1. [METR 审计 Anthropic 智能体](#item-governance-1) ⭐️ 7.0/10
2. [DeepMind 提示注入防御的 2.2 倍结果](#item-governance-2) ⭐️ 7.0/10
3. [OpenAI 暂停万级 Agent 实验](#item-governance-3) ⭐️ 7.0/10

**行业 AI 落地**
1. [物原科技发布 TensorAxiom](#item-industry-1) ⭐️ 6.0/10

**分析师与研究**
1. [IDC 预测数据中心转向 Token 产出](#item-research-1) ⭐️ 6.0/10

---

## Agentic CRM 与竞品

<a id="item-crm-vendors-1"></a>
### [Salesforce Apex Actions 用户模式执行](https://news.google.com/rss/articles/CBMimgFBVV95cUxQMkt4c2tnWUM3R0xrZGktd1ZVcUNGdFBENGw3cno0bkFmUGE3V2kzY0U3all1V1V6OU5tYVRUdHFuS3NGQkQtV2NrU2FKYmUzQ0NhSFh1SjNUX01sd1ZnZDVRX2dZeEFoV2xqeG03UDdBVjN1Ulk0Ql9pTUx2YXpzemg3cjh2NEVPeWtYbmctaFl3OXM4RnJscGlB?oc=5) ⭐️ 6.0/10

HackerNoon 发布的文章聚焦于通过用户模式执行，加强 Salesforce AI Agent 调用 Apex Actions 时的安全性。现有材料仅提供标题与简要摘要，无法核实具体实现方式、上线状态、适用范围或客户案例；对企业而言，该主题与需要让 Agent 调用 Apex 操作、同时关注权限边界的场景相关。

rss · GN 竞品 CRM EN · 12月23日 14:02

**「背景」** 这篇文章聚焦 Salesforce AI Agent 调用 Apex Actions 时的权限边界，讨论以用户模式执行作为安全控制方式。材料未提供具体实现细节、版本、上线状态或与既有方案的差异。

**「竞争启示」** 材料提示，Agent 调用企业业务操作时，执行模式与权限边界值得纳入安全设计；但缺少具体机制说明，无法进一步判断 Salesforce 的实现细节或治理效果。

**标签**: `#Salesforce`, `#Apex Actions`, `#AI Agent`, `#权限控制`, `#企业安全`

---

<a id="item-crm-vendors-2"></a>
### [Expedia Cruises 推出 AI CRM](https://news.google.com/rss/articles/CBMiowFBVV95cUxNYzROcmZKenJCbHJfMGh1amhvQy01amdvbWt4WWY1U3dZNGIwdjNScVlsNmlLdGR0SzNJd2xMUlFpa0NuRHltTTE3TGZWVk9lLWNNRzhaUzB1MTdKSVgyX1JZZ0cwZmNrYWxUelVhTEJ2SmZSUzdrUXVGU3d4Y0tuTkEwbGpWcTQ1dVltcDBVQ210dXpBb09QSTMwc1RDd0dfell3?oc=5) ⭐️ 6.0/10

Cruise Industry News 报道，Expedia Cruises 推出一款 AI 驱动的 CRM 方案。现有材料未披露产品名称、具体能力、部署范围、价格或客户成效，因此尚无法判断其适用场景与落地情况。

rss · GN AI CRM 与客服 EN · 12月23日 15:05

**「背景」** 该方案属于邮轮旅游业务中的客户关系管理应用。现有材料仅能确认 Expedia Cruises 推出了 AI 驱动的 CRM 方案，未披露其技术供应商、与既有系统的关系或此前的产品演进。

**标签**: `#AI CRM`, `#Expedia Cruises`, `#产品发布`, `#旅游与邮轮`

---

## 企业 AI 平台与运行时

<a id="item-ai-platform-1"></a>
### [HPE 用 AWS Quick 查询多云账单](https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/) ⭐️ 7.0/10

HPE 分享了其在 AWS Quick 上构建多云财务管理方案的做法：员工可用自然语言查询 AWS 及其他云服务商的账单与支出数据。平台管理 700 多个 Quick 数据集和 80 多个注册数据源，覆盖 1,500 多个账户；约 60% 的数据集使用 SPICE，约 40% 采用直接查询，并以 10 多个 Quick Topics 提供语义映射。该方案面向跨业务部门的 FinOps 场景，旨在让员工自助回答成本与使用情况问题；文中描述的是 HPE 已在内部运行的平台能力，未提供可复核的效率或准确率数据。

rss · AWS Machine Learning Blog · 12月23日 23:54

**「背景」** HPE 表示，早期方案服务于单一付款账户且仅覆盖 AWS；随着平台扩展到多家云服务商，不同账单架构、标签和数据交付安排增加了查询复杂度。此前用户往往需要提交工单，由 FinOps 团队协助查找数据，而现有仪表板也要求用户自行辨认筛选条件和对应页面。

**「平台启示」** 这套方案将多云数据整合、物化视图、主题语义映射和对话入口分层：物化视图用于性能与隔离，Quick Topics 承担自然语言语义映射，Quick 提供交互界面。对企业 AI 平台而言，这体现了以统一语义层连接异构账单数据、同时保留不同数据访问模式的设计思路；材料未说明其治理机制的具体实现细节。

**标签**: `#AWS Quick`, `#HPE`, `#多云管理`, `#FinOps`, `#语义层`

---

<a id="item-ai-platform-2"></a>
### [AWS Quick 智能体式 BI 迁移](https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/) ⭐️ 7.0/10

AWS 官方博客介绍 AWS Quick 内置的 BI 迁移技能，可通过 Quick chat 将 Tableau 或 Power BI 仪表板重建为 Quick Sight analysis：用户上传源文件、查看并批准迁移计划，系统随后生成分析并提供迁移报告。该流程每次迁移一个仪表板，要求先准备 Quick dataset；迁移技能读取源文件中的仪表板设计，不导入 Tableau extract 或 Power BI 数据模型中的数据，支持范围包括 Tableau 工作簿、Power BI 报表及打包的 Power BI 项目。迁移可处理图表、布局、计算字段、筛选器和参数，并将项目标记为已迁移、近似迁移或未迁移；完成后，用户还可在 Quick 中用自然语言提问并追查指标原因，适合希望集中管理既有 BI 仪表板并逐步迁移分析工作流的企业团队。

rss · AWS Machine Learning Blog · 12月23日 16:21

**「背景」** BI 仪表板迁移的关键不只是重建图表，也包括把指标定义接入目标平台的数据语义层。2026 年 11 月 11 日的 Horizon 日报曾报道 Databricks 可将 Unity Catalog 指标视图发布为 Power BI 语义模型，以集中定义 KPI 并供报表使用；此次 AWS Quick 的做法则是从 Tableau 或 Power BI 仪表板文件生成 Quick 分析，迁移侧重点不同。

**「平台启示」** 该流程把迁移拆成“源文件解析与字段检查—用户审批计划—生成分析—按计划校验并报告未完成项”，同时明确将设计迁移与数据准备分开，分析依赖预先选择的 Quick dataset。对企业 BI 产品设计而言，这种可审批、可核对迁移结果的交互方式，能让自动化重建过程中的近似项和缺失项显式呈现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.databricks.com/blog/unity-catalog-metric-views-now-power-bi-one-unified-governed-semantic-layer-all-your-reporting">2026-11-11 — Unity Catalog 指标接入 Power BI</a></li>

</ul>
</details>

**标签**: `#AWS Quick`, `#Agentic BI`, `#BI 迁移`, `#自然语言分析`, `#企业智能体平台`

---

## 本体、语义层与知识图谱

<a id="item-ontology-1"></a>
### [浩鲸科技通过本体能力评测](https://news.google.com/rss/articles/CBMiTEFVX3lxTFA5bm1iOHo0R0tlX2hjY1ZUV0Y1S2JYTGVDMkdrelNMZXBGWEd2Z0U0MWJMQ0RsTmE5YmFYT1c1dnkxc0p1aHF1bFRKUGg?oc=5) ⭐️ 7.0/10

飞象网报道称，浩鲸科技通过中国信通院本体能力评测，并参与本体、数据资产及 FDE 相关标准编制。现有材料未提供评测结果细节、标准内容或产品落地信息，因此尚不能判断具体能力范围；相关方向与企业本体建模、数据资产治理及企业级 AI 应用场景有关。

rss · GN 本体与知识图谱 中文 · 12月23日 08:36

**「背景」** 据此前报道，浩鲸科技曾获中国信通院对其大模型应用能力的认可，并参与人工智能、大数据、云计算等领域的多项标准编制；这为理解其此次参与本体、数据资产及 FDE 标准提供了企业背景，但不代表此前评测与本次本体能力评测相同。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://36kr.com/p/2309754929229056">双项荣誉！ 浩 鲸 科 技 AI 技 术大模型应用 能 力 获 中 国 信 通 院 认可-36氪</a></li>

</ul>
</details>

**标签**: `#本体能力评测`, `#中国信通院`, `#企业本体建模`, `#数据资产`, `#FDE标准`

---

## 企业知识资产与 Know-how

<a id="item-knowledge-1"></a>
### [Spring AI 一体化实践指南](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9nZEE0Yjh3OXNfRW9SUUo5OUJTc19ac3pwam56MnVDT2ZObW51amZVLUNNTHRCNERsanFjMmxfbWZtUFkzdjc4dmN2aTZjekZMZHg4bWFWcmdPVXlEZXJF?oc=5) ⭐️ 6.0/10

CSDN 发布了《Spring AI 1.0 到 2.0 实战：ChatClient、MCP 与 RAG 一站式整合指南》，主题是围绕 Spring AI 1.0 至 2.0，将 ChatClient、MCP 与 RAG 结合到企业 AI 应用中的实践。现有材料仅提供标题，无法确认具体版本差异、代码实现、可用范围、价格、客户案例或落地效果；该内容可作为企业知识库问答、检索增强应用与工具调用型 AI 应用的技术参考。

rss · GN 企业知识库 中文 · 12月23日 06:24

**「背景」** 现有材料仅提供文章标题，显示其聚焦 Spring AI 1.0 至 2.0，并将 ChatClient、MCP 与 RAG 纳入同一实践主题；未提供足以确认具体版本变化或实现细节的正文内容。

**「知识运营启示」** 从标题可见，该实践将模型交互入口、工具或协议接入与知识检索放在同一集成框架中，提示企业 AI 平台可以同时考虑对话编排、外部能力调用和知识库检索的组合设计；但材料不足以判断其具体架构或治理机制。

**标签**: `#Spring AI`, `#RAG`, `#MCP`, `#企业知识库`, `#AI 应用集成`

---

## Agent 协议与开发生态

<a id="item-protocols-1"></a>
### [Things 3.26 接入 MCP](https://news.google.com/rss/articles/CBMiSEFVX3lxTFBQdm9vdE5DNU15X3BWT185MjBNZTVOY0N3OFpoRFdJdGtnU3BjUTRXR0h4OUdGN0QtRjMzRWpXeDdqcWE5X2ZUWQ?oc=5) ⭐️ 6.0/10

品玩报道称，待办应用 Things 3.26 接入 MCP，支持 AI 助手管理任务清单。现有材料仅提供标题，未说明具体操作能力、接入方式、可用范围或定价，因此无法判断其能力边界和上线情况。

rss · GN Agent 协议 中文 · 12月23日 03:12

**「背景」** Things 官方支持资料显示，用户可通过 MCP 将 Things 连接到 ChatGPT、Claude 等 AI 应用，并可选择启用 Mac 本地 MCP 服务器或云端 MCP；官方博客称云端方式可通过移动端 AI 应用创建待办和项目，当前支持 ChatGPT、Claude 与 Grok。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://culturedcode.com/things/support/articles/8842121/">Using AI Apps with Things (Beta) - Things Support</a></li>
<li><a href="https://culturedcode.com/things/blog/">Things Blog - Cultured Code</a></li>

</ul>
</details>

**标签**: `#MCP`, `#Things`, `#任务管理`, `#AI 助手`

---

## AI 评测、治理与安全

<a id="item-governance-1"></a>
### [METR 审计 Anthropic 智能体](https://news.google.com/rss/articles/CBMickFVX3lxTE55ak5vUXRWUzJfTDdwRXlWUnhZMkVicEpnUFFsczF0eUhNUWxOTFZFcUhyamp0anJya29BLXFXcWRtZnR5SEVrV3VqdTh5aW83NlZ0bWRiTENCTWVGTUFESWM1eWIwNDdYc0ZRR3R6ZFpaUQ?oc=5) ⭐️ 7.0/10

Crypto Briefing 报道称，METR 审计了 Anthropic 的 AI 智能体，发现其运行表现混乱，但未发现严重安全风险。现有材料仅提供标题和简短摘要，未披露审计对象、方法、具体发现或可复核证据；因此，相关结论只能作为报道所述，尚不足以评估其对企业部署的适用性。

rss · GN 智能体治理与评测 EN · 12月23日 11:50

**「背景」** 现有材料仅提供标题和简要摘要，未说明 METR 的审计方法、评测对象范围或“严重安全风险”的判定标准，因此暂不能据此进一步比较审计结论或评估其适用范围。

**标签**: `#AI智能体评测`, `#安全审计`, `#Anthropic`, `#风险评估`

---

<a id="item-governance-2"></a>
### [DeepMind 提示注入防御的 2.2 倍结果](https://news.google.com/rss/articles/CBMijAFBVV95cUxPazBhVDItQUgwa3pMdGVZWHBzSHBiMF9ubjBsaU8tM0F1YnVOSW90bTZhY2RlcUV4VkFWdWRQa1Z6WHhjLVFSOVQtSURJTjR3ay1CRU9mX1pPcDAwR2Z5MVhfMmZfc3A3c290TkREWi1WSEVYU1hQNkVlaEI2SUNVbTJMeTA1ZFMtc2t5RA?oc=5) ⭐️ 7.0/10

NeoTeo 的文章标题称 DeepMind 在提示注入防御方面取得了“2.2 倍”结果，但现有材料只有标题，未说明该倍数的定义、评测方法、基准数据或适用范围，也无法确认它对应已上线能力还是实验结果。因此，目前不能据此判断其对企业智能体或 CRM+AI 场景的实际防护效果。

rss · GN AI 评测与提示注入 EN · 12月23日 19:15

**「背景」** 现有材料仅提供“DeepMind prompt injection defense: the 2.2× result”这一标题，未说明防御方法、评测基准、数据定义或该成果是否已发布。因此，暂无法判断“2.2×”代表安全效果、评测得分还是其他指标，也不能据此确认其实际落地能力。

**标签**: `#提示注入`, `#智能体安全`, `#安全评测`, `#DeepMind`, `#防御机制`

---

<a id="item-governance-3"></a>
### [OpenAI 暂停万级 Agent 实验](https://www.jiqizhixin.com/articles/2026-12-23-2) ⭐️ 7.0/10

机器之心报道称，OpenAI 在约 1 万个 Agent 协作取得数学研究突破后，暂停了相关大规模多智能体研究近六周；报道还称，9 月至 11 月期间模型输出曾被暂停 41 次。现有材料未说明暂停的具体原因、触发条件或复核机制，因此这些信息应视为报道披露，不能据此判断已形成可复用的安全标准。该事件与需要对多智能体协作、模型输出和高风险任务设置质量门禁的企业 AI 平台场景直接相关。

rss · 机器之心 · 12月23日 02:29

**「背景」** 这条消息涉及大规模多 Agent 协作研究实验，而不是已明确面向客户发布的产品或治理功能；现有材料未说明暂停的具体原因、触发规则或恢复条件，因此暂不能据此判断 OpenAI 已形成可复用的安全门禁机制。

**「治理启示」** 材料至少显示，大规模多智能体实验可以设置暂停研究或暂停模型输出的治理闸门，而不应只依赖任务结果评估。由于触发机制、责任归属和恢复条件尚未披露，企业在 CRM+AI 产品中仍需将这些要素单独建模和留痕，不能把此次报道直接当作现成方案。

**标签**: `#多智能体安全`, `#模型输出控制`, `#AI治理`, `#质量门禁`

---

## 行业 AI 落地

<a id="item-industry-1"></a>
### [物原科技发布 TensorAxiom](https://www.qbitai.com/2026/12/519067.html) ⭐️ 6.0/10

物原科技发布面向工业仿真的物理基础模型 TensorAxiom，并称其探索物理 AI 的新 Scaling 方向。厂商宣称，该模型在 12 个领域的 30 项仿真任务中达到工业级精度；现有材料未提供具体任务、评测数据、客户项目或第三方验证，因此尚不足以判断实际落地效果。该方向适用于需要开展物理过程仿真与工程分析的企业场景。

rss · 量子位 · 12月23日 10:32

**「背景」** TensorAxiom 被定位为面向工业仿真的物理基础模型，其路线强调通过 Scaling 覆盖不同领域和仿真任务，而非仅服务单一场景。当前材料仅给出覆盖 12 个领域、30 项任务并达到“工业级精度”的厂商表述，未披露技术架构、评测基准、客户项目或第三方验证。

**标签**: `#工业仿真`, `#物理基础模型`, `#工业AI`, `#物理AI`, `#模型评测`

---

## 分析师与研究

<a id="item-research-1"></a>
### [IDC 预测数据中心转向 Token 产出](https://news.google.com/rss/articles/CBMiTEFVX3lxTFBhZ20xZTBCbjVUTnl4Nm9PbWJmYzBOdEJtVUVLR1h4NUM0R1MwOHZjcktpbmVOeVlqWjhHTkFDX0NrbXZvbllNak5rSnU?oc=5) ⭐️ 6.0/10

IDC 发布面向 2027 年中国 AI 发展的十大预测，其中一项关注数据中心从单纯投入算力转向评估“Token 产出”效率。现有材料仅提供标题，未披露具体指标、预测数据、方法或厂商方案，因此不能据此确认相关能力、价格或落地范围。该视角可供企业规划 AI 基础设施、模型推理资源与成本核算时参考，但与 CRM 或智能体平台的直接关联仍待更多信息。

rss · GN 分析师 中文 · 12月23日 04:45

**「背景」** 标题将数据中心的关注点概括为从算力投入转向“Token 产出”，但现有材料仅提供标题，未说明相关指标口径、预测内容或支撑数据，因此无法进一步判断其具体含义与适用范围。

**「研究启示」** 材料提示企业 AI 平台的基础设施评估可能需要从算力规模扩展到 Token 产出效率，并将其纳入推理成本与资源规划指标。由于缺少 IDC 对“Token 产出”的定义和测量方法，当前只能将其视为待验证的评估方向，而非已确定的行业标准。

**标签**: `#IDC`, `#AI基础设施`, `#Token经济`, `#数据中心`, `#企业AI预测`

---