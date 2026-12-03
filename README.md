# tv-live-aggregator

自动抓取公开 IPTV 列表、测速、按延迟择优分组，每 6 小时生成一份固定地址的直播源（M3U / TXT / JSON），供 **WebHTV / TVBox / 影视仓** 等空壳播放器订阅。

逻辑还原自「影视仓接口助手 V3.0」的 `com.ysc.lineverify.LiveEngine`，实现细节见 [ANALYSIS.md](ANALYSIS.md)。

> 打开播放器 → 自动加载已按延迟排好序的线路（首条最优）→ 失效自动切备选，无需在 App 内做任何抓源操作。

## 一、WebHTV 接入（推荐，一步到位）

[WebHTV](https://github.com/Silent1566/webhtv) 是基于 FongMi TV 的开源播放器，手机竖屏 / TV 横屏双端、无广告、无内置源。

1. 安装 WebHTV（手机端 / TV 端皆可，见其 Releases）。
2. 在「设置 → 配置地址」填入本仓库的 `webhtv.json`：

```
https://cdn.jsdelivr.net/gh/dong20210702/tv-live-aggregator@main/webhtv.json
```

3. 确定后进入「直播」页，即出现 8 个分组的频道列表，打开任意频道即播首条最优线路。

`webhtv.json` 内含 3 条直播源（CDN / Raw / TXT），互为备份；任一条失效可在直播源切换里选另一条。EPG 指向 `epg.pw`。

## 二、其他播放器（TVBox / 影视仓）

只订阅直播源时，直接填 m3u 地址即可：

| 格式 | 地址 |
|---|---|
| M3U（CDN，推荐国内） | `https://cdn.jsdelivr.net/gh/dong20210702/tv-live-aggregator@main/output/live.m3u` |
| M3U（Raw 直连） | `https://raw.githubusercontent.com/dong20210702/tv-live-aggregator/main/output/live.m3u` |
| TXT（分组格式） | `https://cdn.jsdelivr.net/gh/dong20210702/tv-live-aggregator@main/output/live.txt` |
| JSON（含清晰度/首包/评分） | `https://cdn.jsdelivr.net/gh/dong20210702/tv-live-aggregator@main/output/live.json` |

地址固定不变，内容每 6 小时由定时任务刷新。

## 三、工作原理

```
GitHub Actions（每 6 小时，公开仓库免费）
   │  python3 scripts/build_live.py
   │  抓取 23 组种子源 → 解析 M3U/TXT → URL 去重
   │  → 探测分片首包 TTFB + 吞吐 → 稳定性/带宽加权评分
   │  → 按频道归类（央视/卫视/地方/影视/体育/少儿/港澳台/其他）
   │  → 每频道取前 5 条，首条为综合最优
   ▼
output/live.m3u  ──(jsDelivr CDN / Raw)──>  播放器 lives 订阅
   │
   └─ 首条失效 → 壳自动切第 2、3 条
```

- **测速口径**：探测首个分片的 TTFB（更接近真实起播时间），采样一小段算吞吐，带宽不足的源降序但不判死。
- **增量兜底**：上一轮的源本轮若探测超时，会标记 `stale` 保留补位，避免热门频道整条消失。
- **失败保护**：抓不到任何条目或可用条目过少时不覆盖旧输出，保证接口始终有内容。

## 四、本地运行

```bash
python3 scripts/build_live.py --seeds sources/seeds.json --out output
```

仅用 Python 标准库，3.10+ 即可。常用参数：

- `--per-channel 5`：每频道保留条数
- `--probe-workers 128`：探测并发
- `--probe-budget 900`：探测总时长（秒）
- `--min-ok 50`：可用条目低于该值时不覆盖输出

## 五、目录结构

| 文件 | 作用 |
|---|---|
| `webhtv.json` | WebHTV 配置文件（静态指向下方 m3u） |
| `output/live.m3u` | 标准 M3U，主接口 |
| `output/live.txt` | TVBox 分组格式（频道,地址，多地址 `#` 分隔） |
| `output/live.json` | 结构化数据（清晰度/首包/吞吐/评分/stale） |
| `scripts/build_live.py` | 聚合器核心，纯标准库 |
| `sources/seeds.json` | 种子源（23 组镜像） |
| `.github/workflows/update-live.yml` | 定时更新任务 |
| `ANALYSIS.md` | 逆向分析档案（不参与运行） |

## 六、注意事项

- **探测位置**：GitHub Runner 在海外，部分国内 CDN 源从海外测会被误判。若发现国内台偏少，可把 workflow 改为跑在国内 self-hosted runner 上。
- **上游会失效**：所有列表来自第三方公开聚合，源站随时可能下线。脚本每次重抓，地址不变但内容随上游变化。
- **合规**：这些流多为未经授权的转播，请仅个人使用，不要公开传播或商用。
- **定时任务**：仓库长期无提交时 GitHub 会暂停定时任务；本工作流有变化才提交，一般不受影响。若被暂停，在 Actions 页手动 Run 一次即可恢复。
