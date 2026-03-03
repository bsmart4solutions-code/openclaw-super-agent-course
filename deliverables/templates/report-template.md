# 每日/每周自动化报告模板

```
## 📅 日期: {{date}}
## 🎯 关键成果
- {{highlight_1}}
- {{highlight_2}}

## ⚠️ 阻塞 / 需要关注
1. {{blocker}} — Owner: {{owner}}

## ✅ 已完成任务
{{#tasks_done}}
- {{title}} (Source: {{source}})
{{/tasks_done}}

## 🔜 下一步计划
- {{next_action_1}}
- {{next_action_2}}

## 🧠 记忆引用
{{#memory_refs}}
- {{summary}} (Source: {{path}}#L{{line}})
{{/memory_refs}}
```

> 可通过 Jinja2、Mustache 或自定义模板系统渲染。