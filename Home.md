# 环境准备指南

## 概述
在使用本项目前，需要确保您的网络环境具备访问国际互联网的能力，并准备好Docker运行环境。以下是具体准备步骤：

---

## 🚀 科学上网环境配置（二选一）
1、网络环境自带支持
2.系统配置代理

# 安装指南
支持docker安装
```bash
docker run -d \
  -p 3300:80 \
  -p 8091:8091 \
  -v /你的配置目录:/app/backend/db \
  -v /你的配置目录:/app/backend/strm \
  -v /你的日志目录:/app/backend/logs \
  -v /你的字体目录:/app/backend/utils/library_poster/font \
  --name mediahelper \
  --restart unless-stopped \
  rongyunmu/mediahelp
```

```yaml
version: '3.8'
services:
  mediahelper:
    image: rongyunmu/mediahelp
    container_name: mediahelper
    restart: unless-stopped
    ports:
      - "3300:80"     # 网页访问端口
      - "8091:8091"   # 后端服务端口
    volumes:
      - /你的配置目录:/app/backend/db        # 数据库存储
      - /你的配置目录:/app/backend/strm      # strm存储
      - /你的日志目录:/app/backend/logs      #日志目录
      - /你的字体目录:/app/backend/utils/library_poster/font  #字体目录
```