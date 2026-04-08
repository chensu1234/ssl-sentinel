# ssl-sentinel 🛡️

> SSL/TLS 证书有效期监控与智能告警工具

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Linux%20%7C%20Windows-green.svg)](https://github.com/chensu1234/ssl-sentinel)

自动检测 SSL/TLS 证书过期时间，异常时通过 Slack、Bark 等渠道推送告警通知。适用于站点可靠性监控和运维自动化场景。

## ✨ 特性

- 🔍 **自动获取** — 无需手动导入证书，自动从服务器抓取 SSL 信息
- ⏰ **守护进程** — 支持后台持续监控，定时自动检查
- 🔔 **多渠道告警** — Slack Webhook、Bark 推送、控制台输出
- ⚡ **高性能** — 批量并发检查，10 秒超时保护
- 📊 **状态分级** — 过期 / 严重（≤7天）/ 警告（≤30天）/ 正常
- 🛠️ **灵活配置** — 文件配置 + 环境变量双重支持
- 📝 **完整日志** — 所有操作记录到日志文件
- 🎯 **JSON 输出** — 方便接入监控系统或脚本处理

## 🏃 快速开始

### 安装

```bash
# 克隆项目
git clone https://github.com/chensu1234/ssl-sentinel.git
cd ssl-sentinel

# 安装依赖
pip install -r requirements.txt

# 添加执行权限
chmod +x bin/ssl-sentinel
```

### 使用

```bash
# 使用默认配置
./bin/ssl-sentinel

# 指定配置文件
./bin/ssl-sentinel -c /path/to/domains.conf

# 详细输出
./bin/ssl-sentinel -v

# JSON 格式输出（便于集成）
./bin/ssl-sentinel --json

# 启用 Slack 告警
./bin/ssl-sentinel -w "https://hooks.slack.com/services/xxx"

# 启用 Bark 推送
./bin/ssl-sentinel -b "https://api.day.app/your_key"

# 守护进程模式（每小时检查一次）
./bin/ssl-sentinel -d -i 3600
```

## ⚙️ 配置

编辑 `config/domains.conf` 文件：

```bash
# 格式: domain:port

# 公共网站
github.com:443
cloudflare.com:443
microsoft.com:443

# 内部服务
api.example.com:443
internal.company.local:8443

# 全局设置（可选）
interval = 86400      # 检查间隔（秒）
timeout = 10          # 连接超时（秒）
warning_days = 30     # 警告阈值（天）
critical_days = 7     # 严重阈值（天）
webhook_url = https://hooks.slack.com/services/xxx
```

### 环境变量

```bash
export SSL_SENTINEL_WEBHOOK_URL="https://hooks.slack.com/services/xxx"
export SSL_SENTINEL_INTERVAL=3600
./bin/ssl-sentinel
```

## 📋 命令行选项

| 选项 | 说明 | 默认值 |
|------|------|--------|
| `-c, --config` | 配置文件路径 | `./config/domains.conf` |
| `-i, --interval` | 检查间隔（秒） | `86400` |
| `-t, --timeout` | 连接超时（秒） | `10` |
| `-w, --webhook` | Slack Webhook URL | - |
| `-b, --bark` | Bark 推送 URL | - |
| `-d, --daemon` | 后台守护进程模式 | `False` |
| `-v, --verbose` | 详细输出 | `False` |
| `-j, --json` | JSON 格式输出 | `False` |
| `--warning-days` | 警告阈值（天） | `30` |
| `--critical-days` | 严重阈值（天） | `7` |
| `-l, --log` | 日志文件路径 | `./log/ssl-sentinel.log` |
| `-h, --help` | 显示帮助 | - |

## 📁 项目结构

```
ssl-sentinel/
├── bin/
│   └── ssl-sentinel               # 主程序入口
├── ssl_sentinel/
│   ├── __init__.py                # 包初始化
│   ├── checker.py                 # 证书检查核心逻辑
│   ├── config.py                  # 配置解析器
│   └── notifier.py                # 通知渠道（Slack/Bark）
├── config/
│   └── domains.conf               # 域名配置文件
├── log/
│   └── .gitkeep                   # 日志目录占位
├── README.md
├── LICENSE
├── CHANGELOG.md
└── requirements.txt
```

## 🔔 告警通知

### Slack

配置 Webhook 后，证书异常时自动发送 Block Kit 格式的富文本消息：

```
🔴 Certificate Status Report
─────────────────────
⚠️ Critical - Expiring within 7 days
  • github.com:443 - Expires in 5 days (2026-04-13)
```

### Bark（iOS 推送）

```bash
./bin/ssl-sentinel -b "https://api.day.app/your_device_key"
```

## 📝 日志

日志默认保存在 `./log/ssl-sentinel.log`：

```
2026-04-08 18:00:00 [INFO] Checking 5 domain(s)...
2026-04-08 18:00:01 [INFO] ssl-sentinel daemon started
```

## 🧪 示例：定时检查

使用 cron 每天早上 9 点检查一次：

```bash
0 9 * * * /path/to/ssl-sentinel/bin/ssl-sentinel -c /path/to/domains.conf -w "https://hooks.slack.com/xxx" >> /path/to/ssl-sentinel/log/ssl-sentinel.log 2>&1
```

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件
