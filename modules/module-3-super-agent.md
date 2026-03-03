# 模块 3 · 打造 Super Agent（60 min）

## 学习成果
- 设计模型池 JSON、会话路由规则、通知策略。
- 熟悉技能调用链、任务路由与权限控制。
- 掌握常见 Debug 方法，快速定位技能或 CLI 报错。

## 课程结构
1. **模型池 & 路由**（15 min）
   - 深入 `config/model-pools.json`：任务标签、优先模型、fallback。
   - `config/session-routing.md`：基于渠道/任务切换模型的示例。
2. **技能扩展**（15 min）
   - 使用 `skill-creator` 初始化自定义技能。
   - 演示 weather → github → 自定义脚本的多技能链调用。
3. **通知与权限**（10 min）
   - `nodes`、`message`、`browser` 工具最佳实践。
   - 如何为敏感操作添加确认（例如自动发推）。
4. **Debug Playbook**（10 min）
   - `openclaw logs tail`、`logs/daemon/*.log` 解析。
   - 常见错误：权限、路径、模型超限、内存不可读。
5. **实战任务排程**（10 min）
   - 以“模型健康巡检”脚本为例，讲解输入/输出验证。

## 辅助素材
- `templates/model-pools.sample.json`
- `templates/session-routing.sample.md`
- `debug-checklist.md`

## 作业
- 设计一个新的任务路由场景（如 WhatsApp 客服），提交 JSON + 说明。