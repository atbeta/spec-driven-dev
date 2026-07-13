---
template: feature-lite
tier: lite
purpose: 单文档贯穿 Lite tier 全部 stage (1 + 9 合并)
version: 1.0
---

# [Feature 标题] — Lite Feature Sheet v0.0

> 🎯 **Lite tier**：半天内可完成的小工具 / 内部权限调整 / UI 修复。
> 一份文档走完 需求 → 设计骨架 → 测试场景 → 任务 → 验收。
> 评审阶段见 `review-1-*.md` 三件套。
>
> **填写原则**：
> - 必填章节：§0 元信息 / §1 Purpose / §2 Requirements / §3 Acceptance
> - §4/§5/§6/§7 按需填；不适用直接不写，不写 "N/A"
> - 上限：§2 Requirements ≤ 3 条（超过请升 Standard tier）
> - SDD 对齐：§2 Requirements + Scenarios 用 OpenSpec 风格（RFC 2119 + GIVEN/WHEN/THEN）

## 0. 元信息 [必填]
- Feature slug：[kebab-case]
- Owner：[必填]
- Tier：lite
- 最后更新：[日期]
- 关联上游需求（若有）：

## 1. Purpose [必填]

[一段话：领域 + 目标用户 + 解决的核心问题]

## 2. Requirements [必填]

### Requirement: FR-1 — [一句话需求名]

The system SHALL/SHOULD/MAY [动词 + 能力]，[量化口径]。

#### Scenario: [场景名]

- GIVEN [前置条件]
- WHEN [操作]
- THEN [预期]
- AND [附加可选]

#### Scenario: [另一场景名]

- ...

### Requirement: FR-2 — [...]

...

## 3. Acceptance Criteria [必填]

- **业务效果**：
  - [ ] [量化口径 1]
  - [ ] [量化口径 2]
- **测试覆盖**：
  - [ ] [关键场景 N 个]

## 4. Architecture（按需 — 适用项才写）

> Lite tier 简化版。**只列本 feature 实际涉及的维度**。标准 tier 见 `feature-design.md`。

### Requirement: Module Contract（如适用）

The system SHALL expose [API/UI/接口] ...

#### Scenario: ...

### Requirement: Audit Logging（如适用）
### Requirement: Data Integrity（如适用）
### Requirement: Performance（如适用）
### Requirement: Observability（如适用）

## 5. Test Scenarios（按需）

### 主流程
- [Scenario 1] ...
- [Scenario 2] ...

### 异常分支
- [边界/异常场景] ...

### 覆盖矩阵（粗粒度）
| 需求编号 | 测试类型 | 用例数 | 优先级 |
|---------|---------|--------|--------|
| FR-1 | E2E / 集成 / 手工 | N | P0/P1 |

## 6. Tasks [Lite 通常必填]

| ID | 描述 | 负责 | 工时 | 状态 |
|----|------|------|------|------|
| T-1 | | | | pending |
| T-2 | | | | pending |

## 7. Rollback & Rollout

- **回滚方案**：[具体步骤 / 触发条件]
- **灰度策略**：全量 / 比例灰度
- **上线 checklist**：
  - [ ] 配置项 ready
  - [ ] 文档 / 培训 ready
  - [ ] 业务方 OK

## 8. 附录
- 关联 Issue / PR：
- 备注：
