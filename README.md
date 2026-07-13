# spec-driven-dev

> AI-native spec-driven development orchestrator, tuned for Chinese enterprise workflows.

**The problem we solve**: most SDD tools (OpenSpec, GitHub Spec Kit, AWS Kiro) assume *fluid ordering* — change spec as you learn. Chinese enterprise teams work the opposite way — *explicit gates* with formal review meetings (需求串讲 / 反串讲 / 评审). Both are valid. **This skill bridges them**: corporate discipline on top, SDD ecosystem underneath.

## What you get

- **3-tier system** (Lite / Standard / Full) — pick the right ceremony for your feature size
- **9-stage + 3-gate workflow** with explicit review gates (需求评审 / 设计评审 / 测试评审)
- **Three-piece review protocol** — 议程 + checklist + 会注 (you fill) → AI synthesizes **resolution** (no fabrication)
- **Parallel design stages** — feature design ⫽ test design, then design review ⫽ test review
- **OpenSpec-compatible spec format** — `### Requirement:` + `#### Scenario:` + RFC 2119 keywords
- **Per-feature state.md** — single source of truth for stage progress + review decisions
- **Bug-fix shortcut** — independent lightweight flow for hot issues
- **Stage 9 OpenSpec publish** — auto-publishes your accepted spec to `.openspec/specs/` for cross-org collaboration

## Install

This is an [OpenClaw](https://github.com/openclaw/openclaw) Skill Workshop skill.

```bash
# from inside OpenClaw
skill install spec-driven-dev
```

Or apply directly from this repo's `SKILL.md`.

## Tier quick-reference

| Tier | When | Stages | Gates | Time |
|---|---|---|---|---|
| **Lite** | 半天小工具 / 内部权限 / UI 修复 | 3 | 1 | ~45 min ceremony |
| **Standard** | 1-2 周中型业务功能 | 9 + 并行 | 3 | ~3 hours ceremony |
| **Full** | 大型跨团队 / 合规关键 / 需要 ADR | Standard + ADR | Standard | Standard + 跨团队 |

**Default is Standard**. Pick Lite for small fixes; Full when you need architecture decision records.

See [`SKILL.md`](./SKILL.md) for the full operational manual.

## Usage

Trigger phrases (any activates the skill):

```
"开个新需求：XX"        → tier 询问 (Lite / Standard / Full)
"走 spec 流程"          → 同上
"做需求评审 / 设计评审 / 测试评审"  → 进入对应 gate
"fix bug / 开 ticket"   → 切到 bug-fix shortcut
"沉淀到 .openspec/specs/"  → stage 9 OpenSpec 切片
"现在到哪一步了"        → 状态查询
```

After installing, run your OpenClaw agent and say e.g.:

```
开个新需求：管理后台增加「只读 admin」角色
```

The agent will ask which tier, then walk you through.

## File structure

```
.
├── SKILL.md                          # Orchestrator (read this first)
├── templates/                        # Per-stage templates
│   ├── lite/feature-lite.md          # Lite tier single-doc template
│   ├── requirements.md               # Standard tier
│   ├── feature-design.md             # Standard tier (Stage 3 with applicability checklist)
│   ├── test-design.md                # Standard tier
│   ├── tasks.md
│   ├── acceptance.md
│   ├── bug-fix.md
│   └── review-{agenda,checklist,resolution}.md
├── examples/
│   ├── state.example.md              # Lite state.md
│   └── state-standard.example.md     # Standard state.md
└── references/
    ├── our-sdd-guide.md              # Internal SDD guide (新员工 / 外包 / 跨团队)
    └── openSpec-integration.md       # Stage 9 OpenSpec publish rules
```

## Three-piece review protocol (反杜撰铁律)

Every gate follows the same protocol:

1. **You** fill 议程 (agenda), checklist, 会注 (raw meeting notes)
2. **AI** synthesizes `review-X-resolution.md` from those inputs
3. **AI never fabricates reviewer opinions** — missing items get `[待补充：需 XX 提供意见]` placeholder

This is the hardest rule to honor and the most important. Without it, AI-generated resolutions become plausible-sounding fiction that bypass your review discipline.

## OpenSpec compatibility

Your accepted spec (stage 9) auto-publishes to `.openspec/specs/<feature>/spec.md` in OpenSpec markdown format. External collaborators can use the standard OpenSpec CLI:

```bash
openspec list
openspec show <feature>
openspec validate <feature> --strict
```

See [`references/openSpec-integration.md`](./references/openSpec-integration.md) for the publish algorithm.

## Why this exists

Internal motivation: most SDD tools assume solo/fluid iteration. Chinese enterprise dev assumes team/ceremony. We built this to keep the discipline of explicit gates (需求串讲 / 反串讲 / 评审) while inheriting everything SDD gives us (SSOT / Delta / RFC 2119 / Scenarios / OpenSpec ecosystem).

If your team runs differently — adapt the templates in `templates/`. The skill's stage flow (9 stages + 3 gates) is opinionated; the document formats are customizable.

## Contributing

Issues and PRs welcome. Major design changes should go through [OpenClaw Skill Workshop](https://github.com/openclaw/openclaw) so we can review + apply across the ecosystem.

## License

MIT — see [`LICENSE`](./LICENSE).