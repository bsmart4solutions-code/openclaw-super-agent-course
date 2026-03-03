# Demo Flow · Discord 智能客服 Agent

## 目标
- 监听 `#❓help-desk` 频道，将问题自动归类并回复。
- 将复杂问题同步到工单系统（Notion / Linear）。
- 每日生成课堂纪要，推送到 `#📚course-content`。

## 架构
```
Discord Event → OpenClaw session → (Intent Router)
  ├─ FAQ: 调用 knowledge base → 回复 → 记录 memory
  ├─ Incident: 创建工单 → 通知 TA
  └─ Sales: 推送私教/套餐信息 → DM 学员
```

## 关键步骤
1. 注册 Discord Bot，授予 `Message Content` 权限。
2. 在 OpenClaw 中配置 `nodes message` 推送，监听指定频道。
3. 使用 `memory_search` 索引历史问题，提升回答准确度。
4. 复杂问题调用外部 API：`gh issue create` 或 Notion API。
5. 每日 21:00 运行 `scripts/discord-daily-digest.py`，汇总问题。

## 配置样例
- `.env`：`DISCORD_BOT_TOKEN`, `NOTION_API_KEY`, `LINEAR_API_KEY`。
- `skills/discord-helpdesk/SKILL.md`：定义 bot 监听与 triage 逻辑。

## 成功指标
- 平均响应时间 < 1 分钟。
- 80% 问题由 FAQ 自助解决。
- 每日纪要自动发送，无需人工整理。

## 拓展
- 添加情绪分析，标记紧急工单。
- 与支付系统联动，自动发送折扣码。