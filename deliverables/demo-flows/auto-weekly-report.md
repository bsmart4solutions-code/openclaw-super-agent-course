# Demo Flow · 自动周报流水线

## 目标
- 每日/每周自动总结 memory、任务与执行结果。
- 将报告发送到邮箱、Discord DM 或 Notion 数据库。

## 流程
```
HEARTBEAT / cron
  → run scripts/daily-evolution.py
      → memory_search + logs 聚合
      → LLM 生成 structured summary (JSON)
      → formatter 输出 Markdown / Email / Notion blocks
  → message/send 推送给目标渠道
```

## 关键组件
1. `scripts/daily-evolution.py`
   - 读取 `memory/<date>.md`、`logs/evolution/*.log`。
   - Prompt 模板位于 `templates/report-template.md`。
2. Formatter
   - Markdown：用于 Discord、Notion。
   - Email：通过 `smtp-cli` 或 Gmail API。
3. 调度
   - 建议每日 22:00、每周一 08:00 发送。

## 配置参数
- `REPORT_LOCALE=zh-CN`（可选 en-US）。
- `INCLUDE_TASKS=true` 控制是否附带未完成任务。
- `SUMMARY_MODEL=openai/gpt-5.1` 等。

## 验收标准
- 报告包含：关键进展、阻塞、Next Steps、提醒。
- 可回溯：每条摘要都附 `Source: memory/YYYY-MM-DD.md#Lx-Ly`。
- 失败自动重试（推荐在脚本内加入 3 次退避）。

## 衍生玩法
- 与 `smart-backup` 联动，附件包含最新 tar.gz。
- 作为客户汇报模板，直接发送给甲方。