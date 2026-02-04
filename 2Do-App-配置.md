# 2Do App 配置

## 概述

2Do 通过 [Email to 2Do](https://www.2doapp.com/kb/category/ios/email-to-2do/44/) 插件将邮件自动转换为任务。本插件通过 SMTP 发送格式化的邮件到你配置的邮箱，2Do 监控该邮箱并自动捕获邮件为任务。

## 配置步骤

### 1. 购买并启用 Email to 2Do 插件

Email to 2Do 是 2Do 的应用内购买项目，需要在 iOS 或 Mac 版本中购买。

### 2. 添加邮箱账户

1. 打开 2Do 应用
2. 进入 **设置 > Email to 2Do > Add Account**
3. 选择邮箱类型（Gmail/iCloud/Other）
4. 完成 OAuth 认证或输入 IMAP 凭据

### 3. 配置捕获规则（推荐）

为了避免其他邮件被误捕获为任务，建议配置捕获规则：

**方式一：按发件人过滤**

设置只捕获来自你 SMTP 发送邮箱的邮件。

**方式二：按标题前缀过滤（推荐配合 TITLE_PREFIX 使用）**

1. 在插件配置中设置 `TITLE_PREFIX`（如 `"2Do:"`）
2. 在 2Do 中配置捕获规则，只捕获标题以该前缀开头的邮件

**方式三：捕获所有邮件**

如果该邮箱专门用于接收 2Do 任务，可以选择捕获所有邮件。

## 邮件格式说明

插件发送的邮件格式如下：

### 邮件主题

```
[TITLE_PREFIX]任务标题 [start(M-D-YYYY Ham/pm)] [due(M-D-YYYY)] [list(列表名)] [tag(标签1, 标签2)]
```

- `start()` / `due()` — 2Do 自动识别的开始/截止时间
- `list()` — 指定目标列表
- `tag()` — 指定标签

### 邮件正文

包含任务详情、截止时间、优先级、创建时间和来源信息，会被 2Do 设为任务的备注（Notes）。

## 支持的邮箱类型

- Gmail（推荐，支持 OAuth 2.0）
- iCloud
- Outlook / Office 365（仅 IMAP）
- 其他支持 IMAP 的邮箱

## 参考资源

- [2Do Email to 2Do 知识库](https://www.2doapp.com/kb/category/ios/email-to-2do/44/)
- [邮件捕获任务教程](https://www.2doapp.com/kb/article/learn-how-to-capture-emails-as-tasks.html)
