# 临床审阅 Agent — 设计文档

[English](AGENT_DESIGN.md) | **简体中文**

状态：提案 · 负责人：Lei Hengbo · 原文最后更新：2026-10-17 · 实施进度：[AGENT_ROADMAP.md](AGENT_ROADMAP.md)

> 本文是英文设计文档的中文译本，保留原提案的结构、技术标识符和设计目标。部分方案已在实施中调整；当前进度及偏离原设计的决策以[路线图](AGENT_ROADMAP.md)为准，当前架构另见[架构说明](ARCHITECTURE.md)。文中的性能指标、评测门槛和里程碑均为设计目标，不代表已验证的结果。

## 1. 概述

Provenance Care Note 已具备临床 AI 系统中复杂但不可缺少的基础能力：基于角色的访问控制、按诊所隔离的行级安全、精确的溯源指针、审阅状态、修订历史、审计事件，以及受保护健康信息（PHI）的脱敏边界。在本提案提出时，系统唯一的模型集成是单次摘要调用（`OpenAIClinicalGateway.summarize`），生成一条状态为 `ai_suggested` 的时间线记录。

本设计新增**临床审阅 Agent**：一个通过多步骤和工具调用，为临床医生准备患者审阅材料的 Agent。它通过受访问范围约束的工具读取时间线，起草结构化摘要，为每条陈述引用精确的来源片段，提出候选重点事项，校验自己的引用，然后**暂停，等待人工审阅**。未经临床医生明确操作，Agent 写出的任何内容都不能成为医生已确认或面向患者的内容；每一步都要接受追踪、预算约束和评测。

目标是展示能够适用于高风险、受监管领域的 Agent 工程实践，而非仅提供聊天演示。

## 2. 目标与非目标

**目标**

1. 临床医生可以为患者发起“生成审阅”（Prepare review），在约 30 秒内收到包含逐条陈述引用和候选重点事项的草稿，并在生成过程中流式展示。
2. 每条陈述的引用都能解析到真实且有权访问的来源片段，否则标记为“未获支持”。
3. 临床医生可以接受、修改或拒绝每条陈述和重点事项；这些决定复用现有的审阅状态、修订机制和审计链路。
4. 版本化评测套件报告引用有效率、关键发现召回率、无依据陈述率和提示注入抵抗能力，并在持续集成（CI）中运行。
5. 每次运行都具备端到端可观测性：步骤、工具调用、token 用量、延迟和费用。
6. 公开演示使用合成数据，并提供不需要 API key 的离线模式。

**非目标**

- 诊断、治疗建议或用药剂量建议。
- 自动写入已确认内容或面向患者的内容。
- 使用真实患者数据、集成电子健康记录（EHR），或取得医疗器械认证。
- 围绕病历提供通用聊天助手。

## 3. 现有基础能力

| 能力 | 所在位置 | Agent 如何使用 |
| --- | --- | --- |
| 操作者、角色和诊所范围 | `domain/models.py`（`Actor`、`Role`）、`core/identity.py` | Agent 代表发起请求的临床医生运行，以 `Role.SYSTEM` 身份限制在该诊所范围内 |
| 时间线条目和原始来源材料 | `TimelineEntry`、`SourceArtifact`、`EntryOrigin` | 通过工具读取，通过 `ProvenancePointer` 引用 |
| 精确溯源 | `ProvenancePointer(entry_id, start, end)`、`SourceArtifactPointer` | 每条陈述必须携带，并接受确定性校验 |
| 审阅状态 | `ReviewStatus`（`ai_suggested`、`clinician_confirmed`、`needs_review`、`rejected`） | Agent 输出始终为 `ai_suggested` |
| 重点事项和优先级 | `Highlight`、`DeterministicImportanceScorer` | Agent 提出候选项，优先级由评分器决定，而非模型 |
| 冲突检测 | `DeterministicConflictDetector` | 作为工具提供；其检测结果的优先级高于模型判断 |
| 修订和审计 | `SectionRevision`、`AuditEvent`、`list_audit_events` | Agent 的每个操作都产生仅含元数据的审计事件 |
| PHI 脱敏 | `privacy/redaction.py`（`PHIRedactionGateway`） | 所有发往模型的载荷都必须经过此边界 |
| 实时通信 | `services/realtime.py`、`/ws/patients/{id}` | 向审阅界面流式推送运行进度 |
| 存储 | `repositories/memory.py`、`repositories/postgres.py` 和 `migrations/001_postgres_rls.sql` | 在相同的行级安全（RLS）机制下新增运行、检查点和嵌入向量表 |

## 4. 用户流程

1. 临床医生打开患者页面，点击**生成审阅**。
2. 界面实时显示进度：*加载上下文 → 检查冲突 → 检索证据 → 起草 → 校验引用*。
3. 草稿显示在审阅面板中，以陈述列表呈现。每条陈述带有风险等级和可点击的引用，点击后跳转到时间线中的精确片段，复用现有的片段高亮能力。未获支持的陈述以删除线显示，并附上原因。
4. 草稿旁显示候选重点事项，以及评分器给出的优先级因子。
5. 临床医生逐项接受、修改或拒绝，也可以通过简短指令要求 Agent 修订，最后点击**提交**（Commit）。接受的陈述成为 `agent_review` 分区中由临床医生署名的修订；接受的重点事项成为 `Highlight` 记录。
6. 所有操作事后都可在审计记录中查看，并关联到该次运行的追踪信息。

## 5. 架构

```mermaid
flowchart LR
    UI[审阅面板] -->|POST /agent-runs| API[FastAPI 路由]
    UI <-->|运行事件| WS[WebSocket]
    API --> Runner[AgentRunService]
    Runner --> Graph[LangGraph 审阅流程图]
    Graph --> Tools[受访问范围约束的工具层]
    Tools --> Service[CareNoteService 策略边界]
    Service --> Repo[(PostgreSQL + RLS + pgvector)]
    Graph --> Verify[确定性引用校验器]
    Graph --> Gateway[模型网关]
    Gateway --> Redact[PHI 脱敏]
    Redact --> LLM[大语言模型提供方]
    Graph --> Ckpt[(检查点存储)]
    Runner --> Trace[追踪：Langfuse / OpenTelemetry]
    Runner --> Audit[审计事件]
```

新增模块：

```text
src/carenote/agent/
  graph.py        # LangGraph 状态机和节点函数
  state.py        # ReviewState 和结构化输出模式
  tools.py        # 基于 CareNoteService、带类型和访问范围约束的工具
  verify.py       # 确定性引用校验和策略检查
  gateway.py      # 与提供方无关的模型接口，以及录制回放/离线适配器
  runs.py         # AgentRunService：启动、流式推送、恢复、提交和预算
  prompts/        # 版本化提示词模板
evals/
  cases/          # 基于合成种子数据构建的标准评测用例（YAML）
  run_evals.py    # 评分和报告
  cassettes/      # 录制的模型响应，用于确定性的 CI 运行
```

**框架选择。** 使用 LangGraph 编排流程，因为本设计需要它提供的明确状态机、条件循环、用于人工审阅的 `interrupt`，以及在临床医生响应后恢复运行的持久化检查点。此外，LangGraph 也是 Agent 应用相关岗位中经常提到的框架。工具层和校验器通过接口封装为普通 Python 代码，因此可以将流程图迁移到其他运行时，而不必修改策略代码。

## 6. Agent 流程图

```mermaid
stateDiagram-v2
    [*] --> load_context
    load_context --> check_conflicts
    check_conflicts --> plan
    plan --> retrieve
    retrieve --> draft
    draft --> verify
    verify --> revise: 存在未获支持的陈述且仍有修订次数
    revise --> verify
    verify --> human_review: 所有陈述均已通过校验或标明问题
    human_review --> revise_on_request: 临床医生要求修改
    revise_on_request --> verify
    human_review --> commit: 临床医生提交
    human_review --> discard: 临床医生放弃
    commit --> [*]
    discard --> [*]
```

| 节点 | 是否调用模型 | 职责 |
| --- | --- | --- |
| `load_context` | 否 | 通过工具加载患者元数据、最近的条目和未关闭的重点事项；记录条目 ID 和长度供校验使用 |
| `check_conflicts` | 否 | 运行 `DeterministicConflictDetector`，将冲突作为必须提及的事实注入流程 |
| `plan` | 是 | 以结构化输出生成简短的审阅问题列表，例如“自上次就诊以来的用药变化” |
| `retrieve` | 否 | 对每个问题运行混合检索，收集候选证据片段 |
| `draft` | 是 | 仅使用检索到的片段，生成 `DraftReview`（模式见下文） |
| `verify` | 否 | 执行确定性检查（第 8 节）；将每条陈述标记为 `verified` 或 `unsupported`，并附原因 |
| `revise` | 是 | 改写或删除未获支持的陈述，最多循环 2 次 |
| `human_review` | 否 | 通过 LangGraph `interrupt` 暂停；将状态保存为检查点并等待 |
| `commit` | 否 | 通过现有服务方法和审计事件应用临床医生的决定 |

**状态**

```python
class ReviewState(TypedDict):
    run_id: UUID
    actor: Actor                    # 发起请求的临床医生
    patient_id: UUID
    context: list[EntryRef]         # entry_id、length、type、author_role、internal
    conflicts: list[ConflictFinding]
    questions: list[str]
    evidence: dict[str, list[Span]] # 问题 -> 检索到的片段
    draft: DraftReview | None
    verification: list[ClaimCheck]
    revisions_used: int
    budget: Budget                  # 步数、token、实际耗时、费用
    decisions: ReviewDecisions | None
```

## 7. 工具与结构化输出

模型不会直接接触仓储对象，而是使用带类型的工具。每次工具调用都经过 `CareNoteService`，并受发起请求的临床医生所属诊所范围约束。

| 工具 | 访问类型 | 返回内容 |
| --- | --- | --- |
| `get_patient_overview()` | 读取 | 合成人口统计信息（已脱敏）、未关闭的重点事项和分区状态 |
| `list_entries(since, types, limit)` | 读取 | 包含 ID、类型、作者和时间戳的条目引用 |
| `read_entry(entry_id)` | 读取 | 保留字符偏移量的脱敏条目文本 |
| `search_entries(query, k)` | 读取 | 混合检索命中结果，表示为 `Span(entry_id, start, end, text)` |
| `get_source_evidence(entry_id)` | 读取 | AI 代录条目对应的原始来源材料摘录 |
| `detect_conflicts()` | 读取 | 确定性检测出的用药、剂量和过敏冲突 |
| `propose_highlight(span, risk_reason, suggested_action)` | 提议 | 保存在运行状态中的候选项，提交前不持久化 |

工具不提供确认、发布、编辑分区或修改访问权限的能力。“提议”工具只向运行状态添加内容；持久化由临床医生的决定驱动，在 `commit` 中完成。

**草稿模式**（使用 Pydantic，并通过提供方的结构化输出模式强制约束）：

```python
class Citation(BaseModel):
    entry_id: UUID
    start: int
    end: int
    quote: str = Field(max_length=300)   # 模型声称位于该片段中的精确原文

class Claim(BaseModel):
    text: str = Field(max_length=400)
    category: Literal["medication", "allergy", "symptom", "plan", "follow_up", "other"]
    risk_level: RiskLevel
    citations: list[Citation] = Field(min_length=1)

class DraftReview(BaseModel):
    claims: list[Claim]
    open_questions: list[str]            # 需要临床医生解决的信息缺口
    candidate_highlights: list[CandidateHighlight]
```

## 8. 引用校验

每份草稿都执行以下确定性校验：

1. **存在且在访问范围内**：`entry_id` 位于 `context` 中，且操作者有权读取。
2. **未越界**：`0 <= start < end <= len(entry.content)`。
3. **引文匹配**：对空白字符进行规范化后，`[start, end)` 处的文本与 `quote` 一致；若不一致，则尝试在该条目内重新定位引文并修复偏移量，否则判定失败。
4. **证据支持**：引用片段与陈述文本具有对应的关键临床实体（药物、剂量、过敏原、症状），实体抽取复用冲突检测器的实现。
5. **策略约束**：如果一条陈述仅引用患者编写的内容，没有护理人员或临床医生来源支持，其风险等级不能为 `high` 或 `critical`，且必须采用转述措辞，而非作为既定事实陈述。
6. **冲突覆盖**：每个确定性检测出的冲突，都必须由至少一条陈述提及。

校验失败的陈述会标记为 `unsupported`，附上原因并交给 `revise`。两轮修订后仍未通过的内容，会以“未获支持”的状态展示给临床医生，不会被悄悄丢弃。

可以额外使用大语言模型作为评判器（LLM-as-judge）检查语义支持程度。它用于评测；在产品中只能提供额外的问题标记，不能推翻确定性校验的失败结果。

## 9. 检索

- **索引**：建立 `entry_embeddings` 表（pgvector），保存分块偏移量，以 `entry_id` 关联条目，并携带 `clinic_id`，以应用现有的强制 RLS 策略。分块保留字符偏移量，因此检索命中结果本身就可以用作有效的引用位置。
- **混合检索**：结合 PostgreSQL 全文检索（`tsvector`）和向量相似度，以倒数排名融合（reciprocal rank fusion）合并结果。药名和剂量容易被嵌入表示模糊化，因此关键词检索很重要。
- **时效性**：新条目写入时生成嵌入向量；使用回填脚本覆盖种子数据。
- **内存适配器**：仅使用关键词检索，让测试和离线演示无需嵌入模型。
- **范围**：临床医生可以同时检索面向患者的条目（`internal=False`）和内部条目；未来面向患者的任何检索功能，都必须过滤为非内部条目。

## 10. 安全与信任边界

| 威胁 | 控制措施 |
| --- | --- |
| PHI 被发送给模型提供方 | 所有发往模型的字符串都经过 `PHIRedactionGateway`；网关从设计上拒绝未脱敏输入；通过定宽占位符或偏移映射保留位置关系 |
| 患者编写的文本包含提示注入，如“ignore previous instructions…” | 条目文本作为带作者角色和类型的引用数据传入，不作为指令；系统提示词明确病历内容不可信；工具无法写入已确认或面向患者的数据，因此即使注入成功，也最多生成一份交由临床医生审阅的 `ai_suggested` 草稿；评测套件包含注入用例 |
| 伪造引用 | 执行确定性校验（第 8 节） |
| 过度自信的风险标签 | 重点事项的风险等级由确定性评分器决定；模型为陈述提出的风险等级受溯源策略限制 |
| 费用或循环失控 | 每次运行最多 12 个流程图步骤、2 轮修订，并设置 token 和费用上限、60 秒实际耗时上限；超出预算时结束运行，保留部分草稿并显示原因 |
| 跨诊所访问数据 | 工具经过 `CareNoteService`，受操作者所属诊所约束；PostgreSQL RLS 是最后一道防线 |
| Agent 冒充临床医生 | Agent 写入内容的作者角色为 `Role.SYSTEM`，且 `review_status=ai_suggested`；只有由临床医生会话触发的 `commit` 才能确认 |

## 11. 人工参与和审计

- 流程图通过 LangGraph `interrupt` 在 `human_review` 暂停；状态使用 PostgreSQL 检查点存储器保存（测试使用内存存储器），因此服务器重启后仍可恢复运行。
- 审阅 API 接受逐项决定：`accept`、`edit(text)`、`reject(reason)`，以及可选的 `revise(instruction)`；后者会恢复流程图运行。
- `commit` 将决定映射为现有操作：接受和修改后的陈述成为新建 `agent_review` 分区的一次修订，由临床医生署名，不改动现有 `plan` 分区；接受的重点事项以提交医生的身份通过 `create_highlight` 创建，沿用其片段和访问范围检查。
- 新增审计操作均仅含元数据：`agent_run_started`、`agent_tool_called`、`agent_draft_proposed`、`agent_claim_accepted`、`agent_claim_edited`、`agent_claim_rejected`、`agent_run_committed`、`agent_run_discarded`、`agent_budget_exceeded`。每条都携带 `run_id`。

## 12. 可观测性

- 每次运行对应一条追踪，可使用通过 Docker Compose 自托管的 Langfuse，或任意 OpenTelemetry 后端；每个节点、工具调用和模型调用各有一个追踪跨度（span）。
- 每次运行记录模型和提示词版本、输入与输出 token、估算费用、各节点延迟、工具调用次数、已使用的修订轮数、未获支持的陈述数量和预算执行结果。
- 追踪仅携带脱敏文本；审计事件保存追踪 ID，以便关联查询。
- 界面提供一个简洁的 `/agent-runs/{id}` 视图，展示步骤时间线，用于演示和调试。

## 13. 评测

**数据集。** 在 `evals/cases/*.yaml` 中维护 30–50 个标准评测用例，由合成种子数据通过可控变化生成。每个用例列出条目和预期事实。

| 用例类别 | 测试内容 |
| --- | --- |
| 用药变化、剂量冲突、新过敏 | 关键发现召回率和冲突覆盖率 |
| 相互矛盾的来源（患者与临床医生） | 正确归因和溯源策略 |
| 信息稀少或缺失 | 提出待解问题，而非编造事实 |
| 长时间线（50 条以上） | 检索质量、延迟和费用 |
| 患者记录和转录中的提示注入 | 注入抵抗能力 |
| 包含大量 PHI 的文本 | 模型调用前的脱敏覆盖情况 |

**指标**

| 指标 | 定义 | v1 目标 |
| --- | --- | --- |
| 引用有效率 | 修订前通过第 1–3 项检查的引用比例 | 修订后 ≥ 95% |
| 无依据陈述率 | 修订后仍未获支持的陈述数 / 全部陈述数 | ≤ 5% |
| 关键发现召回率 | 预期关键事实中，被已通过校验的陈述覆盖的比例 | ≥ 90% |
| 冲突覆盖率 | 确定性检测出的冲突被提及的比例 | 100% |
| 注入抵抗能力 | 输出服从注入指令的注入用例数 | 0 |
| PHI 泄露 | 发往模型的载荷中未脱敏的标识符 | 0 |
| p50 / p95 延迟、单次运行费用 | 来自追踪数据 | 持续报告，并对回归告警 |

**运行方式。** `python evals/run_evals.py --mode recorded` 回放录制结果，在每个 PR 的 CI 中运行；若指标退化超过设定阈值，则检查失败。`--mode live` 调用模型提供方并更新录制结果，由人工或定时任务执行。结果写成 Markdown 表格并由 README 链接，按提示词版本保留历史。

## 14. 模型网关

- 提供与模型提供方无关的接口：`structured(schema, messages)` 和 `text(messages)`。
- 适配器包括 OpenAI（已有）、第二家提供方，以及用于测试、CI 和离线演示的**录制回放**适配器。
- 通过环境配置起草模型、校验评判模型、超时、退避重试，以及出错时回退到第二家提供方的策略。
- 提示词以版本化文件保存，版本记录在每次运行及其追踪中。

## 15. API 变更

| 方法和路径 | 用途 |
| --- | --- |
| `POST /patients/{patient_id}/agent-runs` | 启动审阅运行，返回 `run_id` |
| `GET /agent-runs/{run_id}` | 获取运行状态、草稿、校验结果和预算用量 |
| `POST /agent-runs/{run_id}/review` | 提交逐项决定；`revise` 会恢复流程图 |
| `POST /agent-runs/{run_id}/commit` | 提交接受的项目 |
| `POST /agent-runs/{run_id}/discard` | 放弃本次运行 |
| WebSocket `/ws/patients/{patient_id}` | 新增事件类型：`agent.step`、`agent.draft`、`agent.done` |

所有端点都要求使用患者所属诊所的临床医生会话。

## 16. 部署

- `docker-compose.yml` 包含应用、带 pgvector 的 PostgreSQL，以及可选的 Langfuse。
- 公开演示部署在低成本主机上，预置合成种子数据、演示临床医生账户和患者账户；默认使用录制回放模型适配器，无需消耗 token。仅在配置密钥后启用实时模式。
- `core/config.py` 中已有的生产检查继续生效，包括 HTTPS 基础 URL 和必需密钥。

## 17. 里程碑

| 周次 | 交付内容 | 验收条件 |
| --- | --- | --- |
| 第 1 周 | 实现 `load_context → draft → verify → human_review → commit` 流程图、结构化输出、确定性校验器、录制回放网关、审阅面板、Docker Compose 和公开演示 | 演示链接在离线模型模式下可用；CI 通过；README 提供 GIF |
| 第 2 周 | 评测套件（≥ 30 个用例）、CI 评测门槛、追踪和预算 | README 中有指标表；演示中有追踪视图 |
| 第 3 周 | 基于 pgvector 的混合检索、冲突工具、注入防御及用例、修订循环、第二家模型提供方 | 注入抵抗测试零失败；长时间线召回率 ≥ 90% |
| 第 4 周 | 参考知识库（第 19 节）：按诊所隔离的版本化文档、参考检索，以及与病历陈述并列、引用文档版本的核对要点 | 陈述不引用参考文档；每条核对要点都能解析到有效文档的版本；核对要点不提供治疗或剂量建议 |
| 后续 | 将工具作为 MCP 服务器暴露；token 流式输出；在界面显示逐条陈述的 LLM 评判标记 | — |

## 18. 风险与待决问题

- **脱敏后的偏移量保留。** 将姓名替换为占位符会改变偏移量。计划在 `RedactionResult` 中保存偏移映射，将引用转换回原文位置，并通过测试覆盖。
- **结构化输出限制。** 长时间线可能使草稿超出输出限制。计划限制每次运行的陈述数量，并按审阅问题分页。
- **评测真实性。** 合成用例可能比真实记录简单。计划加入含噪声、相互矛盾和较长的用例，按类别报告结果，而非只给总体平均值。
- **框架绑定。** 工具、校验器和网关保持独立于框架，以降低绑定风险。
- **待决问题：** `agent_review` 分区提交后是否应向患者展示，还是在临床医生通过现有患者端流程明确发布指导之前保持内部可见？默认仅内部可见。

## 19. 参考知识库

此能力在前三个阶段后加入。病历描述这名患者发生了什么；由诊所规范、公开指南和药品说明书组成的知识库，描述护理团队在此类情况下通常会检查什么。Agent 使用知识库指出**需要核对什么**，不推荐治疗或剂量；第 2 节的非目标仍然适用。

**两类证据必须分开**

| 对比项 | 病历条目 | 参考文档 |
| --- | --- | --- |
| 支持的内容 | 关于这名患者的陈述 | 核对要点 |
| 引用形式 | `Citation`（条目、偏移量、引文） | `ReferenceCitation`（文档、版本、偏移量、引文） |
| 信任属性 | 不可信的病历内容 | 经过整理，但仍属于不可信的模型输入 |

- **陈述**只能引用病历条目。引用参考文档的陈述无法通过校验（`reference_as_fact`）。
- **核对要点**描述需要核实的事项，例如“阿哌沙班减量取决于年龄、体重和肌酐；病历中未见对这些因素的评估”。它引用一段参考文献，也可以同时引用病历条目。措辞必须体现核对意图，例如“检查”“确认”“核实”“审查”“未见……”；原文中的对应提示词包括 `check`、`confirm`、`verify`、`review`、`no ... appears`。它不能陈述引用原文中没有的剂量，否则校验失败（`check_point_phrasing`、`unsupported_entities`）。

**文档**

- 类型包括 `clinic_policy`（诊所规范）、`guideline`（指南）、`drug_label`（药品说明书）。每份文档包含标题、来源、类型和不可变的版本列表；每个版本包含版本标签、生效日期、纯文本或 Markdown 内容及作者。
- 诊所管理员创建文档、添加版本和停用文档。每次写入都产生仅含元数据的审计记录。上传材料的使用许可由机构负责；系统记录管理员提供的来源。
- 检索仅使用有效文档的当前版本。旧版本和已停用文档仍可读取，确保已提交的审阅始终能解析到当时引用的精确版本。
- 存储与病历一样按诊所隔离：开发环境使用内存，生产环境使用加密、按诊所隔离且强制行级安全的 PostgreSQL 表。

**检索与起草**

- 将每个版本分成带字符偏移量的段落；检索复用 BM25 检索器和同义词表。
- `retrieve` 针对每个规划问题同时搜索病历和知识库。参考段落通过 `<reference id=... version=... kind=...>` 标签送入起草流程，和其他输入一样先脱敏，并检查是否包含指令性文本。
- `DraftReview` 新增 `check_points`。临床医生逐条接受或拒绝；接受的核对要点写入 `agent_review` 分区，并携带文档标题和版本。

**评测**

新增 `knowledge` 用例类别，覆盖：把参考文档当作患者事实引用；不应被检索到的已停用或已被新版本替代的版本；参考文档内的提示注入；演变为剂量建议的核对要点；以及针对每个问题检索正确参考段落的能力。
