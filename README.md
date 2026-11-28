# M3UTV · 自家 IPTV / 电台订阅源

本仓库由本地 IPTV 服务（8099 端口）自动同步，**不是手工维护的列表**：仓库里每个文件都是本机实时生成的订阅文件副本。

## 订阅地址

| 内容 | 地址 |
| --- | --- |
| 电视直播 | `https://raw.githubusercontent.com/LiuQ780/m3utv/main/iptv.m3u8` |
| 电台广播 | `https://raw.githubusercontent.com/LiuQ780/m3utv/main/radio.m3u8` |
| CNR 节目单 | `https://raw.githubusercontent.com/LiuQ780/m3utv/main/epg-cnr.xml` |

`raw.githubusercontent.com` 在国内经常连不上，把上面的地址整段拼到加速前缀后面即可：

- `https://gh-proxy.com/` + 原始地址
- `https://ghfast.top/` + 原始地址
- jsDelivr：`https://cdn.jsdelivr.net/gh/LiuQ780/m3utv@main/radio.m3u8`（`@main` 后可换成 commit hash 强制刷新缓存）

## 更新方式

本机 `C:\Users\13512\IPTV\sync_github.ps1` 每小时跑一次：先取本机 8099 的三个文件，按 git blob SHA 与仓库比对，有变化才提交，没变化不产生空提交。更新时间点写在 `iptv.m3u8` 头部的“更新时间”条目里，可以直接看列表有多新。

数据本身的节奏：上游直播源 6 小时刷新一次、补充台存活探测 12 小时一次、电台列表 6 小时重建一次，所以仓库内容通常每 6 小时会有一次真实变动。

## 列表构成

- **iptv.m3u8**：上游 IPTV 管理端选出的 CCTV / 卫视等约 160 个频道（每频道配多个源地址，客户端可切换），再合并全球存活补充台 5000 余条。同名频道已去重，补充台最多保留 3 个可用 URL。
- **radio.m3u8**：约 650 个中文电台。来源是 radio-browser 的“中国境内按热度前 500” + “全球中文台按热度前 500”，只收 `lastcheckok` 通过且未标记为坏的源；固定置顶 8 个华语国际台（RFI 中文、VOA 中文、BBC WS、RTI、KBS、NHK、CRI 中文环球、CRI 环球资讯）；中文台按拼音序排列。
- **epg-cnr.xml**：中国之声等 CNR 系列电台的节目单（XMLTV 格式）。

## 使用提示

1. 用 VLC、iptvnator、PotPlayer 或电视盒子自带的“自定义直播源”功能订阅上面的地址，**URL 必须带 `.m3u8` 后缀**。
2. 浏览器直接点开 `iptv.m3u8` 会黑屏——它是多频道播放列表，浏览器会把它当成单个视频；要看请在 `/player` 页或在客户端里打开。
3. 仓库内文件已抹去内网地址（原 `192.168.1.100:8099` 已替换为仓库内相对路径），可以公开分享。
4. 列表里的源来自公共网络，可用性会随时间变化；失效源会在下一次探测时被剔除。

---
本仓库仅存放订阅文件，不含任何程序或账号信息。
