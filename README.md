# Arp 273

Arp 273 是一个基于微信小程序和微信云开发的情侣共享应用。项目包含登录、情侣绑定、首页纪念日、每日情话、心情树洞和专属相册等功能。

## 项目结构

```text
F:\Arp_273
├── miniprogram/                    # 小程序前端代码
├── cloudfunctions/quickstartFunctions/
│   ├── index.js                    # 云函数入口，通过 event.type 分发业务逻辑
│   └── package.json                # 云函数依赖声明
├── project.config.json             # 微信开发者工具项目配置
├── AGENTS.md                       # Codex 开发协作说明
└── DEVELOPMENT.md                  # Git 和日常开发流程
```

## 本地开发

1. 使用微信开发者工具打开项目根目录 `F:\Arp_273`。
2. 确认小程序根目录为 `miniprogram/`。
3. 确认云开发环境 ID 为 `cloud1-d5g1fbprx2ed52c08`。
4. 修改云函数后，右键 `cloudfunctions/quickstartFunctions` 并选择“上传并部署：云端安装依赖”。

## 版本管理

本仓库使用 Git 管理。日常开发流程见 [DEVELOPMENT.md](DEVELOPMENT.md)。

首次提交建议包含项目源码、配置文件和开发文档；不要提交 `project.private.config.json`、依赖目录、日志或本地会话记录。
