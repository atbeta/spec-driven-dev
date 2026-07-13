# OpenSpec Integration — Stage 9 Publish Rules

> spec-driven-dev skill → OpenSpec spec tree 的转换规则。
> 任何 tier 触发（Lite / Standard / Full）。

## 整体策略

```
# Standard / Full
features/<slug>/
├── requirements-v0.1.md        ──┐
├── design-v0.1.md              ──┼─→ .openspec/specs/<slug>/spec.md
├── test-design-v0.1.md         ──┘
└── state.md                     ──→ state.md.openspec.archive 字段填值

# Lite
features/<slug>/
├── feature-lite.md              ──→ .openspec/specs/<slug>/spec.md (单 capability sections 切片)
└── state.md
```

## Lite tier 切片规则

`feature-lite.md` 单文档 → `.openspec/specs/<slug>/spec.md`：

```markdown
# <Feature> Specification

## Purpose
[feature-lite.md §1]

## Requirements — Capability: requirements
[feature-lite.md §2 Requirements + Scenarios]

## Requirements — Capability: architecture
[feature-lite.md §4 Architecture（按需）]

## Requirements — Capability: test-design
[feature-lite.md §5 Test Scenarios]
```

`Acceptance / Tasks / Rollback` 不进 spec.md（操作性质，不属于 system behavior）。

## Standard / Full tier 切片

多 capability sections 在一个 spec.md：
- Purpose
- Requirements — Capability: requirements (from stage 1)
- Requirements — Capability: feature-design (from stage 3)
- Requirements — Capability: test-design (from stage 5)

## 字段映射（任何 tier）

| 我们的文档 | OpenSpec 输出 |
|---|---|
| `## 0. 元信息` | 删除 |
| `## 1. Purpose` | `## Purpose` |
| `### Requirement: FR-1` | 原样保留 |
| `#### Scenario: ...` | 原样保留 |
| `## Acceptance` | 综合到每个 Requirement 的 Scenario 或单独 ## Acceptance |

## 触发方式

**手动（v3 默认）**：stage 9 完成 → orchestrator 询问「要切片吗？」yes 切片。

**自动（v3.1）**：state.md `status: done` + tier 锁定 → 触发。

## 不可绕过

OpenSpec 发布必须在 stage 9 完整通过后触发（hard rule #7）。

## 版本
- v3.0 (2026-07-13): 加 Lite tier 切片规则。

## Roadmap
- v3.1: 自动 publish 脚本
- v3.2: delta markers 自动嵌入
