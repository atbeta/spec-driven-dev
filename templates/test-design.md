---
template: test-design
stage: 05-test-design
spec_format: openSpec-style
tiers: [standard, full]
version: 3.0
---

# [Feature 标题] — 测试设计 v0.0

> SDD 对齐：测试 Requirements + Scenarios + RFC 2119
> **Lite tier 用户**：测试场景在 `templates/lite/feature-lite.md §5`。
> 发布：stage 9 验收后切片到 `.openspec/specs/<slug>/spec.md` 的 `test-design` capability。

## 0. 元信息
- Feature slug：
- 对应需求文档：
- 对应特性设计（若有）：
- 测试 owner：
- 关联 reviewers：

## 1. Purpose [必填]

[测试策略总览：测试层级、覆盖目标、自动化比例、工具栈、CI 集成点]

## 2. Coverage Matrix [必填]

| 需求编号 | 测试类型 | 用例数 | 优先级 | 自动化 |
|----------|----------|--------|--------|--------|
| FR-1     | 单元     | 3      | P0     | 是     |
| FR-1     | 集成     | 2      | P0     | 是     |
| FR-1     | E2E      | 1      | P0     | 是     |
| FR-2     | 手工     | 2      | P1     | 否     |
| NFR-1    | 性能压测 | 1      | P0     | 是     |

## 3. Test Requirements

### Requirement: Unit Coverage

The test suite SHALL cover [X%] line / [Y%] branch on the new modules。

#### Scenario: ...

### Requirement: Integration Tests
### Requirement: E2E Critical Path
### Requirement: Performance Test
### Requirement: Security Scan
### Requirement: Compatibility Matrix

(每条按 OpenSpec Requirement + Scenario 格式)

## 4. Test Scenarios by Type

### 4.1 主流程

### 4.2 异常分支

### 4.3 非功能

## 5. Environment & Data

- 测试环境：
- 测试数据构造：
- 数据隔离：
- 隐私保护：

## 6. Regression Strategy

- 回归范围：
- 灰度监控：
- 回滚触发条件：

## 7. Defect Flow

(P0 bug 走 bug-fix shortcut)
