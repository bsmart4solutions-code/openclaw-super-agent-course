# 模块 1 · OpenClaw 核心概念（30 min）

## 学习成果
- 理解 AGENTS / SOUL / MEMORY / HEARTBEAT 的分层职责。
- 学会依据任务挑选技能，理解路线图与常见坑。
- 了解模型池（model pools）与 session routing 的策略差异。

## 讲解结构
1. **架构 Overview**（10 min）
   - 控制平面：OpenClaw CLI、skills、cron。
   - 数据平面：workspace、memory、logs、backups。
2. **技能体系**（8 min）
   - 读取 `skills/` 目录，示例调用 `weather`、`github`。
   - 如何创建自定义技能（skill-creator）。
3. **记忆机制**（6 min）
   - `memory/YYYY-MM-DD.md` 与 `MEMORY.md` 的分工。
   - 何时写入、如何引用来源（Source: path#line）。
4. **模型池策略**（6 min）
   - `config/model-pools.json` 示例：任务、优先级、fallback。
   - 成本控制 vs 延迟 vs 质量的权衡。

## 可视化材料
- 心智图（Mermaid）：`architecture.mmd`。
- Cheat Sheet：快捷命令 + 常见报错处理。

## 互动
- 现场问答 5 个问题，整理到 `modules/module-1-foundations.md#faq`（课后更新）。