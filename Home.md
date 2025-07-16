# 环境准备指南

## 概述
在使用本项目前，需要确保您的网络环境具备访问国际互联网的能力，并准备好Docker运行环境。以下是具体准备步骤：

---

## 🚀 科学上网环境配置（二选一）
1、网络环境自带支持
2.系统配置代理

# 安装指南
支持docker安装
``` bash
docker run -d \
  -p 3300:80 \
  -v /你的配置目录:/app/backend/config \
  -v /你的配置目录:/app/backend/strm \
  -v /你的配置目录:/app/backend/db\
  --name mediahelper \
  --restart unless-stopped \
  rongyunmu/mediahelp
```