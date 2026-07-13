# 我们公司的 Spec-Driven Development 范式

> 给：新员工 / 外包 / 跨团队协作者
> 对齐对象：OpenSpec、Spec Kit、BMAD、Kiro 等业内 SDD 流派
> 版本：v3.0 (2026-07-13)

## 一句话定义

我们在做 **SDD (Spec-Driven Development)**，用**公司自己定制的 tiered 9 阶段流程**承载。
- **Lite**: 半天小工具 / 内部权限调整，单文档走完
- **Standard**: 1-2 周中型业务功能，9 stage + 3 gate
- **Full**: 跨团队 / 合规关键 / 需 ADR

对外兼容 SDD 哲学 + OpenSpec 文档规范，对内保留企业级 gate 与并行。

## 三档 tier

| Tier | 适用 | stage | gate | 文档 | 仪式时间 |
|---|---|---|---|---|---|
| Lite | 半天小工具 / 内部权限 / UI 修复 | 3 | 1 | 1 (`feature-lite.md`) | ~45 min + 实跑 |
| Standard | 1-2 周中型 | 9 + 并行 | 3 | 5（requirements/design/test/tasks/acceptance） | ~3 小时 + 实跑 |
| Full | 跨团队 / 合规 / ADR | Standard + ADR | Standard | Standard + ADR.md | Standard + 跨团队 |

**默认 Standard**。除非明确 Lite / Full。

## 共同 SDD 哲学

四件套：SSOT / Delta / RFC 2119 / Scenarios。所有 tier 都对齐——只是 Lite 把这些浓缩到一个文档。

## 工作流（Standard tier）

```
需求分析 ─→ 评审 ─→ 特性设计 ─→ 评审 ─→ 开发 ─→ 测试 ─→ 验收 → OpenSpec 发布
                     测试设计 ─→ 评审 ─↗
```

## 工作流（Lite tier）

```
需求 (单文档) ─→ 评审 ─→ 验收 + OpenSpec 发布
   feature-lite.md 一份走完
```

## spec 文档长什么样

```markdown
# <Feature Title> Specification

## Purpose
## Requirements

### Requirement: <Name>
The system SHALL/SHOULD/MAY ...

#### Scenario: <Name>
- GIVEN ...
- WHEN ...
- THEN ...
- AND ...
```

## 三件套评审（任何 tier）

- **议程**（参与人 + 时长 + 重点议题）
- **checklist**（业务/技术/测试/合规 4 维度自检）
- **会注**（会议原始记录）
- AI 综合会注 → **resolution**（含决议 + 行动项）

**反杜撰铁律**：AI 只能合成 user 提供的会注内容；缺 reviewer 意见用 `[待补充：需 XX 提供意见]` 占位。

## 目录布局

### Lite
```
features/<slug>/
├── state.md (含 tier: lite)
├── feature-lite.md
└── review-1-*  (议程/checklist/会注/resolution)
```

### Standard / Full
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
```

## 跟 OpenSpec 的对应关系

| 我们 | OpenSpec 等价 |
|---|---|
| `requirements.md` | capability: `requirements` |
| `design.md` | capability: `feature-design` |
| `test-design.md` | capability: `test-design` |
| `feature-lite.md` (Lite) | 多 capabilities in single file |
| 三件套 gate | OpenSpec validate + 我们的扩展 |
| stage 9 验收 | OpenSpec archive |

## 跨组织 / 外包用法

发布路径 `.openspec/specs/<feature>/spec.md`。外包可读：
```bash
openspec list
openspec show <feature>
openspec validate <feature> --strict
```

## 什么时候用什么 tier？

| 场景 | Tier |
|---|---|
| 半天内搞定的小工具、内部权限、UI 修复 | **Lite** |
| 1-2 周中型业务功能 | **Standard**（默认） |
| 跨团队 / 合规关键 / 需要架构决策 | **Full** |

## Stage 3 简化：Architecture Requirements 适用性 checklist

`templates/feature-design.md` §2 v3 起改为：
- 顶部列 8 个 Architecture Requirements（Module Contract / Data Integrity / Idempotency / Performance / Audit Logging / Observability / Security / Concurrency Control）
- 按需勾选 applicable 项
- 不勾的不写 Requirement 块（不必写 "N/A"）
- feature 决定写什么，不是模板决定

## 版本
- v1.0 (2026-07-13 17:09): 初版
- v2.0 (2026-07-13 17:25): SDD 对齐版
- v3.0 (2026-07-13 17:50): Tier 系统 + Stage 3 去强制化

## 反馈
提 issue 给 skill 维护方。
