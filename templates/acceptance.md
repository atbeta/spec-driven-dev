---
template: acceptance
stage: 09-acceptance
tiers: [standard, full]
version: 1.0
---

# [需求名称] 验收 v0.0

> **Lite tier**：验收在 `templates/lite/feature-lite.md §7 + §3 Acceptance`。

## 0. 元信息
- Feature slug / 实施周期 / 验收参与人 / 工时对比

## 1. 业务验收 [必填]
- [ ] FR-1: ...

## 2. 技术验收 [必填]
- [ ] 测试覆盖率 ≥ X%
- [ ] 性能基线达成
- [ ] 安全扫描通过
- [ ] 监控告警到位

## 3. 非功能验收 [必填]
- [ ] 可用性 / 灰度 / 合规

## 4. 上线决策
✅ 上线 / ⚠️ 部分上线 / ❌ 暂缓

## 5. 回滚预案

## 6. 上线 checklist [必填]
- [ ] 配置项 ready
- [ ] 数据迁移 ready
- [ ] 文档 ready
- [ ] 客服 / 支持 ready
- [ ] 业务方 OK

## 7. OpenSpec 发布准备 [必填]
- [ ] 验证 spec 文档 v1.0
- [ ] 验证所有 Requirements 配 ≥1 Scenario
- [ ] 验证 RFC 2119 keyword
- [ ] 切片目标：`.openspec/specs/<slug>/spec.md`

## 8. 后续改进
