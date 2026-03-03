# Session Routing Sample

| 触发条件 | 模型池 | 备注 |
| --- | --- | --- |
| Telegram / 个人 DM | `default` | 日常助手对话 |
| Discord `#❓help-desk` | `automation` | 高置信度回答，附知识库 |
| Model Health / Smart Backup | `heartbeat` | 低温度，强调准确输出 |
| GitHub Ops（issues/pr） | `automation` | 需要 `github` 技能 + 较长上下文 |

## 规则示例
```json
[
  {
    "match": {"channel": "telegram"},
    "pool": "default"
  },
  {
    "match": {"discord_channel": "help-desk"},
    "pool": "automation",
    "skills": ["github", "browser"],
    "rateLimit": "20/min"
  }
]
```
