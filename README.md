# LibreTV 源订阅（单仓三 JSON）

| 文件 | 用途 | 条数约 |
| --- | --- | --- |
| `premium.json` | 日常精品（去镜像、偏快） | 15 点播 |
| `full.json` | 全量（无成人） | 60 点播 + 直播 |
| `adult.json` | 仅成人（与全量无交集） | 13 点播 |

## raw 地址

精品（推荐日常）：

```text
https://raw.githubusercontent.com/lurenXYN/libretv-sources/main/premium.json
```

全量：

```text
https://raw.githubusercontent.com/lurenXYN/libretv-sources/main/full.json
```

成人：

```text
https://raw.githubusercontent.com/lurenXYN/libretv-sources/main/adult.json
```

兼容旧地址（等同全量）：`libretv-sources.json`。

成人列表请关闭 LibreTV「成人内容过滤」。本仓只托管接口配置，不存储媒体。
