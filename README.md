# 重庆联通 IPTV 直播源

重庆联通 IPTV 单播直播源,共 **210 个频道**,已按国内看电视习惯分成 12 组(央视 / 央视付费 / 教育 / 卫视 / 4K超高清 / 重庆本地 / 影视 / 体育 / 少儿 / 纪实 / 生活 / 其他),并为 133 个频道内置 EPG 节目单匹配(`tvg-name` / `tvg-id`)。

## 订阅地址

### APTV(Apple TV)/ M3U 播放器

| 地址 | 说明 |
|---|---|
| `https://raw.githubusercontent.com/fx0719/iptv/main/unicom.m3u` | 实时版,推送后立即生效(推荐) |
| `https://cdn.jsdelivr.net/gh/fx0719/iptv@main/unicom.m3u` | CDN 版,国内可达性更好,缓存数小时 |

### DIYP / TVBox 播放器

| 地址 | 说明 |
|---|---|
| `https://raw.githubusercontent.com/fx0719/iptv/main/diyp.txt` | `#genre#` 分组格式 |
| `https://cdn.jsdelivr.net/gh/fx0719/iptv@main/diyp.txt` | CDN 版 |

### EPG 节目单(APTV 配置里填写)

```
http://epg.51zmt.top:8000/e.xml
```

## 使用说明

- 直播源为运营商内网地址,**仅在重庆联通宽带网络环境下可播放**
- EPG 匹配已内置:央视全套(含 CCTV-4K、CCTV-16)、33 家卫视(含 4K 版)、教育台、央视付费频道、CHC 等 133 个频道有节目单;轮播频道、重庆本地频道等公开节目单源不收录
- 频道如有增删,以提交记录为准,订阅端重新拉取即可