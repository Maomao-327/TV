# 配置使用说明

本仓库为 FongMi 影视配置，适用于支持该配置格式的客户端。

## 当前配置

- 点播入口：`tvbox.json`
- 直播入口：`live.json`
- 配置分支：`my-tvbox-source`

## 导入地址

主配置：

`https://raw.githubusercontent.com/Maomao-327/TV/my-tvbox-source/tvbox.json`

独立直播配置：

`https://raw.githubusercontent.com/Maomao-327/TV/my-tvbox-source/live.json`

## 重要说明

目前仓库已建立可解析的配置骨架，但没有擅自加入第三方影视采集站、盗播频道或来源不明的播放地址。空配置可以成功导入，但不会凭空产生可播放的电影、电视剧或频道。

## 如何添加合法来源

请使用你拥有版权、获得授权，或明确允许公开访问的 API / M3U / M3U8 地址。

### 点播站点

FongMi 配置的站点通常需要提供站点名称、唯一 key、类型和 API 地址。常见类型包括：

- `type: 0`：XML API
- `type: 1`：JSON API
- `type: 3`：Java / QuickJS / Python Spider
- `type: 4`：带 Base64 扩展参数的 JSON API

站点 API 必须符合客户端对应的返回格式；仅把网页网址填进 api 并不能自动变成影视源。

### 直播

直播配置需要按客户端支持的 Live 格式提供分组、频道名称和实际播放地址。请勿把网页播放页地址当作 M3U8 直链。

## 维护原则

1. 不提交账号密码、Cookie、令牌或私人订阅链接到公开仓库。
2. 添加来源前先确认授权范围和可用性。
3. 不保证第三方接口永久可用；失效时应删除或更新对应条目。


## 已接入的点播源

当前主配置只接入一个普通 JSON 采集接口：暴风资源（`https://bfzyapi.com/api.php/provide/vod/`）。该条目使用 `type: 1`，没有配置 JAR、Spider 或远程脚本，减少执行第三方代码的风险。第三方接口可能变更、失效或提供未经授权的内容；接入不代表已对其服务器、内容版权或安全性作出保证。
