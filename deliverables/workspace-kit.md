# Workspace Kit

## 1. 安装脚本
- 推荐在仓库根目录提供 `install-openclaw.sh`，封装以下动作：
  1. 安装依赖（Node.js ≥ 20、Python ≥ 3.10、gh CLI、cron）。
  2. 创建 `~/.openclaw/workspace` 并同步模板文件。
  3. 运行 `openclaw status` 与 `openclaw gateway status` 验证。
- 支持传参：`--channel telegram|discord`、`--model-pool minimal|pro`。

## 2. 定时任务配置
```
0 */5 * * * /usr/local/bin/openclaw heartbeat >> ~/.openclaw/logs/heartbeat.log 2>&1
0 */6 * * * bash ~/.openclaw/workspace/scripts/smart-backup.sh >> ~/.openclaw/logs/backup.log 2>&1
5 */6 * * * python3 ~/.openclaw/workspace/scripts/model-health-check.py >> ~/.openclaw/logs/model-health.log 2>&1
```
- 建议在脚本中加入日志切割与失败告警（Telegram bot / email）。

## 3. 版本控制
- `.gitignore` 建议：
  - `logs/`, `backups/`, `data/model-health-status.json`, `memory/*.md`（可选）
- 推荐命令：
  ```bash
  git init
  git remote add origin git@github.com:<org>/openclaw-workspace.git
  git add -A && git commit -m "feat: bootstrap workspace"
  ```

## 4. 备份策略
- `scripts/smart-backup.sh`：当最后一次备份 >24h 或文件变动 >10k 即触发。
- 归档命名：`openclaw-backup-YYYYMMDD-HHMMSS.tar.gz`，保留最近 7 份。
- 进阶：上传对象存储（S3/R2），或同步到远程 git repo。

## 5. 验证清单
- [ ] `openclaw status` 正常，无版本冲突。
- [ ] cron 已安装且 `crontab -l` 可见 3 条任务。
- [ ] `logs/` 目录滚动产生新日志。
- [ ] `backups/` 目录存在最新 tar.gz。

> 以上内容在模块 2 将逐步演示，课后把学员实际运行的日志上传至 Discord 检查。