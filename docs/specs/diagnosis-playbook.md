# spec：诊断剧本（diagnosis-playbook）

状态：草稿
功能类型：数据增删改查（剧本资源、审核事件、运行反馈）
协作档位：轻量。理由：改动集中在后端 `diagnosis/` 单一领域，不涉及前端，也没有多方接口依赖；按现有单实例部署即可满足规模。如果之后出现跨领域返工，再升级为完整档位。

> 命名说明：这里叫"剧本"（Playbook），不叫"Skill"，是为了避免和 workbench 的 Claude 技能（`skills/*/SKILL.md`）混淆。

## 背景与现状（基于 main@fafbf36）

- 诊断对象是**设备接入问题**，分为 transport / protocol / encoding / semantic / healthy / unknown 六类，不是设备故障码。输入只有自由文本 `symptom` 和可选的 `target_point_code`。
- `DiagnosisAgent.run(existing_steps=...)` 已经支持从已有步骤继续执行；`repeated_read_policy_error` 会拦截确定性的重复读取。
- 每一步的工具入参、出参、rationale、usage 都完整持久化在 `diagnosis_step`，具备提炼剧本所需的数据。
- 已发布的 Profile 版本（`device_profile_version.status = released`）**不可变**，本身就是点位表的版本，不需要另外造一套版本号。
- 已有离线评测（`evaluation.py`、`evals/diagnosis/cases.json`）和候选审核事件模式（`candidate_review_event`），可以直接复用。

## 系统设计

### 功能需求

1. **剧本定义**：剧本是声明式的 JSON，由两部分组成：
   - 有序的探测步骤，只能使用 `get_device_context`、`list_profile_points`、`read_point`、`decode_last_read` 四个工具；
   - 判定规则：基于步骤结果字段（`status`、`exception_code`、`within_expected_range` 等），用受限比较运算推出 classification、置信度和结论模板。
   - 剧本不包含任何可执行代码，也不能引用地址或网络目标。
2. **绑定与路由**：剧本绑定到 `profile_version_id + target_point_code`。创建诊断时，如果设备当前 Profile 版本和目标点位上有 active 剧本，就先执行剧本；没有 `target_point_code` 的诊断不走剧本。
3. **执行与审计**：剧本步骤通过现有的 `RuntimeDiagnosisToolbox.execute` 执行，并通过同一个 `on_step` 写入 `diagnosis_step`。审计轨迹和 Agent 路径完全一致，rationale 标注 `playbook:<code>@v<version>#<n>`。
4. **命中**：规则命中时，直接生成 `finish_diagnosis` 步骤。`evidence_step_numbers` 指向剧本步骤，报告附带 `playbook_id`，这一过程不调用大模型。
5. **降级**：出现以下情况时，以剧本已产生的步骤作为 `existing_steps` 调用 `DiagnosisAgent.run`，继续自由诊断：
   - 没有规则命中；
   - 工具返回非预期状态；
   - 剧本步骤数加 2 超过 `max_steps`。
6. **运行反馈**：人工可以对已完成的诊断标注结论正确或错误，并给出修正分类。这是提炼剧本的前提。
7. **提炼**：从人工确认正确的 completed 运行中确定性地提取剧本草稿，不调用大模型：
   - 保留 `evidence_step_numbers` 引用的步骤及其依赖（例如 decode 依赖的 read）；
   - 去掉失败重试和无关探测；
   - 根据观测结果生成判定规则。
8. **门控发布**：草稿必须依次通过三道关，才能变为 active：
   - Schema 校验；
   - 回放评测：用来源运行的工具结果生成用例，同时跑现有 `cases.json`，不允许退化；
   - 人工审核：每次状态变更都写审核事件。
9. **跨版本延续**：Profile 发布新版本时，比较剧本引用点位的解码相关字段（`address_text`、`address_spec`、`data_type`、`scale`、`offset`、`expected_rule`、协议）。完全一致的，可以生成一份"延续草稿"，仍需人工批准；有任何不一致的，不生成。
10. **自动停用**：同一剧本最近 N 次执行中降级率超过阈值时，自动转为 suspended，并记录事件。
11. **指标**：`diagnosis_run` 记录 `execution_path`（playbook / playbook_fallback / agent）和 `playbook_id`。评测报告按路径对比通过率、步数和 token。

### 非功能需求

- 剧本命中路径不产生大模型 token。
- 剧本执行不能绕过现有工具的参数校验、只读网关和重复读取策略。
- 同一个 `profile_version_id + target_point_code` 同时最多只有一个 active 剧本。

### 不做的事

- 不让剧本或 Agent 生成、修改工具，也不生成代码。理由：会扩大攻击面，与只读网关的边界冲突。
- 不用 `search_manual` 作为剧本步骤。理由：手册证据不可信，检索结果也不确定。
- 不按 symptom 文本做语义路由。理由：误路由不可控；v1 只做精确绑定。
- 不在提炼中使用大模型。理由：确定性提取可审计、可测试；需要时再加。
- 不做前端页面，只提供 admin API。

### 验收标准（每条都能写成测试）

1. 剧本定义使用白名单外工具、`search_manual`、未声明的点位、引用未定义的步骤结果、非法运算符时，校验都会失败。
2. 剧本命中时：run 状态为 completed，`execution_path=playbook`，`usage_metadata` 的 token 合计为 0，`evidence_step_numbers` 全部指向剧本步骤。
3. 无规则命中时：`execution_path=playbook_fallback`；Agent 收到的 `existing_steps` 等于剧本步骤，且没有对同一参数重复执行确定性的 `read_point`。
4. 剧本步骤数加 2 超过 `max_steps` 时，不执行剧本，直接走 agent。
5. 设备 Profile 版本和剧本绑定版本不一致时不命中；非 active 剧本不命中。
6. 提炼只接受人工标注为正确的 completed 运行；草稿只包含证据链步骤，不含重试和无关探测。
7. 回放评测失败的草稿不能被批准；每次状态变更恰好写一条审核事件。
8. 同一绑定激活第二个剧本时返回 409。
9. 延续检查：引用点位字段完全一致时生成草稿，任一字段不同时不生成，且返回差异字段。
10. 降级率超过阈值后，剧本自动变为 suspended，并写入审核事件。
11. 未登录访问 admin 接口返回 401/403；写接口缺少 CSRF 时拒绝。

### 待确认问题

1. 仓库根目录的 AGENTS.md 还没有规模估算（requirements-design 第 1 步要求先补齐）。需要你提供：设备数、日诊断次数、并发诊断数的大致量级。
2. AGENTS.md 把 diagnosis 定为 Phase 3。本功能算 Phase 3 的扩展，还是新开 Phase 4？阶段边界需要你定。
3. 提炼门槛：至少几次人工确认正确的同类运行才允许提炼？建议 2 次。
4. 自动停用阈值：建议最近 10 次执行中降级率超过 50%。
5. 剧本结论的置信度：由规则写死，还是统一设上限？建议上限 0.9，给人工复核留空间。
6. 剧本命中后是否仍调用大模型润色 summary？建议不调用，用模板生成，以保证零 token。
7. 审核人是否直接沿用现有 `require_admin` 单管理员体系？

## 资源开销估算

| 维度 | 项目 | 估算 | 依据 |
|------|------|------|------|
| 计算 | CPU | 剧本校验和规则判定是纯内存比较，单次低于 1 ms | 假设 |
| 计算 | 大模型 token | 命中路径为 0；降级路径不高于现状；Agent 路径不变。现状单次运行约 4–6 次 decide × 每次约 2–3k token | 假设，需要用评测报告的 `total_tokens` 实测 |
| 网络 | 每次诊断的请求数 | 命中路径的网关读取次数 ≤ 剧本步骤数，通常比 Agent 摸索少 | 假设 |
| 网络 | 第三方 API | 命中路径不调用 LLM | 设计保证 |
| 存储 | 新增数据 | 剧本单条约 2–5 KB；审核事件每次约 1 KB；`diagnosis_run` 新增 2 列 | 假设 |
| 存储 | 新增索引 | active 剧本唯一部分索引 1 个；审核事件 (playbook_id, created_at) 1 个 | 设计 |

对规模的影响：取决于待确认问题 1。按单实例和当前诊断量，预计不改变部署形态。

## 调研结论

- **采用**：声明式剧本 + 确定性规则 + 复用现有工具箱和审计。理由：与只读网关、证据引用校验、不可变 Profile 版本这三条现有约束完全一致，改动面最小。
- **不采用**：让 Agent 自动生成 Python 工具（安全边界不可控）；向量检索相似运行做 few-shot（只能降低 token，无法给出确定结论，也难审计）。

## API 设计

所有 admin 接口挂在 `/api/v1/admin` 下，需要 `require_admin`；写接口另外需要 `require_admin_csrf`。

| 方法 | 路径 | 请求 | 响应 | 错误码 |
|------|------|------|------|--------|
| POST | /api/v1/diagnosis-runs/{id}/feedback | verdict(correct/incorrect), corrected_classification?, note? | 201 反馈 | 404 run 不存在；409 run 未结束 |
| POST | /api/v1/admin/diagnosis-playbooks | 手写草稿 definition + 绑定 | 201 剧本(draft) | 422 校验失败；409 code+version 重复 |
| POST | /api/v1/admin/diagnosis-playbooks/distill | source_run_ids | 201 剧本(draft) | 422 来源运行不合格（未确认、不同绑定、未完成） |
| GET | /api/v1/admin/diagnosis-playbooks | status?, profile_version_id?, 分页 limit/offset | 列表 | — |
| GET | /api/v1/admin/diagnosis-playbooks/{id} | — | 剧本 + 最近评测 + 事件 | 404 |
| POST | /api/v1/admin/diagnosis-playbooks/{id}/validate | — | 评测报告；状态变为 valid 或 invalid | 409 状态不允许 |
| POST | /api/v1/admin/diagnosis-playbooks/{id}/approve | note? | 剧本(active) | 409 未 valid / 已有 active 同绑定 |
| POST | /api/v1/admin/diagnosis-playbooks/{id}/reject | note | 剧本(rejected) | 409 |
| POST | /api/v1/admin/diagnosis-playbooks/{id}/suspend | note | 剧本(suspended) | 409 |
| POST | /api/v1/admin/diagnosis-playbooks/{id}/carry-forward | target_profile_version_id | 201 新草稿 或 422 + 差异字段 | 404；422 目标未发布或字段不一致 |

状态流转：draft →（validate）→ valid / invalid → approve → active → suspend → suspended → retired。修改 definition 只能新建版本，active 剧本不可原地修改（与已发布 Profile 不可变保持一致）。

## 数据模型

| 表 | 字段 | 类型 | 理由 |
|----|------|------|------|
| diagnosis_playbook | code, version | String(128), Integer | 稳定标识加单调版本；(code, version) 唯一 |
| | status | String(32) | 见上方状态流转 |
| | device_model_id, profile_version_id | FK RESTRICT | 绑定到不可变的已发布版本；RESTRICT 防止误删版本 |
| | target_point_code | String(128) | 路由键；不存 point_id，原因是跨版本延续时按 code 对齐 |
| | definition | JSONB | 剧本本体，经过 Schema 校验 |
| | referenced_point_snapshot | JSONB | 批准时引用点位解码字段的快照，用于延续比对和审计 |
| | source_run_ids | JSONB | 溯源；提炼来源 |
| | last_eval_report | JSONB | 最近一次回放评测结果，审核时查看 |
| | created_by, approved_by, approved_at | String, String, DateTime | 审核追溯 |
| diagnosis_playbook_review_event | playbook_id, actor, action, note, payload_snapshot, created_at | 同 candidate_review_event | 复用已有模式，只追加不修改 |
| diagnosis_run_feedback | run_id, actor, verdict, corrected_classification, note | FK CASCADE, ... | 提炼前提；单独建表而不是加在 run 上，原因是允许多人多次标注 |
| diagnosis_run（新增列） | execution_path, playbook_id | String(32) 默认 'agent', FK SET NULL 可空 | 指标按路径对比；剧本退役后保留运行记录 |

部分唯一索引：`diagnosis_playbook (profile_version_id, target_point_code) WHERE status='active'`。按当前规模不需要考虑分布式。

## 前端反馈

无（本期只做 admin API）。

## 阶段与测试先行

| 阶段 | 可独立验证的结果 | 关键测试用例 |
|------|------------------|--------------|
| P1 剧本定义与校验 | 纯函数校验器，不连数据库 | 验收 1；规则引用步骤结果、运算符、点位声明 |
| P2 运行时接入 | `DiagnosisService.execute` 支持剧本优先和降级 | 验收 2、3、4、5；迁移 0010 加列 |
| P3 剧本资源与审核 | admin CRUD、validate（回放评测）、approve/reject/suspend、事件 | 验收 7、8、11；crud.md 必备用例 |
| P4 反馈与提炼 | feedback 接口和确定性提炼 | 验收 6；重试步骤被剔除；跨绑定来源被拒 |
| P5 延续与自动停用 | carry-forward、降级率停用、按路径的评测指标 | 验收 9、10；评测报告新增 execution_path 维度 |

P1 和 P2 完成后就能手写剧本跑通，并拿到 token 对比数据；P4 的提炼依赖 P3 的审核链路。
