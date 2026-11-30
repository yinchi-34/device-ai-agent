# spec：诊断剧本（diagnosis-playbook）

状态：草稿
功能类型：数据增删改查（剧本资源、审核事件、运行反馈）
协作档位：轻量。理由：改动集中于后端 `diagnosis/` 单一领域，不涉及前端及多方接口依赖，现有单实例部署可满足规模要求。若后续出现跨领域返工，升级为完整档位。

> 命名说明：本功能采用"剧本"（Playbook）命名，以区别于 workbench 中的 Claude 技能（`skills/*/SKILL.md`）。

## 背景与现状（基于 main@fafbf36）

- 诊断对象为设备接入问题，分类为 transport、protocol、encoding、semantic、healthy、unknown 六类，不涉及设备故障码。诊断输入为自由文本 `symptom` 与可选的 `target_point_code`。
- `DiagnosisAgent.run` 支持通过 `existing_steps` 参数在已有步骤基础上继续执行；`repeated_read_policy_error` 拦截确定性的重复读取。
- `diagnosis_step` 完整持久化每一步的工具入参、出参、rationale 与 usage，满足剧本提炼的数据要求。
- 已发布的 Profile 版本（`device_profile_version.status = released`）不可变，可直接作为点位表版本，无须另行建立版本体系。
- 现有离线评测（`evaluation.py`、`evals/diagnosis/cases.json`）与候选审核事件模式（`candidate_review_event`）可供复用。

## 系统设计

### 功能需求

1. **剧本定义**：剧本以声明式 JSON 定义，由以下两部分组成：
   - 有序探测步骤，仅允许调用 `get_device_context`、`list_profile_points`、`read_point`、`decode_last_read` 四个工具；
   - 判定规则，以步骤结果字段（`status`、`exception_code`、`within_expected_range` 等）为输入，通过受限比较运算得出 classification、置信度与结论模板。
   剧本不包含可执行代码，不得引用地址或网络目标。
2. **绑定与路由**：剧本绑定至 `profile_version_id` 与 `target_point_code`。创建诊断时，若设备当前 Profile 版本及目标点位存在状态为 active 的剧本，则优先执行该剧本；未指定 `target_point_code` 的诊断不进入剧本路径。
3. **执行与审计**：剧本步骤通过现有 `RuntimeDiagnosisToolbox.execute` 执行，并经由同一 `on_step` 回调写入 `diagnosis_step`，审计轨迹与 Agent 路径保持一致。rationale 字段记为 `playbook:<code>@v<version>#<n>`。
4. **规则命中**：规则命中时直接生成 `finish_diagnosis` 步骤，`evidence_step_numbers` 指向剧本步骤，报告中附带 `playbook_id`，全过程不调用大模型。
5. **降级**：出现下列任一情形时，以剧本已产生的步骤作为 `existing_steps` 调用 `DiagnosisAgent.run`，继续自由诊断：
   - 无规则命中；
   - 工具返回非预期状态；
   - 剧本步骤数加 2 超过 `max_steps`。
6. **运行反馈**：人工可对已结束的诊断标注结论正确或错误，并给出修正后的分类。该反馈为剧本提炼的前置条件。
7. **剧本提炼**：从人工确认正确且状态为 completed 的运行中确定性地生成剧本草稿，不调用大模型。提炼规则如下：
   - 保留 `evidence_step_numbers` 所引用的步骤及其依赖步骤（例如 decode 所依赖的 read）；
   - 剔除失败重试与无关探测；
   - 依据观测结果生成判定规则。
8. **门控发布**：剧本草稿须依次通过以下三项检查，方可变更为 active：
   - Schema 校验；
   - 回放评测：以来源运行的工具结果生成评测用例，并同时运行现有 `cases.json`，结果不得退化；
   - 人工审核：每次状态变更均写入审核事件。
9. **跨版本延续**：Profile 发布新版本时，比对剧本所引用点位的解码相关字段（`address_text`、`address_spec`、`data_type`、`scale`、`offset`、`expected_rule`、协议）。字段完全一致时可生成延续草稿，仍须经人工批准；存在任一差异时不予生成。
10. **自动停用**：同一剧本最近 N 次执行的降级率超过阈值时，自动变更为 suspended，并记录审核事件。
11. **指标**：`diagnosis_run` 记录 `execution_path`（playbook、playbook_fallback、agent）与 `playbook_id`，评测报告按执行路径对比通过率、步数与 token 消耗。

### 非功能需求

- 剧本命中路径不产生大模型 token 消耗。
- 剧本执行不得绕过现有工具的参数校验、只读网关与重复读取策略。
- 同一 `profile_version_id` 与 `target_point_code` 组合在任一时刻至多存在一个 active 剧本。

### 不做的事

- 不允许剧本或 Agent 生成、修改工具，亦不生成代码。理由：将扩大攻击面，与只读网关的安全边界相冲突。
- 不将 `search_manual` 纳入剧本步骤。理由：手册证据不可信，检索结果不具确定性。
- 不按 symptom 文本进行语义路由。理由：误路由风险不可控，v1 仅支持精确绑定。
- 剧本提炼不使用大模型。理由：确定性提取便于审计与测试，必要时再行引入。
- 不提供前端页面，仅提供 admin API。

### 验收标准（每条均可写成测试）

1. 剧本定义使用白名单以外的工具、使用 `search_manual`、引用未声明的点位、引用未定义的步骤结果或使用非法运算符时，校验均失败。
2. 剧本命中时，诊断运行状态为 completed，`execution_path` 为 playbook，`usage_metadata` 中 token 合计为 0，且 `evidence_step_numbers` 均指向剧本步骤。
3. 无规则命中时，`execution_path` 为 playbook_fallback；Agent 接收的 `existing_steps` 与剧本步骤一致，且不存在针对相同参数的确定性 `read_point` 重复执行。
4. 剧本步骤数加 2 超过 `max_steps` 时，不执行剧本，直接进入 Agent 路径。
5. 设备 Profile 版本与剧本绑定版本不一致时不命中；非 active 状态的剧本不命中。
6. 提炼仅接受人工标注为正确且状态为 completed 的运行；生成的草稿仅包含证据链步骤，不含重试与无关探测。
7. 回放评测未通过的草稿不可批准；每次状态变更恰好写入一条审核事件。
8. 对同一绑定激活第二个剧本时返回 409。
9. 跨版本延续检查中，引用点位字段完全一致时生成草稿；任一字段存在差异时不生成草稿，并返回差异字段。
10. 降级率超过阈值后，剧本自动变更为 suspended，并写入审核事件。
11. 未登录访问 admin 接口返回 401 或 403；写接口缺少 CSRF 令牌时拒绝请求。

### 待确认问题

1. 仓库根目录 AGENTS.md 尚缺规模估算（requirements-design 第 1 步要求先行补齐），需提供设备数量、日诊断次数及并发诊断数的量级。
2. AGENTS.md 将 diagnosis 定义为 Phase 3。本功能归属 Phase 3 的扩展，还是另设 Phase 4，需明确阶段边界。
3. 提炼门槛：同类运行至少需经几次人工确认正确方可提炼。建议值：2 次。
4. 自动停用阈值。建议值：最近 10 次执行中降级率超过 50%。
5. 剧本结论置信度由规则直接指定，还是统一设定上限。建议值：上限 0.9，为人工复核保留余地。
6. 剧本命中后是否仍调用大模型生成 summary。建议不调用，以模板生成，确保零 token 消耗。
7. 审核人是否沿用现有 `require_admin` 单管理员体系。

## 资源开销估算

| 维度 | 项目 | 估算 | 依据 |
|------|------|------|------|
| 计算 | CPU | 剧本校验与规则判定均为内存比较，单次低于 1 ms | 假设 |
| 计算 | 大模型 token | 命中路径为 0；降级路径不高于现状；Agent 路径不变。现状单次运行约 4–6 次 decide，每次约 2–3k token | 假设，需以评测报告中的 `total_tokens` 实测 |
| 网络 | 单次诊断请求数 | 命中路径的网关读取次数不超过剧本步骤数，通常少于 Agent 自由探索 | 假设 |
| 网络 | 第三方 API | 命中路径不调用大模型 | 设计保证 |
| 存储 | 新增数据 | 剧本单条约 2–5 KB；审核事件每条约 1 KB；`diagnosis_run` 新增 2 列 | 假设 |
| 存储 | 新增索引 | active 剧本部分唯一索引 1 个；审核事件 (playbook_id, created_at) 索引 1 个 | 设计 |

对规模的影响：取决于待确认问题 1。按单实例部署及当前诊断量，预计不改变部署形态。

## 调研结论

- **采用方案**：声明式剧本与确定性规则，复用现有工具箱与审计机制。理由：与只读网关、证据引用校验、已发布 Profile 不可变三项现有约束保持一致，改动范围最小。
- **未采用方案**：由 Agent 自动生成 Python 工具，原因是安全边界不可控；以向量检索相似运行作为 few-shot 示例，原因是仅能降低 token 消耗，无法给出确定结论，且难以审计。

## API 设计

admin 接口统一挂载于 `/api/v1/admin` 下，须通过 `require_admin` 鉴权；写接口另须通过 `require_admin_csrf` 校验。

| 方法 | 路径 | 请求 | 响应 | 错误码 |
|------|------|------|------|--------|
| POST | /api/v1/diagnosis-runs/{id}/feedback | verdict（correct/incorrect）、corrected_classification（可选）、note（可选） | 201 反馈记录 | 404 运行不存在；409 运行未结束 |
| POST | /api/v1/admin/diagnosis-playbooks | 手工编写的 definition 及绑定信息 | 201 剧本（draft） | 422 校验失败；409 code 与 version 重复 |
| POST | /api/v1/admin/diagnosis-playbooks/distill | source_run_ids | 201 剧本（draft） | 422 来源运行不符合条件（未确认、绑定不一致或未结束） |
| GET | /api/v1/admin/diagnosis-playbooks | status（可选）、profile_version_id（可选）、分页参数 limit/offset | 剧本列表 | — |
| GET | /api/v1/admin/diagnosis-playbooks/{id} | — | 剧本详情、最近一次评测结果及审核事件 | 404 |
| POST | /api/v1/admin/diagnosis-playbooks/{id}/validate | — | 评测报告；状态变更为 valid 或 invalid | 409 当前状态不允许 |
| POST | /api/v1/admin/diagnosis-playbooks/{id}/approve | note（可选） | 剧本（active） | 409 未通过校验或同一绑定已存在 active 剧本 |
| POST | /api/v1/admin/diagnosis-playbooks/{id}/reject | note | 剧本（rejected） | 409 |
| POST | /api/v1/admin/diagnosis-playbooks/{id}/suspend | note | 剧本（suspended） | 409 |
| POST | /api/v1/admin/diagnosis-playbooks/{id}/carry-forward | target_profile_version_id | 201 新草稿；或 422 及差异字段 | 404；422 目标版本未发布或字段不一致 |

状态流转：draft →（validate）→ valid 或 invalid；valid →（approve）→ active；active →（suspend）→ suspended；suspended → retired。definition 的修改须通过新建版本完成，active 剧本不得原地修改，与已发布 Profile 不可变的约束保持一致。

## 数据模型

| 表 | 字段 | 类型 | 理由 |
|----|------|------|------|
| diagnosis_playbook | code、version | String(128)、Integer | 稳定标识与单调递增版本号；(code, version) 唯一 |
| | status | String(32) | 取值见状态流转 |
| | device_model_id、profile_version_id | 外键，RESTRICT | 绑定至不可变的已发布版本；RESTRICT 防止版本被误删 |
| | target_point_code | String(128) | 路由键。不存储 point_id，因跨版本延续时以 code 对齐 |
| | definition | JSONB | 剧本定义，须通过 Schema 校验 |
| | referenced_point_snapshot | JSONB | 批准时所引用点位解码字段的快照，用于跨版本比对与审计 |
| | source_run_ids | JSONB | 记录提炼来源，用于溯源 |
| | last_eval_report | JSONB | 最近一次回放评测结果，供审核参考 |
| | created_by、approved_by、approved_at | String、String、DateTime | 审核追溯 |
| diagnosis_playbook_review_event | playbook_id、actor、action、note、payload_snapshot、created_at | 与 candidate_review_event 一致 | 复用现有模式，仅追加，不修改 |
| diagnosis_run_feedback | run_id、actor、verdict、corrected_classification、note | 外键 CASCADE 等 | 提炼的前置条件。单独建表而非在 run 上增加字段，以支持多人多次标注 |
| diagnosis_run（新增列） | execution_path、playbook_id | String(32)，默认 'agent'；外键 SET NULL，可空 | 支持按执行路径统计指标；剧本退役后保留运行记录 |

部分唯一索引：`diagnosis_playbook (profile_version_id, target_point_code) WHERE status = 'active'`。按当前规模无须考虑分布式方案。

## 前端反馈

无。本期仅提供 admin API。

## 阶段与测试先行

| 阶段 | 可独立验证的结果 | 关键测试用例 |
|------|------------------|--------------|
| P1 剧本定义与校验 | 纯函数校验器，不依赖数据库 | 验收标准 1；规则对步骤结果的引用、运算符与点位声明 |
| P2 运行时接入 | `DiagnosisService.execute` 支持剧本优先执行与降级 | 验收标准 2、3、4、5；迁移 0010 新增列 |
| P3 剧本资源与审核 | admin CRUD、validate（回放评测）、approve/reject/suspend 及审核事件 | 验收标准 7、8、11；crud.md 规定的必备用例 |
| P4 反馈与提炼 | feedback 接口与确定性提炼 | 验收标准 6；重试步骤被剔除；跨绑定来源被拒绝 |
| P5 延续与自动停用 | carry-forward、按降级率自动停用、按执行路径统计的评测指标 | 验收标准 9、10；评测报告新增 execution_path 维度 |

P1、P2 完成后即可基于手工编写的剧本完成端到端验证，并获得 token 消耗对比数据；P4 的提炼功能依赖 P3 的审核链路。
