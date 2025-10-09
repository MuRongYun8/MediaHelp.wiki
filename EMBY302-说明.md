# 302版本功能说明

全新302版本现已发布，支持智能识别302以及Emby代理转码播放，具体规则如下：

## 播放规则详情

### 1. 我的云盘STRM任务
- 生成的strm文件全部为302类型
- 播放方式：全部走302通道播放

### 2. OpenList STRM任务
- 生成的strm文件播放方式取决于OpenList配置：
  - 如果OpenList开启Web代理且是本地代理：走Emby代理转码播放通道
  - 如果OpenList开启302（夸克需要开转码）且关闭Web代理：走302转码播放通道

### 3. 其他STRM链接
- 如果strm文件里的链接地址是外网请求且是302类型：走302通道播放

<img width="822" height="1067" alt="image" src="https://github.com/user-attachments/assets/fe87dd31-0df0-4cd6-99d8-5c9ea9e0d44b" />

## STRM任务配置说明:
- ip 默认127.0.0.1 不需要改，除非你用的不是我的302系统，那就按需求更改
- port 默认8091 同上
- 目录规则映射，前面是你docker运行运行时映射的strm目录作为根目录参照，后面是你选择需要映射的云盘目录
比如 上图 /电视剧 会在docker映射的目录strm目录内 生成电视剧的目录来对应选择的云盘路劲/媒体库/电视剧目录的 所有文件及目录结构。

## 302使用说明
- 1.去系统设置配置好emby 和apikey
- 2.去strm生成strm 不搞修改参数
- 3.把你生成好的strm添加到你的emby媒体库中
- 4.打开你运行docker是映射的8091端口 http://ip:8091 然后就可以打开emby 在这个端口播放会智能302 详细规则说明 https://github.com/JieWSOFT/MediaHelp/wiki/EMBY302-%E8%AF%B4%E6%98%8E

如有任何疑问，欢迎反馈！