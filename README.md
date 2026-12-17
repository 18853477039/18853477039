# 纪守凯 · Ji Shoukai

**安全工程师 · 上海 / Security Engineer · Shanghai**

6 年基础安全建设 · 持续学习 · 正在探索 LLM / Agent / RAG 安全
6 years in security engineering · continuous learner · exploring LLM / Agent / RAG security

[中文](#zh) · [English](#en)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?logo=huggingface&logoColor=black)
![LLaMA-Factory](https://img.shields.io/badge/LLaMA--Factory-1F2937)
![vLLM](https://img.shields.io/badge/vLLM-1F2937)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?logo=apachekafka&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?logo=elasticsearch&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Milvus](https://img.shields.io/badge/Milvus-00A1EA)
![LeRobot](https://img.shields.io/badge/LeRobot-0B7285)

---

<a id="zh"></a>
## 中文

我是纪守凯，一名在上海的安全工程师，有 **6 年基础安全建设经验**。

我的工作围绕企业安全平台与安全运营展开：负责过**堡垒机**、**防火墙策略管理系统（ACL）**、**云安全中心（SOC）** 和 **车辆安全运营中心（VSOC）** 等系统的研发与建设，也参与资产治理、漏洞管理与工单闭环等安全运营流程的落地。

同时，我持续自学大模型原理与全栈技术（Agent、RAG、MCP、Function Calling、微调与蒸馏、量化与部署），并习惯用代码把每一环跑通。现在，我在 **LLM 安全** 方向探索，尤其关注 **Agent 安全** 与 **RAG 安全** —— 把 6 年沉淀的权限、策略、审计与网关经验，带进大模型与 Agent 系统。

### 🛡️ 技术栈

**基础安全建设（6 年）**
- 安全平台 / 工具：堡垒机与运维审计、ACL / 防火墙策略管理、云安全中心（SOC）、车辆安全运营中心（VSOC）、资产治理、漏洞扫描管理
- 安全运营流程：资产与漏洞全生命周期治理、工单 / SOP 闭环、权限审批与审计、供应链安全（SCA）
- 工程能力：Python（Django / DRF / Flask / FastAPI / Celery / APScheduler）、Vue 2 全栈、Go、MySQL / Redis / Kafka / Elasticsearch / MongoDB / Milvus、Docker / Kubernetes / Linux / CI

**AI / LLM 工程（自学 + 动手实践）**
- 应用链路：Agent、RAG、MCP、Function Calling、意图识别 / 拒识、多轮 Query Rewrite
- 理论与微调：大模型基本原理、BERT 微调（意图 / 拒识分类）、Rerank 微调与蒸馏（bge-reranker-v2-m3 ← Qwen3-Reranker-4B）、LoRA / QLoRA SFT、AWQ INT4 量化
- 工具框架：PyTorch、Hugging Face、LLaMA-Factory、vLLM、Milvus
- 自学的深度：足以在安全团队里独立构建、评测并加固 LLM / RAG / Agent 系统

**语音交互 & 机器人（阶段性探索）**
- 语音交互：Go WebSocket 实时 ASR 代理网关（火山引擎 ASR V3 协议）、意图识别
- 机器人 / 具身智能：LeRobot、SO-101 遥操作与数采 demo、MuJoCo / Isaac Sim 仿真、ROS 2 基础

### 🔭 正在探索：LLM 安全

- **Agent 安全**：提示注入（直接 / 间接）、工具调用与 MCP 权限控制、工具投毒 / rug pull、沙箱隔离、高危操作确认、运行时行为审计
- **RAG 安全**：知识库 ACL 与权限感知检索、向量库隔离、知识库 / 记忆投毒、引用与溯源可信性
- **运行时防护与评测**：输入输出护栏、异常行为检测、红队评测与攻击场景库
- **正在学习**：OWASP LLM Top 10、OWASP Agentic AI、MITRE ATLAS 等威胁模型与最佳实践

### 🧭 经历

| 时间 | 公司 | 职位 | 方向 |
|---|---|---|---|
| 2020.01 – 2023.07 | 北京奇艺世纪（爱奇艺） | 云安全开发工程师 | 堡垒机 · 云安全中心 · ACL 管控 |
| 2023.07 – 2025.12 | 小米汽车 | 安全开发工程师 | CSOC · VSOC · 资产治理 · 漏洞扫描 |
| 2026.07 – 2026.09 | 魔法原子机器人 | 云端开发工程师 | 语音交互 ASR 代理网关 |

### 📦 代表项目

**企业级安全平台（生产项目，源码不公开）**
- **堡垒机 Fortress（爱奇艺）** — 运维审计堡垒机：SSH / SFTP / RDP 会话代理与终端仿真（Paramiko / Pyte / Guacamole）、命令审计与行为规则引擎、会话录像转码归档、LDAP / MOTP 双因子、资产账号申请 / 审批 / 授权（RBAC）、公钥审计、Kafka + Elasticsearch 审计日志链路
- **ACL 管控服务（爱奇艺）** — 防火墙策略全生命周期管理：acl_web / acl_controller / acl_control_node 三层架构，适配 Juniper / Fortinet / Hillstone / FireMon；工单驱动的策略生成、重复 / 包含有效性审计、域名解析监控、命中统计与过期回收
- **云安全中心 Kidd Admin（爱奇艺）** — Django + DRF + Vue 全站，覆盖漏洞、威胁、基线、SOC / SOP、SDL、SCA 供应链、容器安全、RASP、攻击溯源等 27 个业务模块；拆分为 5 个微服务（APScheduler 计算、Kafka→MySQL 入库、通知、SCA / 证书提单、ES + MongoDB 溯源调度）
- **小米 CSOC / VSOC** — 云端安全运营中心与车端安全运营：多源资产采集与治理（TDP / ARL / CMDB / SkyEye + nmap 主动发现）、Tenable Nessus 漏洞扫描管理平台（Django + DRF + Celery）
- **语音 ASR 代理网关 sam-proxy（魔法原子）** — Go + gorilla/websocket；火山引擎 ASR V3 二进制协议、上游连接池、五态会话状态机、指数退避重连、断线音频缓存重放、优雅停机

**个人 LLM 实践（私有仓库，可交流）**
- **nlu_agent** — 多服务对话与 MCP 工具编排：Flask + SocketIO 入口、FastAPI 意图 / 拒识推理服务、Redis 会话状态、多轮 Query Rewrite、Function Calling 槽位抽取、MCP Client 对接音乐 / 导航 MCP Server
- **MiRAG** — 小米 SU7 用户手册 RAG：BM25 + Milvus（BGE-M3 dense / sparse）+ RRF 混合召回、父子块与页码引用、bge-reranker-v2-m3 微调（Qwen3-Reranker-4B 蒸馏）、Qwen3-8B LoRA SFT → AWQ INT4 → vLLM、FactStore 事实召回与评测

**公开仓库**

| 项目 | 说明 |
|---|---|
| [TCM-NER](https://github.com/18853477039/TCM-NER) | Qwen2.5-7B LoRA / QLoRA 微调 · 中医命名实体识别（~6k 句，实体级 F1） |
| [anti_fraud_sft](https://github.com/18853477039/anti_fraud_sft) | 反经济诈骗文本分类微调：数据构建、LoRA / QLoRA、LLaMA-Factory、量化与评测 |
| [vllm-practice](https://github.com/18853477039/vllm-practice) | Qwen2-7B 的 vLLM 推理基准：AWQ INT4、INT8 KV Cache、单卡 / 双卡 |
| [MengziGenQA](https://github.com/18853477039/MengziGenQA) | Mengzi-T5 微调 DuReaderQG 生成式问答 + BLEU 评测 |
| [Efficiently-Serving-LLMs](https://github.com/18853477039/Efficiently-Serving-LLMs) | LLM 推理服务学习笔记（batching、量化、LoRA、Multi-LoRA） |

**机器人 / 具身智能（探索）**
- [so101-teleop-sim2real](https://github.com/18853477039/so101-teleop-sim2real) — SO-101 遥操作与 Isaac Lab 中 GR00T N1.7 策略评测（100 局，44.0% 成功率）
- [embodied-data-infra](https://github.com/18853477039/embodied-data-infra) — LeRobot 机械臂数据集端到端管线：采集 → 清洗 → 转换 → 训练
- [ros2-humble-tutorials](https://github.com/18853477039/ros2-humble-tutorials) — ROS 2 Humble 教程实践

### 🎯 求职方向

- **目标岗位**：AI / LLM 安全工程师 —— Agent 安全、RAG 安全、大模型安全网关与平台
- **备选方向**：基础安全开发 / 安全平台研发
- **城市**：上海
- **状态**：正在找工作，欢迎联系

### 📫 联系我

- Email: jishoukai@163.com
- GitHub: [@18853477039](https://github.com/18853477039)

[↑ English](#en)

---

<a id="en"></a>
## English

I'm Ji Shoukai, a security engineer based in Shanghai with **6 years of experience in foundational security engineering**.

I've built and operated enterprise security platforms and tools — **bastion host** (privileged access auditing), **firewall policy management (ACL)**, **cloud security center (SOC)**, and **vehicle security operations center (VSOC)** — along with asset governance, vulnerability management, and ticket-driven security operations.

Alongside that, I've been self-teaching the LLM stack end to end (Agent, RAG, MCP, Function Calling, fine-tuning & distillation, quantization & serving) and building every piece in code. Now I'm exploring **LLM security** — especially **Agent security** and **RAG security** — bringing six years of permissions, policy, audit, and gateway engineering into LLM and Agent systems.

### 🛡️ Tech stack

**Foundational security (6 years)**
- Security platforms & tools: bastion host / privileged access auditing, ACL / firewall policy management, cloud security center (SOC), vehicle SOC (VSOC), asset governance, vulnerability scanning management
- Security operations: asset & vulnerability lifecycle governance, ticket / SOP closed loops, access approval & audit, supply chain security (SCA)
- Engineering: Python (Django / DRF / Flask / FastAPI / Celery / APScheduler), Vue 2 full stack, Go, MySQL / Redis / Kafka / Elasticsearch / MongoDB / Milvus, Docker / Kubernetes / Linux / CI

**AI / LLM engineering (self-taught, hands-on)**
- Application stack: Agent, RAG, MCP, Function Calling, intent recognition / rejection, multi-turn query rewrite
- Theory & fine-tuning: LLM fundamentals, BERT fine-tuning (intent / rejection classification), reranker fine-tuning & distillation (bge-reranker-v2-m3 ← Qwen3-Reranker-4B), LoRA / QLoRA SFT, AWQ INT4 quantization
- Tooling: PyTorch, Hugging Face, LLaMA-Factory, vLLM, Milvus
- Depth: enough to build, evaluate, and harden LLM / RAG / Agent systems inside a security team

**Voice interaction & robotics (exploratory)**
- Voice: Go WebSocket real-time ASR proxy gateway (Volcengine ASR V3 protocol), intent recognition
- Robotics / embodied AI: LeRobot, SO-101 teleoperation & data collection demo, MuJoCo / Isaac Sim, ROS 2 basics

### 🔭 Currently exploring: LLM security

- **Agent security**: prompt injection (direct / indirect), tool-calling and MCP permission control, tool poisoning / rug pull, sandbox isolation, human confirmation for high-risk actions, runtime behavior audit
- **RAG security**: knowledge-base ACL and permission-aware retrieval, vector store isolation, knowledge / memory poisoning, trustworthy citation and provenance
- **Runtime defense & evaluation**: input/output guardrails, anomaly detection, red teaming and attack scenario libraries
- **Studying**: OWASP LLM Top 10, OWASP Agentic AI, MITRE ATLAS and other threat models and best practices

### 🧭 Experience

| Period | Company | Role | Focus |
|---|---|---|---|
| 2020.01 – 2023.07 | iQIYI (Beijing Qiyi Century) | Cloud Security Engineer | Bastion host · Cloud security center · ACL control |
| 2023.07 – 2025.12 | Xiaomi EV | Security Engineer | CSOC · VSOC · Asset governance · Vulnerability scanning |
| 2026.07 – 2026.09 | MagicLab | Cloud Engineer | Voice interaction ASR proxy gateway |

### 📦 Selected projects

**Enterprise security platforms (production, source not public)**
- **Bastion host Fortress (iQIYI)** — privileged access audit: SSH / SFTP / RDP session proxy and terminal emulation (Paramiko / Pyte / Guacamole), command audit and behavior rule engine, session recording transcoding, LDAP / MOTP two-factor auth, account request / approval / authorization (RBAC), public-key audit, Kafka + Elasticsearch audit log pipeline
- **ACL control service (iQIYI)** — firewall policy lifecycle management: three-tier acl_web / acl_controller / acl_control_node architecture supporting Juniper / Fortinet / Hillstone / FireMon; ticket-driven policy generation, duplicate / containment audit, domain resolution monitoring, hit counts, expired-rule recycling
- **Cloud security center Kidd Admin (iQIYI)** — Django + DRF + Vue; 27 modules covering vulnerability, threat, baseline, SOC / SOP, SDL, SCA supply chain, container security, RASP, attack tracing; split into 5 microservices (APScheduler jobs, Kafka→MySQL ingestion, notification, SCA / certificate tickets, ES + MongoDB attack tracing)
- **Xiaomi CSOC / VSOC** — cloud SOC and vehicle SOC: multi-source asset collection and governance (TDP / ARL / CMDB / SkyEye + nmap discovery), Tenable Nessus vulnerability scanning management platform (Django + DRF + Celery)
- **Voice ASR proxy gateway sam-proxy (MagicLab)** — Go + gorilla/websocket; Volcengine ASR V3 binary protocol, upstream connection pool, five-state session FSM, exponential-backoff reconnect, buffered audio replay on disconnect, graceful shutdown

**Personal LLM projects (private repos, available on request)**
- **nlu_agent** — multi-service dialogue and MCP tool orchestration: Flask + SocketIO entry, FastAPI intent / rejection inference services, Redis session state, multi-turn query rewrite, Function Calling slot extraction, MCP Client connecting to music / navigation MCP servers
- **MiRAG** — Xiaomi SU7 manual RAG: BM25 + Milvus (BGE-M3 dense / sparse) + RRF hybrid retrieval, parent-child chunks with page citations, bge-reranker-v2-m3 fine-tuning (distilled from Qwen3-Reranker-4B), Qwen3-8B LoRA SFT → AWQ INT4 → vLLM, FactStore fact recall and evaluation

**Public repos**

| Project | Description |
|---|---|
| [TCM-NER](https://github.com/18853477039/TCM-NER) | LoRA / QLoRA fine-tuning of Qwen2.5-7B for Traditional Chinese Medicine NER (~6k sentences, entity-level F1) |
| [anti_fraud_sft](https://github.com/18853477039/anti_fraud_sft) | Anti-fraud text classification fine-tuning: dataset construction, LoRA / QLoRA, LLaMA-Factory, quantization and evaluation |
| [vllm-practice](https://github.com/18853477039/vllm-practice) | vLLM inference benchmarks on Qwen2-7B: AWQ INT4, INT8 KV cache, single vs dual GPU |
| [MengziGenQA](https://github.com/18853477039/MengziGenQA) | Generative QA by fine-tuning Mengzi-T5 on DuReaderQG, with BLEU evaluation |
| [Efficiently-Serving-LLMs](https://github.com/18853477039/Efficiently-Serving-LLMs) | Study notes on LLM serving: batching, quantization, LoRA, Multi-LoRA |

**Robotics / embodied AI (exploratory)**
- [so101-teleop-sim2real](https://github.com/18853477039/so101-teleop-sim2real) — SO-101 teleoperation and GR00T N1.7 policy evaluation in Isaac Lab (44.0% success over 100 episodes)
- [embodied-data-infra](https://github.com/18853477039/embodied-data-infra) — end-to-end LeRobot dataset pipeline: collect → clean → convert → train
- [ros2-humble-tutorials](https://github.com/18853477039/ros2-humble-tutorials) — Hands-on ROS 2 Humble tutorials

### 🎯 Looking for

- **Target roles**: AI / LLM Security Engineer — Agent security, RAG security, LLM security gateway & platform
- **Also open to**: Foundational security engineering / security platform development
- **Location**: Shanghai
- **Status**: Actively looking — feel free to reach out

### 📫 Contact

- Email: jishoukai@163.com
- GitHub: [@18853477039](https://github.com/18853477039)

[↑ 中文](#zh)
