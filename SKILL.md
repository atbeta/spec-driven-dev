---
name: "spec-driven-dev"
description: "Chinese 9-stage SDD orchestrator (需求/设计/测试/开发/验收) with gates, parallel design, file state, customizable templates, bug-fix."
---

# spec-driven-dev

> 企业级 spec-driven dev orchestrator。3 个 tier（Lite / Standard / Full）+ 9 阶段 + 3 gate + 并行 + 三件套评审 + SDD 对齐。
> **核心原则**：复杂度和实用性平衡。**太重了直接劝退**——按 feature 规模自动匹配 tier。

## Triggers (any of these activates the skill)

- 新需求：「开个新需求」「走 spec 流程」「启动 XX feature」
- 继续 / 查询：「继续 XX」「下一步」「进入下一阶段」「现在到哪一步了」「状态」
- 进入评审：「做需求评审」「设计评审」「测试评审」「开评审会」
- 并行：「并行推进」「设计和测试同时做」
- Bug fix：「fix bug」「开个 ticket」「问题修复」
- 生成文档：「生需求」「出设计稿」「出测试用例」「补评审三件套」
- SDD 对齐：「对齐 OpenSpec」「出 OpenSpec spec」「沉淀到 .openspec/specs/」
- Tier 切换：「改用 lite」「升 standard」「用 full 走」

---

## 1. Workflow overview

### 1.1 Tier 三档速览

```
┌──────────┬──────────────────────┬────────────────────────────┐
│ Tier     │ Stage 数              │ 适用                         │
├──────────┼──────────────────────┼────────────────────────────┤
│ Lite     │ 1 + 1 gate + 9 (合并) │ 半天可做完的小工具/权限调整   │
│ Standard │ 9 + 3 gate + 并行      │ 中型业务功能（1-2 周内）       │
│ Full     │ 9 + 3 gate + 并行+ ADR│ 大型跨团队项目 / 合规关键      │
└──────────┴──────────────────────┴────────────────────────────┘
```

### 1.2 流程图

```
                 Tier 选择（首次进 skill 时）
                          ↓
       ┌──────────┬───────────┴───────────┬───────────┐
       ↓          ↓                       ↓           ↓

   [Lite]      [Standard]               [Full]

需求 ─→ 评审 ─→ 实施 + 验收 (合并)
   feature-lite.md 一份文档走完

[Standard / Full]              ↑ 同上 + ADR + C4 图 + 跨团队评审

需求分析 ─→ 评审 ─→ 特性设计 ─→ 评审 ─→ 开发 ─→ 测试 ─→ 验收
                     测试设计 ─→ 评审 ─↗ (Standard ⫽ 并行)

                                  Stage 9 通过 → .openspec/specs/<slug>/spec.md 发布

bug-fix ─→ (parallel) ─→ any time
```

**关键不变量**：
- Lite tier 是**单文档 + 单 gate + 1 评审**模式，专治"半天小工具被 9 stage 流程劝退"
- Standard 默认走 9 stage + 3 gate
- Full 在 Standard 基础上加 ADR / C4 图 / 跨团队评审扩展点
- Tier 在 state.md 锁定，**不**中途中途随意切换（除非 owner 显式 `/change-tier`）
- Bug-fix 任何 tier / stage 独立触发

---

## 2. Per-feature 目录布局

### 2.1 Lite tier

```
features/<slug>/
├── state.md                  # 唯一权威状态（含 tier: lite）
├── feature-lite.md           # 一份文档 = 需求 + 设计 + 测试 + 任务 + 验收
├── review-1-议程.md          # gate 议程
├── review-1-checklist.md
├── review-1-会注.md
└── review-1-resolution.md
```

### 2.2 Standard / Full tier

```
features/<slug>/
├── state.md
├── requirements-vN.md        # stage 1
├── design-vN.md              # stage 3
├── test-design-vN.md         # stage 5
├── tasks-vN.md               # stage 7
├── acceptance-vN.md          # stage 9
├── review-{1,2,3}-*          # gates
└── ...

# 沉淀发布后：
.openspec/specs/<slug>/spec.md
```

slug 用 kebab-case。

---

## 3. State.md schema

YAML frontmatter + markdown body。**每次 stage 转换必须先更新 state.md，再继续**。

```yaml
---
slug: auth-refactor
title: 用户权限重构
started: 2026-07-13
owner: beta
tier: standard              # NEW v3: lite | standard | full
status: in_progress
current_stage: 03-feature-design
parallel_active: [03, 05]
openspec:
  archive:
    enabled: true
    path: .openspec/specs/auth-refactor/spec.md
    published_at: 2026-07-20
    capabilities: [requirements, feature-design, test-design]

stages:
  # Standard / Full tier — 9 stages 列表（略，见 v2）
  ...

# Lite tier 简化：仅 3 stages
# stages:
#   - id: 01-requirements-analysis    (实际：填 feature-lite.md)
#     status: completed
#     outputs: [feature-lite.md]
#   - id: 02-requirements-review
#     status: in_progress
#   - id: 09-acceptance-and-rollout
#     status: pending
---
```

---

## 4. Orchestrator routing logic

按以下优先级判定：

1. **Tier 选择触发**：「用什么 tier」「改用 lite」 → 锁定/改 tier（写 state.md.tier）
2. **明确转移**：「进入 stage X」 → 加载对应 stage 的行为（按 tier 变体）
3. **Bug fix 触发**：「fix bug」「开 ticket」 → 切到 bug-fix flow
4. **生成文档请求**：「生 XX 文档」 → 用当前 feature 的 state.md 上下文 + tier
5. **评审请求**：「做 XX 评审」 → 验证 user 提供议程/checklist/会注 → 调用 §6
6. **OpenSpec 发布请求**：「沉淀 .openspec」「出 spec.md」 → §14 publish
7. **继续 / 下一步**：读 state.md，根据 current_stage + parallel_active 建议下一动作
8. **状态查询**：「现在到哪」 → 输出 state.md 摘要

### 4.0 入口 tier 选择（new feature 触发时）

当 user 触发「新需求」类短语且无 state.md：

```
orch: 进入新需求。需要决定 tier。请告诉我：
      - Lite: 半天可做完的小工具 / 内部权限调整 / UI 修复
      - Standard: 中型业务功能（1-2 周）
      - Full: 大型跨团队 / 合规关键 / 需要 ADR
```

或者 self-detect（根据关键词）：
- 「小改」「调一下」「内部」「bug 走流程」 → 推荐 Lite
- 「新功能」「走 spec」 → 推荐 Standard
- 「跨团队」「大型」「要 ADR」「合规」 → 推荐 Full

User 可在确认前改主意，tier 锁后再改需 `/change-tier`。

---

## 5. Per-stage 操作（tier-aware）

### Stage 1: 01-requirements-analysis

**Lite tier**：
- 模板：`templates/lite/feature-lite.md`（**单文档**）
- 用户一次性填写 §1 Purpose + §2 Requirements (≤ 3 条) + §3 Acceptance + §4 Architecture (按需) + §5 Test Scenarios + §6 Tasks + §7 Rollback
- 退出：所有 § 必填字段填完；user 确认「提交评审」
- 后续：state.md update → stage 2 gate

**Standard tier**：
- 模板：`templates/requirements.md`（OpenSpec 风格完整版）
- 引导逐节填写 Purpose → Requirements → Scenarios → Acceptance → Risks
- 退出：所有 Requirements 配 Scenario；RFC keyword 标好

**Full tier**：Standard + ADR 关联（如有架构决策）+ 干系人对齐记录

### Stage 2: 02-requirements-review [GATE]

**三件套协议**（§6）跨 tier 一致，但内容简化度不同：

| 维度 | Lite gate | Standard gate | Full gate |
|---|---|---|---|
| 议程 | 5 min 紧凑 | 30 min | 60 min 含 pre-read |
| Checklist | 5 项核心 | 完整 7 节 | 完整 + cross-team 同步 |
| AI 合 resolution | 必做（反杜撰） | 必做 | 必做 + 多 reviewer 议程 track |

### Stage 3: 03-feature-design

**Lite tier**：✅ **跳过**（设计内容在 feature-lite.md §4）

**Standard tier**：
- 模板：`templates/feature-design.md`（**v3: 8 个 Architecture Requirements 改为适用性 checklist**）
- 模板顶部加：
  ```
  ## 2. Architecture Requirements
  > 适用性 checklist（按需勾）：
  > - [ ] Module Contract (API 契约)
  > - [ ] Data Integrity (事务)
  > - [ ] Idempotency (幂等)
  > - [ ] Performance (性能)
  > - [ ] Audit Logging (审计)
  > - [ ] Observability (可观测)
  > - [ ] Security (数据保护)
  > - [ ] Concurrency Control (并发)
  >
  > 勾选 applicable 项 → 写 Requirement 块；不勾的不写 Requirement 块 (≠ N/A 块)
  ```
- 退出：至少勾一项；勾选的都有 Scenario

**Full tier**：Standard + C4 图 / ADR 关联

### Stage 4: 04-design-review [GATE]

**Lite tier**：✅ **跳过**（gate 合并入 stage 2）

**Standard / Full tier**：gate 三件套正常

### Stage 5: 05-test-design

**Lite tier**：✅ **跳过**（test scenarios 在 feature-lite.md §5）

**Standard tier**：
- 模板：`templates/test-design.md`（OpenSpec 风格）
- Coverage Matrix + Test Requirements + Scenarios by Type

**Full tier**：Standard + 性能 / 安全 / 合规专项

### Stage 6: 06-test-review [GATE]

**Lite tier**：✅ **跳过**

**Standard / Full tier**：gate 三件套

### Stage 7: 07-development

**Lite tier**：✅ **跳过**（tasks 在 feature-lite.md §6）

**Standard tier**：
- 模板：`templates/tasks.md`

**Full tier**：Standard + RACI + 工时

### Stage 8: 08-testing

**任何 tier**：跟踪 task 进度；bug 走 bug-fix flow

### Stage 9: 09-acceptance + OpenSpec 发布

**Lite tier**：
- 模板：`templates/lite/feature-lite.md §7 Rollback + Acceptance`
- 验收 + OpenSpec 发布：单文档 → `.openspec/specs/<slug>/spec.md`

**Standard tier**：
- 模板：`templates/acceptance.md`（含 OpenSpec 发布准备 §7）
- 验收通过 → 自动切片到 `.openspec/specs/<slug>/spec.md`

**Full tier**：Standard + AB 测试报告 + 业务方签字

---

## 6. Gate 三件套协议

（不变 — 反杜撰铁律）

议程 + checklist + 会注 ← user 填；resolution ← AI 合成。
AI 严禁杜撰 reviewer 发言；缺项 `[待补充：需 XX 提供意见]` 占位。

---

## 7. Parallel execution

| Tier | Stage 关系 |
|---|---|
| Lite | 严格串行（feature-lite.md 单文档走到底）|
| Standard | 03 ⫽ 05 并行；04 ⫽ 06 可并行 |
| Full | Standard 并行 + 跨团队子项目独立推进 |

---

## 8. Customization

模板在 `templates/`，user 直接编辑，git 控制。
Method B (workspace override) 留 roadmap。

**Lite 模板简化设计**：Lite 用户如果发现 feature-lite.md 不够用，可升级到 Standard。state.md.tier 改 + 把内容拆分到标准模板。

---

## 9. Bug-fix shortcut

独立 flow：复现 → 根因 → 修复 → 回归 → 沉淀。
任何 tier / stage 触发，不阻塞主 flow。

---

## 10. Hard rules

1. AI 严禁杜撰 reviewer 意见 — §6
2. state.md 永远 source of truth
3. gate 不通过不前进（适用 tier 的 gate；Lite 只有 1 个 gate）
4. 并行分支独立追踪（Standard / Full；Lite 不适用）
5. 必填字段缺失必须问
6. bug-fix 不阻塞主 flow
7. OpenSpec 切片不可绕过 gate
8. **NEW v3**: tier 一旦锁定，非 owner 显式 `/change-tier` 不允许切换
9. **NEW v3**: Lite tier 切到 Standard 必须把 state.md.stages 重新初始化（不能 in-place 升级）

---

## 11. End-to-end example

### 11.1 Lite tier example（β 真实场景）

```
user: 开个新需求：管理后台增加「只读 admin」角色
orch: 进入新需求。半天内可完成的小工具？推荐 Lite tier。
      - Lite: 半天小工具 / 内部权限调整
      - Standard: 中型业务功能（1-2 周）
      - Full: 大型跨团队 / 合规关键
user: 用 Lite。
orch: 已创建 features/add-readonly-admin-role/，state.md (tier=lite, current_stage=01)。
      进 stage 1：用 templates/lite/feature-lite.md 一次性填完。

[Stage 1: user 填 feature-lite.md 一份文档，含 §1 Purpose + §2 Requirements + §4 Architecture + §5 Test Scenarios + §6 Tasks]

user: 填完了，做评审
orch: 进 stage 2 (Lite gate)。三件套：你来填议程 + checklist + 会注，我合 resolution。

[Stage 2 gate: 30 min meeting, 5 min AI handling, pass]

user: 验收
orch: Stage 9 (lite 合并 7+9)。触发 OpenSpec 切片 → .openspec/specs/add-readonly-admin-role/spec.md 发布。
      state.md status=done, openspec.archive.published_at 填值。
```

### 11.2 Standard tier example

（保留 v2 例子）

---

## 12. Versioning

- v1.0 (2026-07-13 17:09): 初版。9 stage + 3 gate + 并行 + 三件套 + state.md v1 + bug-fix。
- v2.0 (2026-07-13 17:25): SDD 对齐版。模板改 OpenSpec 风格 + OpenSpec 切片发布 + 反杜撰铁律。
- v3.0 (2026-07-13 17:50): **复杂度分层版**。
  - **NEW**: Tier System (Lite / Standard / Full)
  - **NEW**: `templates/lite/feature-lite.md` 单文档模板
  - **NEW**: Stage 3 模板去强制化 (8 个 Architecture Requirements 改适用性 checklist)
  - **NEW**: state.md 加 tier 字段
  - **NEW**: §17 Tier System / §18 Stage 3 去强制化 文档
  - **NEW**: hard rule #8/#9 (tier 锁定 + 不可 in-place 升级)

---

## 13. SDD 对齐

（不变 — SSOT / Delta / RFC / Scenarios 全 tier 一致）

Lite tier 也对齐：feature-lite.md §2 Requirements + Scenarios 仍 OpenSpec 风格；可切片到 `.openspec/specs/` 供外部读。

---

## 14. Stage 9 OpenSpec 切片发布

**任何 tier 触发**：stage 9 完整通过 → 自动（v3.1）/ 手动（v3 默认）切片。

**Lite tier 文件映射**：
- feature-lite.md 单一文档 → `.openspec/specs/<slug>/spec.md` 单 capability sections
- §2 Requirements → `## Requirements` + `### Requirement:` 多条
- §5 Test Scenarios → `## Requirements — Capability: test-design` + Scenario 块
- §4 Architecture (按需) → `## Requirements — Capability: architecture` (if applicable)

**Standard / Full tier**（不变）：多 capability sections 合并到一个 spec.md。

---

## 15. 对外协作

（不变 — OpenSpec CLI 标准命令）

---

## 16. Roadmap

**已实现（v3）**：
- [x] Tier System (Lite / Standard / Full)
- [x] Lite 单文档模板
- [x] Stage 3 模板去强制化
- [x] state.md 加 tier 字段

**v3.1 候**：
- [ ] 自动 OpenSpec publish（state.md status:done → trigger）
- [ ] Tier 之间升级工具（Lite → Standard 自动拆分 feature-lite.md 到标准模板）
- [ ] Delta markers 自动嵌入

**v4.0 候**：
- [ ] Method B workspace template override
- [ ] Approval 链 / Linear-Jira 接入

---

## 17. Tier System (NEW v3)

### 17.1 三档定义

| Tier | 适用 | stage 数 | gate 数 | 文档数 | 评审 ceremony |
|---|---|---|---|---|---|
| **Lite** | 半天内可完成；权限调整；UI 修复；内部小工具 | 3 (1 + 2 + 9) | 1 (stage 2) | 1 (`feature-lite.md`) | 1 次评审 (~30 min) |
| **Standard** | 1-2 周内中型业务功能 | 9 + 3 gate + 并行 | 3 (stage 2/4/6) | 5 (requirements/design/test/tasks/acceptance) | 3 次评审 (各 30 min) |
| **Full** | 大型跨团队；合规关键；需要架构决策记录 | Standard + ADR/C4 | Standard | Standard + ADR.md | Standard + 跨团队 |

### 17.2 何时用什么

```
Lite     → 1-2 天 / 5-10 人天以内 / 单团队 / 风险中等以下
Standard → 1-4 周 / 单团队 / 中等风险
Full     → 跨团队 / 涉及合规 / 需要持久架构决策
```

**默认 Standard**。除 Lite / Full 明确触发，Standard 都适用。

### 17.3 锁定 & 切换

- **锁定**：state.md 创建时 `tier:` 字段必须填，不可空
- **不切换**：中途中途随意切换会破坏文档连续性
- **强制切换**：只有 owner 显式说「`/change-tier lite → standard`」才允许
- **副作用**：Lite → Standard 升级需要重新初始化 state.md.stages（hard rule #9），不能 in-place

### 17.4 Tier 与简洁性的取舍

- Lite 的简洁**不**代表不专业 — 它仍然走完整的 SDD 对齐（SSOT / RFC keywords / Scenarios）+ OpenSpec 发布
- Lite 跳过的是「**固定不可跳的 stage 仪式**」，不是「spec 质量」
- Lite 也走 gate + 三件套 + 反杜撰铁律
- 适合 Beta 说的「太重了直接劝退」的解药

---

## 18. Stage 3 模板去强制化 (NEW v3)

### 之前（v2）的问题

`templates/feature-design.md` v2 强制 8 个 Architecture Requirements：
- Module Contract / Data Integrity / Idempotency / Performance / Audit Logging / Observability / Security / Concurrency Control

对小功能（半天小工具）来说，4 个常常不适用，得写 "N/A" 占位。
**这是 Beta 你说的"太重了劝退"** 的具体表现。

### 方案（v3）

`templates/feature-design.md` §2 改成 **适用性 checklist**：

```markdown
## 2. Architecture Requirements

> 📋 **适用性 checklist**：勾选本 feature 实际 applicable 的 requirements。
> 未勾的项目不需要写 "N/A" 块——直接不写。本质上把"模板决定写什么"改成"feature 决定写什么"。

适用性 checklist（按需勾）：
- [ ] Module Contract (API 暴露契约)
- [ ] Data Integrity (事务一致性)
- [ ] Idempotency (重试幂等)
- [ ] Performance (性能保证)
- [ ] Audit Logging (审计日志)
- [ ] Observability (可观测性)
- [ ] Security (数据保护)
- [ ] Concurrency Control (并发安全)

勾完 applicable 项后，对每个勾选项写一节 "### Requirement: <Name>" + Scenario。

> 默认建议勾选：Module Contract + Audit Logging + Observability（共 3 个最常用）。
> Lite tier 完全跳过本节（设计在 feature-lite.md §4 内）。
```

### 不勾项 vs N/A 块

| 写法 | 含义 | 推荐 |
|---|---|---|
| 不勾、不写 | "这个 feature 不需要这个维度" | ✅ v3 标准 |
| 勾、写 Requirement + Scenario: N/A | "本 feature 有这个维度但无要求" | ✅ 显式表达 |
| 勾、不写 Requirement 块 | 无效状态 | ❌ checker warning |

Orchestrator 在 stage 3 退出检查时，验证 "勾选项都对应有 Requirement + Scenario 块"；未勾的不报缺失。

---

## 19. 内部团队引入指南（v3 更新）

1. **第一周**：推荐所有人用 Lite 试小功能，培养习惯
2. **第二周起**：中型 feature 走 Standard，逐步熟悉 9 stage + 3 gate
3. **跨团队 / 合规项目**：走 Full，产 ADR
4. **`/change-tier`：跨 tier 移动用**；Lite → Standard 升级需要拆分文档

## 20. Tier 选择的实操问题（FAQ）

Q: 半天能做完但涉及合规？ → Standard（合规提升 priority）
Q: 1 周能做完但很安全相关？ → Standard（security 是深度检查维度）
Q: 我不确定？ → 默认 Standard（保守取）
Q: 单文档 Lite 已经超过 100 行？ → 升 Standard（Lite 不够表达）

---

参考：
- `references/our-sdd-guide.md` — 对内 SDD 范式指南（v3 更新 tier 部分）
- `references/openSpec-integration.md` — OpenSpec 切片规则（v3 加 Lite tier 切片规则）
