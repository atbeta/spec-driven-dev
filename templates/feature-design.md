---
template: feature-design
stage: 03-feature-design
spec_format: openSpec-style
tiers: [standard, full]
version: 3.0
---

# [Feature 标题] — 特性设计 v0.0

> SDD 对齐：技术 Requirements + Scenarios + RFC 2119
> **v3 简化**：§2 改为适用性 checklist，按需勾选；不勾的不写 Requirement 块
> 发布：stage 9 验收后切片到 `.openspec/specs/<slug>/spec.md` 的 `feature-design` capability。

## 0. 元信息
- Feature slug：
- 对应需求文档：
- 设计 owner：
- 关联 reviewers：

## 1. Purpose [必填]

[一段话：技术架构总览 + 关键决策点 + 为什么这么设计]

## 2. Architecture Requirements

> 📋 **适用性 checklist**（**v3 新**）：勾选本 feature 实际 applicable 的 requirements。
> 未勾项**不写** Requirement 块（**不要写 "N/A" 占位**）。feature 决定写什么，不是模板决定。
>
> 默认建议勾：Module Contract / Audit Logging / Observability（最常用的 3 个）。
>
> - [ ] Module Contract (API 暴露契约)
> - [ ] Data Integrity (事务一致性)
> - [ ] Idempotency (重试幂等)
> - [ ] Performance (性能保证)
> - [ ] Audit Logging (审计日志)
> - [ ] Observability (可观测性)
> - [ ] Security (数据保护)
> - [ ] Concurrency Control (并发安全)
>
> 勾完 applicable 后，对每个勾选项写一节 "### Requirement: <Name>" + ≥1 Scenario。

### Requirement: Module Contract — [具体描述]

The system SHALL [动作]，[合同细节]。

#### Scenario: [场景名]

- GIVEN [前置]
- WHEN [操作]
- THEN [预期]
- AND [附加]

#### Scenario: ...

### Requirement: Audit Logging — ...

The system MUST 写 audit log 含 [字段]。

#### Scenario: ...

### Requirement: Observability — ...

The system SHALL emit [metric]。

#### Scenario: ...

(其他勾选的 Requirement 按同样格式展开)

## 3. Data Model & Schema [按需]

- 核心表 / schema 描述（含索引）：
- 缓存策略：
- 数据生命周期：
- 加密 / 脱敏方案：

## 4. Cross-cutting Concerns（按需）

### Requirement: Compliance — 合规

（如有 GDPR / 等保 / 数据出境等要求）

## 5. Risk & Rollback [必填]

- 已知风险：
- 回滚预案（含触发条件 / 步骤 / 验证）：
- 灰度策略（比例 / 监控 / 调整规则）：

## 6. 文档 & 交付物（按需）

- API 文档：
- Runbook：
- 培训材料：
