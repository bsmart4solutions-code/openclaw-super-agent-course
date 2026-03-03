# 模块 4 · 自动化案例实战（40 min）

本模块交付两条可立即上线的流水线：Discord 智能客服与自动周报。

## 实战 A：Discord 智能客服
- **目标**：监听 `#help-desk`，自动分类提问，调用 FAQ/工单系统回复并生成日报。
- **流程**：
  1. Discord Bot Webhook → OpenClaw session
  2. 识别意图（常见问题/故障/付费咨询）
  3. 回复或创建工单（Notion/Linear）
  4. 写入 `memory/YYYY-MM-DD.md` 供日报使用
- **交付物**：
  - `deliverables/demo-flows/discord-support-agent.md`
  - FAQ 模板、自动回复脚本、权限配置表

## 实战 B：自动周报流水线
- **目标**：每天提取 memory/日志 → 汇总 → 邮件或 Discord DM。
- **流程**：
  1. HEARTBEAT 触发 → `daily-evolution.py`
  2. 调用模型压缩 memory → 生成日报 JSON
  3. 格式化输出（Markdown + 邮件模板）
  4. 可选推送至 Newsletter/Notion
- **交付物**：
  - `deliverables/demo-flows/auto-weekly-report.md`
  - `templates/report-template.md`

## 授课建议
- 先展示最终产物（实际 Discord 机器人 & 每日邮件），再拆流程。
- 鼓励学员把自己的业务需求映射到流程图，课后上传。

## 作业
- 任选一条流水线，完成配置并在 Discord `#🛠️build-lab` 分享截图 + 配置摘要。