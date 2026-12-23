---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 21 条内容中筛选出 6 条重要资讯。

---

**企业 AI 平台与运行时**
1. [Zuora 以生产轨迹优化 Agent](#item-ai-platform-1) ⭐️ 8.0/10
2. [Nice One 升级阿拉伯语商品搜索](#item-ai-platform-2) ⭐️ 7.0/10

**AI 评测、治理与安全**
1. [无问芯穹通过 Token 服务安全评测](#item-governance-1) ⭐️ 6.0/10

**行业 AI 落地**
1. [东阳光推出灵巧操作数据方案](#item-industry-1) ⭐️ 6.0/10
2. [厘清智能发布 Litchi World 白皮书](#item-industry-2) ⭐️ 6.0/10
3. [ChatGPT 金融服务版更新](#item-industry-3) ⭐️ 6.0/10

---

## 企业 AI 平台与运行时

<a id="item-ai-platform-1"></a>
### [Zuora 以生产轨迹优化 Agent](https://aws.amazon.com/blogs/machine-learning/zuora-closes-the-agent-optimization-loop-turning-production-traces-for-agentic-rl-with-amazon-bedrock-agentcore-and-amazon-sagemaker-ai/) ⭐️ 8.0/10

AWS 介绍，Zuora 将生产环境中的 Agent 轨迹转为可回放的模拟环境，并结合 Amazon Bedrock AgentCore 的优化建议调整系统提示词，再通过 Amazon SageMaker AI 对开源权重模型 Qwen3.6-27B 进行多轮强化学习微调。该 CRE 故障排查 Agent 每次会话约 6–9 轮、调用工具 20–30 次，每天处理 80–100 个告警；在 Zuora 测试中，P2 召回率从基线模型的 45.3%升至离线评估的 95.7%，在线生产评估从 45.3%升至 93.3%，这些数字为 AWS 文章所述结果。Zuora 称数据保留在其 AWS 数据边界内，未提供给模型提供方，也未用于训练基础模型；该方案面向需要通过多轮工具调用分析生产遥测、且希望定制开源模型的企业运维场景。

rss · AWS Machine Learning Blog · 12月22日 23:26

**「背景」** Horizon 12 月 9 日的日报介绍过 AgentCore Runtime 上的 Strands Box 与 Dogwood 策略，重点是分层、策略治理的 Agent 隔离；本篇案例则聚焦于生产轨迹的可观测与回放，并将其用于 Agent 优化。

**「平台启示」** 案例呈现了可复用的优化链路：先以生产轨迹构建静态、可回放的环境，再用可观测轨迹改进提示词，最后进行多轮强化学习；提示词优化与模型训练因此成为分阶段手段，而不是单一依赖微调。对于 CRM 等工具调用型 Agent，生产轨迹回放也可为离线评估和迭代提供基础，但本文结果仅针对 Zuora 的遥测故障排查任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/">2026-12-09 — Deploy AI agents with layered, policy-governed isolation using Strands Box on Amazon Bedrock AgentCore runtime</a></li>

</ul>
</details>

**标签**: `#Amazon Bedrock AgentCore`, `#Agent 运行时与优化`, `#生产轨迹与可观测性`, `#Agentic RL`, `#SageMaker AI`

---

<a id="item-ai-platform-2"></a>
### [Nice One 升级阿拉伯语商品搜索](https://aws.amazon.com/blogs/machine-learning/from-keywords-to-intent-how-nice-one-built-ai-powered-arabic-product-search-on-amazon-bedrock/) ⭐️ 7.0/10

AWS 介绍，沙特美妆个护电商 Nice One 使用 Amazon Bedrock 与 Amazon OpenSearch Service，将传统关键词搜索升级为理解用户意图的语义搜索。架构中，Claude Haiku 负责改写查询、处理阿拉伯语表达和拼写变体；Titan Text Embeddings V2 生成向量，OpenSearch 执行关键词与向量混合检索，Cohere Rerank 再排序，结果还结合相关性、库存和评分。AWS 称该托管服务方案可支撑每天超过一百万次搜索；Nice One 拥有超过 20,000 件商品、每天服务超过一百万访客。该方案适用于需要处理口语化、多方言查询并在大规模商品目录中改善检索的电商场景；材料未提供效果对比或成本数据。

rss · AWS Machine Learning Blog · 12月22日 23:03

**「背景」** Nice One 自 2017 年起基于 AWS 构建平台，并使用 Amazon SageMaker、Amazon Personalize 和 Amazon OpenSearch Service 等服务。此次方案把 Bedrock 用于查询理解与改写，再由 OpenSearch 承担混合检索，针对阿拉伯语方言、俚语和常见拼写错误造成的关键词匹配困难。

**「平台启示」** 该案例展示了将查询理解、混合检索、结果重排和库存等业务信号排序分层处理的设计，生成式模型并未替代搜索引擎，而是增强查询后交由检索层执行。对于企业搜索产品，这种分工可作为组合托管模型与检索服务的参考；材料没有披露其效果提升幅度。

**标签**: `#Amazon Bedrock`, `#企业AI平台`, `#语义搜索`, `#阿拉伯语AI`, `#客户落地`

---

## AI 评测、治理与安全

<a id="item-governance-1"></a>
### [无问芯穹通过 Token 服务安全评测](https://www.jiqizhixin.com/articles/2026-12-22-3) ⭐️ 6.0/10

2026 年 12 月 21 日，中国信通院在可信人工智能专题报告会上发布“可信 AI”安全治理系列评测结果，无问芯穹大模型服务平台通过「词元（Token）服务安全可信专项评测」。现有材料未披露评测指标、方法或具体结果细节；该信息可供关注大模型服务安全治理与评测的企业参考。

rss · 机器之心 · 12月22日 02:49

**「背景」** 中国信通院此前发布的相关信息涉及国内词元服务规模与吞吐量，但公开摘要未提供样本范围、测试配置或评测方法，因而不能据此直接比较服务商能力。此次材料只说明无问芯穹大模型服务平台通过了词元服务安全可信专项评测，未披露具体指标和评测方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.google.com/rss/articles/CBMiZkFVX3lxTE5heG84YThvS3FBVm0zdG5SQlRTY2ZkU0RBSkJxMzVScnI0aW1LaDJpWlpPTV9rY0VqbkVTSlN3WloydEpxeHhNYjlvY1BQekc2U1ljSTRHS0NXc1lJUWpnRzk1NlBPdw?oc=5">2026-10-26 — 信通院称 Token 日耗约 500 万亿</a></li>
<li><a href="https://news.google.com/rss/articles/CBMiTEFVX3lxTFBsSU5LTTExM0JQYUxGTW0tRWhlanJfZHZ3T0I3SWRpYnBHaVl0WkdyTDhSXzNBWUNwRi1RaEd2ZW5xWm5jTTQ4M0dYM1Y?oc=5">2026-10-25 — 信通院：国内词元吞吐量翻倍</a></li>

</ul>
</details>

**标签**: `#中国信通院`, `#可信AI`, `#Token服务安全`, `#AI评测`, `#治理与合规`

---

## 行业 AI 落地

<a id="item-industry-1"></a>
### [东阳光推出灵巧操作数据方案](https://www.qbitai.com/2026/12/518786.html) ⭐️ 6.0/10

东阳光未来实验室推出面向灵巧操作的标准化数据方案，被称为“超清教材”。据来源标题，方案不使用数据手套，而是通过 8 台相机采集裸手操作数据，规模可达千万帧、采样频率为 400Hz；材料未提供具体客户、落地场景或训练效果验证。对需要采集人类操作数据、用于灵巧操作机器人训练的企业研发团队，这一方案提供了可参考的数据采集方向。

rss · 量子位 · 12月22日 06:31

**「背景」** 具身智能数据方案中，Any2Act 曾尝试把异构数据转为视频提示，连接通用大模型的理解与规划能力和具身策略的高频执行；这与本条报道所述的灵巧操作数据采集方向相关，但两者具体技术关系未见材料说明。

**「行业启示」** 材料体现的设计重点是以多相机视觉采集替代数据手套，并以标准化数据方案组织灵巧操作数据。企业评估类似方案时，可重点核实采集数据的标注、格式和训练适配方式；现有材料未说明这些细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jiqizhixin.com/articles/2026-11-29-3">2026-11-30 — Any2Act 将异构数据转为视频提示</a></li>

</ul>
</details>

**标签**: `#灵巧操作`, `#机器人数据采集`, `#具身智能`, `#电子制造`, `#标准化数据`

---

<a id="item-industry-2"></a>
### [厘清智能发布 Litchi World 白皮书](https://www.jiqizhixin.com/articles/2026-12-22-14) ⭐️ 6.0/10

12 月 22 日，Physical AI 基础设施平台公司厘清智能发布 Litchi World 白皮书，介绍一套面向机器人训练与评估的多尺度物理仿真平台。材料称，平台由编程智能体参与构建训练环境、扩展物理机制，并以人的观察与反馈确定建模方向，再通过真实测量进行校准；白皮书介绍的是平台方案，材料未提供客户落地、效果数据或更完整的技术细节。该方向适用于需要构建和评估机器人训练环境的企业研发场景。

rss · 机器之心 · 12月22日 12:20

**「背景」** Physical AI 的机器人训练与评估依赖仿真环境；本条材料提到，Litchi World 通过编程智能体参与环境构建和物理机制扩展，并结合人的观察反馈与真实测量校准。现有历史日报中没有与该平台直接相关的前序版本或事件，因此不补充外部背景。

**「行业启示」** Litchi World 将编程智能体参与环境构建、人工反馈确定建模方向和真实测量校准结合起来，体现了仿真平台可把自动化扩展与人工建模判断、现实数据校准纳入同一流程；材料尚未披露具体实现和效果，暂不能判断其性能表现。

**标签**: `#Physical AI`, `#机器人训练与评估`, `#物理仿真`, `#编程智能体`, `#AI基础设施`

---

<a id="item-industry-3"></a>
### [ChatGPT 金融服务版更新](https://openai.com/index/chatgpt-financial-services-updates) ⭐️ 6.0/10

OpenAI 介绍搭载 GPT-6.3 Astra 的新版 ChatGPT for Financial Services，称其增强了金融推理和金融搜索，并加入公司筛选工具、扩展金融数据。材料没有说明这些能力的上线范围、价格、客户或效果数据；从所列功能看，产品面向金融机构的研究、搜索与公司初筛等场景，但具体适用边界尚未披露。

rss · OpenAI News · 12月22日 19:00

**「背景」** OpenAI 此前已推进 ChatGPT 与企业业务系统的连接。Horizon 12 月 3 日的日报介绍了 ChatGPTforce：计划通过 Salesforce 的 MCP 服务器，让员工在既有权限、审批和工作流约束下查询客户信息并执行相关操作；本次材料则聚焦金融服务场景的推理、搜索、公司筛选和金融数据能力，未说明与上述集成的关系或具体架构。

**「行业启示」** 这次更新把金融推理、搜索、公司筛选和数据扩展并列为产品能力，显示金融场景产品设计同时涉及模型能力、检索与筛选工具及数据供给；材料未披露其实现方式或治理机制，暂不能判断具体架构。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.salesforce.com/news/linked-content/chatgptforce-the-ai-you-love-the-crm-you-trust/">2026-12-03 — ChatGPTforce 扩展 CRM 入口</a></li>

</ul>
</details>

**标签**: `#金融服务AI`, `#企业级ChatGPT`, `#金融搜索`, `#公司筛选`, `#行业智能体`

---