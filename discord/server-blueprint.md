# Discord 课程交付 Blueprint

## 频道结构
1. `#🚀start-here`：欢迎帖、课程简介、资料链接、优惠券。
2. `#📚course-content`：固定本仓库/Notion/录播链接。
3. `#🛠️build-lab`：学员实战分享，鼓励贴截图 + 配置。
4. `#❓help-desk`：提问区，强制使用线程 + 标签（`install`/`debug`/`biz`）。
5. `#📣announcements`：系统通知、折扣、活动提醒。
6. `Voice Stage` / `Stage Channel`：直播课堂；自动录制。
7. `Private Instructor Lounge`：讲师+TA 内部沟通。

## 角色与权限
- `Instructor`：完全管理、开直播权限。
- `TA`：管理线程、移动消息、协助答疑。
- `Students`：访问全部教学频道。
- `Early Access`：预售学员，解锁额外赠品。
- 使用 Membership Screening + 自定义表单收集邮箱/支付凭证。

## 自动化
- OpenClaw Bot：
  - 监听 `#help-desk`，归档问题到 Notion。
  - 每日 23:00 发送课堂纪要。
  - 课程开始前 30min 自动提醒。
- Discord Event → `scripts/discord-daily-digest.py` → Smart Backup。

## 运营节奏
- Day -3：发布 welcome teaser（含 demo 视频）。
- Day 0：主课直播；直播结束 30 min 内推送 replay + 作业。
- Day +2：办公时/AMA，鼓励学员分享成果。
- Day +7：成果展 + upsell（代部署 / 私教）。

## 模板
- 欢迎帖 `templates/welcome-post.md`
- 规则 `templates/rules.md`
- 自动回复 `templates/auto-response.md`

> 所有模板可放在 `discord/templates/` 目录，方便复制粘贴。