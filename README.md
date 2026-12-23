# EchoMind Agent Runtime

面向企业软件客服场景的 **Multi-Agent 智能客服编排运行时**（Python / FastAPI）。系统将大语言模型封装为具备细粒度意图路由、主辅 Agent 并行协作、意图门控 RAG 工具链、标准 MCP 协议扩展、三层会话记忆、动态 Skills 热加载、在线监控降权与 LLM-as-Judge 自动化评测闭环的工程化后端服务。

## 核心特性

| 模块 | 实现要点 |
| --- | --- |
| **高可靠入口** | FastAPI `/chat` 主链路集成会话级并发锁（防多轮乱序）与重复请求幂等回执，保障请求一致性。 |
| **三路融合意图识别** | 融合 LLM Few-shot（默认 0.7）、向量相似度（0.2，支持远端 Embedding 与本地字符 n-gram 兜底）与规则 Pattern（0.1），输出 `intent`（19 类）、`intent_group`、4 级紧急度、结构化实体及低置信度澄清分支。 |
| **主辅多 Agent 编排** | 自研中心编排器 `AgentOrchestrator`，隔离 `General / Technical / Billing / Escalation` 四类角色规范与工具白名单；复合跨领域问题支持主辅并行执行、结果合成与无副作用安全回退。 |
| **RAG 工具链与 MCP 治理** | 共享 ChromaDB 知识库（约 500 字按句子边界切片），支持意图门控、Query Rewrite、多子查询并行召回、去重与 LLM Rerank（Top-3 注入）；基于官方 `mcp` Python SDK 接入/暴露标准 MCP 服务，工具层统一实现参数校验、300s TTL 缓存、30s 超时、熔断器与 Fallback 降级。 |
| **三层会话记忆** | Redis 管理当前会话工作记忆（24h TTL）与结构化状态；满 15 条消息后后台异步压缩摘要并保留近 5 条原文，历史摘要与用户画像持久化至 ChromaDB，同步向量库访问放入线程池减少主链路阻塞。 |
| **动态 Skills 热加载** | 将客服话术、技术排障 SOP、账单退款风控边界抽离为 Markdown 文件，按 Agent 类型与关键词动态注入 System Prompt（受注入长度上限控制），支持 `POST /skills/reload` 运行时热更新。 |
| **可观测与评测闭环** | 采集 Agent/工具成功率与延迟并暴露 Prometheus 指标，通过 `monitor_penalty` 动态降低异常 Agent 路由评分；端到端评测先做确定性检查（路由/工具/实体），再结合 LLM-as-Judge 四维评分（通过阈值 0.75）与 5% 回归检测验证迭代质量。 |

## 请求处理链路

```text
用户 / 客户端请求
       │
       ▼
POST /chat：鉴权 + 会话级并发锁 + 重复请求幂等回执检查
       │
       ▼
读取分层记忆：Redis 近期消息 / 摘要 / 结构化状态 + ChromaDB 情景记忆 / 用户画像
       │
       ▼
三路融合意图识别：LLM Few-shot + 向量相似度 + Pattern 规则
       │
       ▼
AgentOrchestrator 路由决策
  ├── 意图模糊 / 低置信度 ──────────────► 返回澄清回复
  ├── 高紧急 / 明确转人工 ──────────────► EscalationAgent（生成交接摘要）
  ├── 单领域请求 ──────────────────────► General / Technical / Billing（失败可安全回退）
  └── 跨领域复合请求 ──────────────────► 主辅 Agent 并行执行 + 结果合成
       │
       │  执行期间按需调用（工具白名单 + 超时 / 缓存 / 熔断 / Fallback）：
       │  共享 RAG 检索工具 / 领域工具 / 标准 MCP 外部工具
       ▼
记录路由结果与工具调用轨迹（request_id）
       │
       ▼
Redis 事务写入用户消息、助手回复、会话状态与请求回执
       │
       ├──► 返回 ChatResponse
       └──► 后台异步队列：记忆压缩摘要与用户画像更新
```

## 项目结构

```text
echomind-agent-runtime/
├── api/                 # FastAPI 路由与请求入口（/chat, /knowledge, /skills, /eval, /monitor, /metrics）
├── agents/              # AgentOrchestrator 编排器、四类角色 Agent 与领域工具白名单
├── core/                # 三路意图识别、并发锁、会话状态、动态 Skills 加载与脱敏工具
├── tooling/             # ChromaDB 知识库、工具治理（缓存/超时/熔断/重排）与标准 MCP Client/Server
├── memory/              # Redis 工作记忆 + ChromaDB 情景记忆与用户画像分层管理
├── skills/              # 可热加载的业务 SOP 与风控规范文件
├── monitor/             # 在线性能监控、Prometheus 指标与路由降权逻辑
├── evaluation/          # 意图评测、端到端 LLM-as-Judge 四维评测与基线回归检测
├── config/              # 配置加载与运行参数
├── scripts/             # 辅助脚本
├── tests/               # Pytest 测试套件（覆盖编排、并发、MCP、知识库、评测与回归）
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── requirements-dev.txt
```

## 快速启动

### 方式一：Docker Compose（推荐）

```bash
cp .env.example .env
# 在 .env 中填入你的 LLM API 配置（支持 Anthropic 或 DeepSeek 等兼容接口）

docker compose up -d --build
```

启动后可访问：
- API 文档：`http://localhost:8000/docs`
- 监控指标：`http://localhost:8000/metrics`

### 方式二：本地运行

> 需先准备 Python 3.10+ 与可用的 Redis 实例。

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
# 编辑 .env 配置 LLM API Key 与 REDIS_URL

uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
```

## 运行测试

```bash
pip install -r requirements-dev.txt
pytest -q
```

测试套件涵盖意图识别、Agent 编排与并行协作、会话并发锁与原子写入、标准 MCP 协议交互、工具治理及评测回归验证。

## 说明

- 当前账单工具实现核验字段检查与金额差值计算，人工升级生成交接摘要；实际订单查询、退款执行与工单创建需对接业务方系统。
- 意图识别的向量分支预留远端 Embedding 接口，未配置远端服务时自动退化为本地字符 n-gram 相似度兜底，建议在生产环境接入专用中文 Embedding 模型。
