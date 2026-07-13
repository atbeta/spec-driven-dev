---
template: requirements
stage: 01-requirements-analysis
spec_format: openSpec-style
tiers: [standard, full]
version: 3.0
---

# [Feature 标题] — 需求规格说明 v0.0

> SDD 对齐：OpenSpec 风格（`### Requirement:` + `#### Scenario:` + SHALL/SHOULD/MAY）
> **Lite tier 用户**：请用 `templates/lite/feature-lite.md` 一份文档走完，不要用本模板。
> 发布：stage 9 验收后切片到 `.openspec/specs/<slug>/spec.md`（参见 `references/openSpec-integration.md`）

## 0. 元信息
- Feature slug：[必填]
- Owner：[必填]
- 最后更新：[必填]
- 关联上游需求（若有）：
- 业务方 / 干系人：

## 1. Purpose [必填]

[一段话：领域 + 目标用户 + 解决的核心问题。读这段应能答"这是什么 / 给谁用 / 解决什么"]

## 2. Requirements [必填 — 建议 ≤ 6 条，超出请评估升 Full tier]

### Requirement: FR-1 — [一句话需求名]

The system SHALL [动词 + 业务能力]，具体口径：[量化说明]。

#### Scenario: 主流程

- GIVEN [前置条件]
- WHEN [操作]
- THEN [预期]
- AND [附加可选]

#### Scenario: 边界 — ...

- GIVEN ...
- WHEN ...
- THEN ...

#### Scenario: 异常 — ...

- ...

### Requirement: FR-2 — ...

### Requirement: NFR-1 — 性能

The system SHALL respond to [操作] within [Xms] at P99 under [并发量] load。

#### Scenario: ...

## 3. Non-Functional Requirements [按需]

（非性能性的需求：合规 / 可观测 / 兼容性 / 安全等）

## 4. Acceptance Criteria [必填]

- **业务效果验收**（量化）：
  - [ ] 指标达成：[量化口径]
- **验收测试覆盖**：
  - [ ] P0 100% 覆盖
  - [ ] P1 ≥ X% 覆盖
- **UAT 参与方 & 节奏**：

## 5. Dependencies & Risks [必填]

- **跨团队依赖**：[团队 / 系统 / 接口]
- **技术风险**：
- **时间风险**：
- **回滚方案**（上线场景）：

## 6. 附录（按需）

- 竞品参考 / 业内实践：
- 原型 / 设计稿：
- 术语表：
