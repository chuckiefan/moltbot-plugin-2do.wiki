# moltbot-plugin-2do

一个 [Moltbot (OpenClaw)](https://docs.openclaw.ai) 插件，通过自然语言创建任务并发送到 [2Do](https://www.2doapp.com) app。

支持所有 Moltbot 消息渠道（QQ、企业微信、Slack、Telegram、WhatsApp、Discord 等），利用 2Do 的 [Email to 2Do](https://www.2doapp.com/kb/category/ios/email-to-2do/44/) 功能自动捕获邮件为任务。

## 功能特性

- 自然语言意图识别 — 无需固定命令前缀，自然表达即可触发
- 中英文双语解析（中文 + 英文命令前缀）
- 日期/时间提取（明天、下周五、下午3点等）
- 自动设置 2Do 开始时间和截止时间（通过 `start()`/`due()` 格式）
- 优先级识别（紧急/重要/urgent/important）
- 支持指定目标列表和标签
- 支持邮件标题前缀配置（用于精确匹配 2Do 捕获规则）
- 通过 SMTP 邮件发送到 2Do
- 支持所有 Moltbot 消息渠道

## 快速开始

1. [[安装指南]] — 安装插件并配置环境变量
2. [[配置说明]] — 详细的环境变量和 SMTP 配置
3. [[2Do-App-配置]] — 在 2Do 中启用 Email to 2Do
4. [[使用说明]] — 查看完整的使用示例

## 其他

- [[开发指南]] — 参与项目开发
- [[更新日志]] — 版本变更记录

## 链接

- [GitHub 仓库](https://github.com/chuckiefan/moltbot-plugin-2do)
- [Gitee 镜像](https://gitee.com/akenz/moltbot-plugin-2do)
- [ClawHub 插件页面](https://clawhub.ai/chuckiefan/moltbot-plugin-2do)
- [2Do 官网](https://www.2doapp.com)
- [OpenClaw 文档](https://docs.openclaw.ai)
