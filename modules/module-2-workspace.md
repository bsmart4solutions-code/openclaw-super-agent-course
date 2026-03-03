# 模块 2 · 搭建你的工作空间（40 min）

## 学习成果
- 独立运行安装脚本 `install-openclaw.sh`（或 `openclaw-ai-assistant-framework/install.sh`）。
- 配置 heartbeat / smart-backup / model-health 定时任务。
- 为 workspace 建立版本控制与备份策略。

## 步骤脚本
1. **安装**（15 min）
   - 运行脚本，观察日志，解释常见依赖（Node、gh、cron）。
   - 手动执行 `openclaw status`、`openclaw gateway status` 验证守护进程。
2. **定时任务**（10 min）
   - 编辑 `crontab -e`，插入：
     ```
     0 */5 * * * /usr/local/bin/openclaw heartbeat
     0 */6 * * * bash ~/scripts/smart-backup.sh
     5 */6 * * * python3 ~/scripts/model-health-check.py
     ```
   - 解释心跳 vs cron 的使用场景。
3. **备份策略** (10 min)
   - 讲解 `scripts/smart-backup.sh`：阈值、保留 7 天。
   - 拓展：使用对象存储（S3/R2）或 git mirror。
4. **版本控制** (5 min)
   - `git init` + `.gitignore`（排除 logs/backups）。
   - 如何创建 `backup` repo 并自动推送。

## 练习
- 学员现场运行 smart-backup，上传日志。
- 配置 `.env.local`（如有 API key）并验证未被纳入 git。

## 常见问题
- WSL/远程服务器路径差异；
- cron 权限问题；
- `openclaw status` 与版本兼容（在 model health 中再次强调）。