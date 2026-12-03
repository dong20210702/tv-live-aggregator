# tv-live-aggregator 深度优化方案（WebHTV / TVBox 开箱即用）

> 适用版本：本文所有代码片段均基于当前 `scripts/build_live.py`（1166 行，标准库实现）的真实函数签名，可直接替换/插入，无需引入第三方依赖。
> 目标：① 输出格式深度适配播放器 ② 减小海外测速偏差 ③ 提供实时择优极客方案 ④ 降低配置门槛。

---

## 现状速览（改之前先对齐事实）

| 模块 | 现状 | 本次要动的地方 |
|---|---|---|
| `write_outputs()` (L1022) | M3U 仅写 `tvg-name` + `group-title`，无 `tvg-chno`/`tvg-logo`/`EXTVLCOPT` | 重写 M3U 生成 |
| `build_channels()` (L995) | 8 个固定分组，单频道多线路已紧挨、名称已一致 | 增加 `tvg-chno`/子分组标签 |
| `score()` (L690) | 速度项取 `seg_ttfb_ms`，无抖动惩罚 | 增加 TTFB 方差权重 |
| `probe_segment()` (L316) | 单次采样，只算一个 TTFB + 吞吐 | 增加 N 次 TTFB 采样 |
| `_probe()` (L637) | 每条逐条探测，无 host 复用 | 增加 host 级缓存 |
| `allocate_entries()` (L747) | 按 seed 公平分配 | 增加 host 级限额 |
| `update-live.yml` | 固定 `runs-on: ubuntu-latest` | 变量化 + self-hosted |
| `webhtv.json` | 3 条 lives，无 `{name}` 占位符 | 主备策略 + 占位符 |

---

## 任务一：重构输出格式，深度适配 WebHTV 与 TVBox

### 1.1 生成专用 `webhtv.json`（主备 + 占位符）

**关键认知（FongMi 体系）：**
1. `lives[]` 的每一项是「一个完整直播源」，UI 在「切换直播源」里选；**部分二开默认只加载 `lives[0]`**——所以 `lives[0]` 必须放最稳的 CDN，绝不能放裸 raw。
2. `lives[]` 层的主备是「整源级」备份；频道内的「线路级」自动回退由 M3U 里同名的多条 `#EXTINF` 完成（见 1.2）。两层备份互不替代。
3. `{name}` 占位符由播放器在渲染 EPG/台标时把频道名替换进去：`epg.pw` 的台标接口是 `https://epg.pw/logo/{name}.png`，EPG 用全局 XMLTV。

**完整配置（替换现有 `webhtv.json`）：**

```json
{
  "logo": "https://epg.pw/logo/{name}.png",
  "notice": "自动择优直播 · 每6小时更新 · 首条=最低延迟线路，卡顿自动切下一条",
  "sites": [],
  "parses": [],
  "lives": [
    {
      "name": "自动择优-主线路(CDN)",
      "url": "https://cdn.jsdelivr.net/gh/<用户名>/<仓库名>@main/output/live.m3u",
      "type": 0,
      "playerType": 1,
      "epg": "https://epg.pw/xmltv/epg_CN.xml",
      "logo": "https://epg.pw/logo/{name}.png",
      "ua": "okhttp/4.12.0",
      "timeout": 10
    },
    {
      "name": "备用1-Raw直连",
      "url": "https://raw.githubusercontent.com/<用户名>/<仓库名>/main/output/live.m3u",
      "type": 0,
      "playerType": 1,
      "epg": "https://epg.pw/xmltv/epg_CN.xml",
      "logo": "https://epg.pw/logo/{name}.png",
      "ua": "okhttp/4.12.0",
      "timeout": 10
    },
    {
      "name": "备用2-国内加速",
      "url": "https://gh-proxy.com/https://raw.githubusercontent.com/<用户名>/<仓库名>/main/output/live.m3u",
      "type": 0,
      "playerType": 1,
      "epg": "https://epg.pw/xmltv/epg_CN.xml",
      "ua": "okhttp/4.12.0",
      "timeout": 10
    },
    {
      "name": "备用3-TXT分组版",
      "url": "https://cdn.jsdelivr.net/gh/<用户名>/<仓库名>@main/output/live.txt",
      "type": 0,
      "playerType": 1,
      "epg": "https://epg.pw/xmltv/epg_CN.xml",
      "timeout": 10
    }
  ],
  "flags": []
}
```

**让 `webhtv.json` 也可由脚本产出**（在 `write_outputs()` 末尾追加，保证 lives 永不写错）：

```python
def write_webhtv_config(meta, out_dir):
    """产出 WebHTV/TVBox 订阅配置：lives[0] 必须是 CDN 主线路。"""
    base = "https://cdn.jsdelivr.net/gh/<用户名>/<仓库名>@main/output"
    def live(name, url, ua=True, timeout=10):
        d = {
            "name": name, "url": url, "type": 0, "playerType": 1,
            "epg": "https://epg.pw/xmltv/epg_CN.xml",
            "logo": "https://epg.pw/logo/{name}.png",
            "timeout": timeout,
        }
        if ua:
            d["ua"] = "okhttp/4.12.0"
        return d
    cfg = {
        "logo": "https://epg.pw/logo/{name}.png",
        "notice": f"自动择优直播 · 更新于 {meta['updated_at'][:16]} · 首条最低延迟，卡顿自动切源",
        "sites": [], "parses": [], "flags": [],
        "lives": [
            live("自动择优-主线路(CDN)", f"{base}/live.m3u"),
            live("备用1-Raw直连", "https://raw.githubusercontent.com/<用户名>/<仓库名>/main/output/live.m3u"),
            live("备用2-国内加速", "https://gh-proxy.com/https://raw.githubusercontent.com/<用户名>/<仓库名>/main/output/live.m3u"),
            live("备用3-TXT分组版", f"{base}/live.txt", ua=False),
        ],
    }
    with open(os.path.join(out_dir, "webhtv.json"), "w", encoding="utf-8", newline="\n") as f:
        json.dump(cfg, f, ensure_ascii=False, indent=2)
```

> 注意：仓库根目录的 `webhtv.json`（用户填配置地址用）与 `output/webhtv.json`（脚本产出）是两回事。前者手工维护、指向 `output/`；后者可选，便于用户直接订阅 `output/webhtv.json` 拿到带更新时间的动态 notice。

### 1.2 优化 `live.m3u` 聚合结构

现有 `write_outputs()` 的 M3U 部分是：

```python
# 现状（L1039-1041）
for s in ch["sources"]:
    m3u.append(f'#EXTINF:-1 tvg-name="{ch["name"]}" group-title="{g}",{ch["name"]}')
    m3u.append(s.url)
```

问题：无 `tvg-chno`（播放器按 ubo 顺序可能乱）、无 `tvg-logo`、无 UA 指令、分组是单标签。

**新增 `tvg-chno` 分配函数**（插在 `canonical_cctv()` 之后）：

```python
def channel_chno(display, cat):
    """返回 tvg-chno 序号；返回 0 表示不写（交给播放器自然排序）。

    规则：央视按台号（CCTV-5+ 单独给 100，避免和 CCTV-5 的 5 冲突），
    CGTN=200，卫视按 STD_WSTV 顺序从 300 起，其余不编号。
    """
    up = display.upper().replace(" ", "")
    if up.startswith("CCTV"):
        m = re.match(r"^CCTV-?(\d+)(\+?)", up)
        if m:
            return 100 if m.group(2) else int(m.group(1))   # CCTV-5+ → 100
    if up.startswith("CGTN"):
        return 200
    if cat == "卫视频道":
        for i, w in enumerate(STD_WSTV):
            if display == w:
                return 300 + i
    return 0
```

**新增频道级子分组标签函数**（用该频道最优源的清晰度，保证同频道多条线路标签一致）：

```python
def quality_tag(sources):
    """用首条（已按 rank_key 排好）的清晰度做子分组，保证同频道多条一致。"""
    q = sources[0].quality if sources else ""
    return q if q in QUALITY_RANK else ""
```

**替换 `write_outputs()` 的 M3U 循环**（这是本次改动的核心）：

```python
def write_outputs(channels, meta, out_dir):
    os.makedirs(out_dir, exist_ok=True)
    m3u = ["#EXTM3U"]
    txt = []
    groups_json = {}
    for ch in channels:
        g = ch["group"]
        srcs = ch["sources"]
        sub = quality_tag(srcs)
        group_title = f"{g};{sub}" if sub else g      # 多分组：央视;高清
        chno = channel_chno(ch["name"], g)
        logo = next((s.logo for s in srcs if s.logo), "https://epg.pw/logo/{name}.png")

        groups_json.setdefault(g, []).append({
            "name": ch["name"],
            "chno": chno or None,
            "group_title": group_title,
            "sources": [{
                "url": s.url, "quality": s.quality,
                "ttfb_ms": s.ttfb_ms, "seg_ttfb_ms": s.seg_ttfb_ms,
                "ttfb_jitter_ms": getattr(s, "ttfb_jitter_ms", 0),   # 任务二新增字段
                "throughput_kbps": s.throughput, "bandwidth_ok": s.bw_ok,
                "bitrate_kbps": s.bitrate, "peak_bitrate_kbps": s.peak_bitrate,
                "height": s.res_h, "score": s.score, "stale": s.stale,
            } for s in srcs],
        })

        # 关键：同一频道的多条线路「同名 + 紧挨」，播放器才会识别为备选线路而非新频道
        for idx, s in enumerate(srcs):
            attrs = [f'tvg-name="{ch["name"]}"']
            if chno:
                attrs.append(f'tvg-chno="{chno}"')
            attrs.append(f'group-title="{group_title}"')
            attrs.append(f'tvg-logo="{logo}"')
            m3u.append(f'#EXTINF:-1 {" ".join(attrs)},{ch["name"]}')
            # 高级指令：统一注入探测时验证过的 UA，避免部分源拒绝默认 UA
            m3u.append(f'#EXTVLCOPT:http-user-agent={UA}')
            m3u.append(s.url)

    for g in GROUPS:
        if g not in groups_json:
            continue
        txt.append(f"{g},#genre#")
        for ch in groups_json[g]:
            for src in ch["sources"]:
                txt.append(f'{ch["name"]},{src["url"]}')

    with open(os.path.join(out_dir, "live.m3u"), "w", encoding="utf-8", newline="\n") as f:
        f.write("\n".join(m3u) + "\n")
    with open(os.path.join(out_dir, "live.txt"), "w", encoding="utf-8", newline="\n") as f:
        f.write("\n".join(txt) + "\n")
    payload = {"meta": meta, "groups": [{"group": g, "channels": groups_json[g]}
                                        for g in GROUPS if g in groups_json]}
    with open(os.path.join(out_dir, "live.json"), "w", encoding="utf-8", newline="\n") as f:
        json.dump(payload, f, ensure_ascii=False, indent=1)
    write_webhtv_config(meta, out_dir)   # 任务一新增
```

**产出示例（CCTV-1，两条线路）：**

```m3u
#EXTM3U
#EXTINF:-1 tvg-name="CCTV-1" tvg-chno="1" group-title="央视频道;1080P" tvg-logo="https://epg.pw/logo/CCTV-1.png",CCTV-1
#EXTVLCOPT:http-user-agent=okhttp/4.12.0
http://host-a/live/cctv1.m3u8
#EXTINF:-1 tvg-name="CCTV-1" tvg-chno="1" group-title="央视频道;1080P" tvg-logo="https://epg.pw/logo/CCTV-1.png",CCTV-1
#EXTVLCOPT:http-user-agent=okhttp/4.12.0
http://host-b/cctv1/1080.m3u8
```

**关于 `#EXTVLCOPT` 的取舍（重要）：**
- `http-user-agent` 建议保留——探测端正是用 `UA="okhttp/4.12.0"` 测通的，播放器若用默认 UA 可能被源站拒绝，导致「测速时能用、播放时黑屏」。
- 只加必要的指令。不要套用网上流传的 `license_type` 之类 DRM 参数——直播流多为明流，加错参数反而破坏播放。如需 referer 再按源补充 `#EXTVLCOPT:http-referrer=...`。

**线路可读性别名（已落地）：** WebHTV/FongMi 的 `Channel.getCurrent()` 会 `split("$")[0]` 取真实 URL 播放，`LiveLineAdapter.getName()` 则显示 `$` 后的文字代替默认的「线路 1/2/3」。因此在 m3u 的 URL 后追加 `$别名` 即可让切换列表一眼看清每条线路的质量，**且不影响播放**：

```m3u
#EXTINF:-1 tvg-name="CCTV-1" group-title="央视频道",CCTV-1
http://host-a/live/cctv1.m3u8$★首选·1080P·280ms
#EXTINF:-1 tvg-name="CCTV-1" group-title="央视频道",CCTV-1
http://host-b/cctv1/1080.m3u8$备1·720P·650ms
```

生成函数 `line_alias(s, idx)`（已加入 `build_live.py`）：

```python
def line_alias(s, idx):
    tag = "★首选" if idx == 0 else f"备{idx}"
    q = s.quality or (f"{s.res_h}P" if s.res_h else "")
    delay = s.seg_ttfb_ms or s.ttfb_ms
    d = f"{delay}ms" if delay else "?"
    parts = [tag] + ([q] if q else []) + [d]
    if not s.bw_ok:
        parts.append("带宽紧")
    return "·".join(parts).replace("$", "").replace(",", "").replace("\n", "")
```

注意：`$别名` 只写入 `live.m3u`；`live.txt` 与 `live.json` 里的 URL 保持纯净（不带 `$`），以免不识别该语法的播放器解析出错。

**三个小方块显示接口标识（已落地）：** `LiveAdapter` 只渲染 `lives[].name`（不渲染 url），故把简短标识写进 name 即可间接表明当前接口，例如 `自动择优·CDN` / `自动择优·Raw` / `自动择优·TXT`。因方块很窄，标识要短；公开配置不可写真实 host（脱敏），私人版可写真实 host 短名。

---

## 任务二：优化测速引擎，减小「海外视角」偏差

### 2.1 参数调整 + TTFB 方差（抖动惩罚）

**调整常量（L50-60）：**

```python
PLAYLIST_TIMEOUT = 3.0        # 2.0 → 3.0：拉长采样窗口，降低海外 RTT 误杀
SEGMENT_TIMEOUT = 5.0         # 4.0 → 5.0
THROUGHPUT_WINDOW = 3.0       # 1.5 → 3.0：采样时间翻倍，平滑瞬时抖动
THROUGHPUT_CONCURRENCY = 8    # 16 → 8：降低单节点并发，避免自抢带宽
TTFB_SAMPLE_N = 3             # 新增：首包连续采样次数
```

**`Entry` 增加字段**（L133-153）：

```python
    ttfb_jitter_ms: int = 0   # 首包 TTFB 标准差（越小越稳）
```

**新增稳定性计算函数**（插在 `_throughput_kbps()` 之后）：

```python
import statistics

def ttfb_stability(samples_ms):
    """返回 (中位TTFB, 标准差)。样本 <2 时标准差记 0（不惩罚未知）。"""
    vals = [v for v in samples_ms if v > 0]
    if not vals:
        return 0, 0
    med = int(statistics.median(vals))
    sd = int(statistics.pstdev(vals)) if len(vals) >= 2 else 0
    return med, sd
```

**改 `probe_segment()` 做 N 次首包采样**（替换 L336-343 的单次逻辑）：

```python
    ttfb_samples = []
    with _BW_SEM:
        for _ in range(TTFB_SAMPLE_N):
            r_single = Resp()
            _seg_fetch(req, t, r_single)
            if r_single.dead:
                r.dead, r.error = r_single.dead, r_single.error
                # 已有成功样本就不整条判死，按能拿到的样本继续
                if not ttfb_samples:
                    return r
                break
            if r_single.ttfb_ms:
                ttfb_samples.append(r_single.ttfb_ms)
            # 吞吐只在第一次采（后续只测 TTFB 抖动，省流量）
            if not r.body and r_single.body:
                r.body, r.bytes_read = r_single.body, r_single.bytes_read
                r.status, r.ctype = r_single.status, r_single.ctype
    if r.dead and not ttfb_samples:
        return r
    r.ok = True
    r.ttfb_ms, r.ttfb_jitter_ms = ttfb_stability(ttfb_samples)
    r.elapsed = 0.0   # 多次采样后该字段不再用于标定，置 0 让标定走独立通道
```

**`_probe()` 透传抖动**（L685 后追加）：

```python
    e.ttfb_jitter_ms = s.ttfb_jitter_ms
    e.seg_ttfb_ms = s.ttfb_ms      # 现在 s.ttfb_ms 是 N 次中位数，更稳
```

**改 `score()` 引入稳定性权重**（替换 L690-706）：

```python
def score(e):
    """原版加权 + 稳定性惩罚。

    stability = 1 - min(jitter/600ms, 0.5)：抖动 600ms 以上最多扣 50% 速度分。
    这样「偶尔 200ms、经常 1500ms」的抖动源会被「稳定 400ms」的源压过去。
    """
    if not e.ok:
        return 0
    speed_ms = e.seg_ttfb_ms or e.ttfb_ms
    speed = 1.0 - min(max(speed_ms, 0), 3000) / 3000.0
    stability = 1.0 - min(getattr(e, "ttfb_jitter_ms", 0) / 600.0, 0.5)
    bitrate_term = min(e.bitrate / 12000.0, 1.0) if e.bitrate > 0 else 0.0
    h = e.res_h if e.res_h > 0 else height_of(e.quality)
    res_term = min(h / 1920.0, 1.0) if h > 0 else 0.0
    q = 0.6 * bitrate_term + 0.4 * res_term
    return int(math.floor(25 + 40 * speed * stability + 35 * q + 0.5))
```

> 成本提醒：N=3 会让探测总请求量约翻 3 倍。按当前 `MAX_ENTRIES=30000`、`DEFAULT_PROBE_BUDGET=900s` 估算仍在预算内；若实测超时，把 `TTFB_SAMPLE_N` 降为 2，仍能算出标准差。

### 2.2 Host 级测速共享（把预算留给不同域名）

**问题现状：** 一个大列表里 `cctv1/ccc.tv/live` 和 `cctv2/ccc.tv/live` 是同一 host，当前逐条探测，重复消耗同一域名的 RTT/带宽。

**新增 host 级缓存**（插在常量区之后）：

```python
from urllib.parse import urlparse
import threading

_HOST_CACHE = {}                 # host -> (ttfb_ms, jitter_ms, ok, expire_ts)
_HOST_LOCK = threading.Lock()
HOST_CACHE_TTL = 1800            # 30 分钟内复用同 host 的测速结论

def host_of(url):
    try:
        return (urlparse(url).hostname or "").lower()
    except Exception:
        return ""
```

**改 `_probe()` 开头命中缓存**（L637 之后插入）：

```python
    host = host_of(e.url)
    now = time.time()
    if host:
        with _HOST_LOCK:
            hit = _HOST_CACHE.get(host)
        if hit and hit[3] > now and hit[2]:
            # 同 host 已测过：复用延迟/抖动，跳过网络
            e.ttfb_ms, e.ttfb_jitter_ms = hit[0], hit[1]
            e.seg_ttfb_ms = hit[0]
            e.ok, e.probed = True, True
            e.first_seg = e.url
            e.quality = quality_of(e)
            return
```

**改 `probe()` 成功后回写缓存**（L620-629）：

```python
def probe(e, allow_private):
    try:
        _probe(e, allow_private)
        if e.ok:
            e.stale = False
            host = host_of(e.url)
            if host:
                with _HOST_LOCK:
                    _HOST_CACHE[host] = (
                        e.seg_ttfb_ms or e.ttfb_ms,
                        getattr(e, "ttfb_jitter_ms", 0),
                        True,
                        time.time() + HOST_CACHE_TTL,
                    )
    except Exception as ex:
        e.ok, e.note = False, f"探测异常: {type(ex).__name__}"
    finally:
        e.probed = True
```

**`allocate_entries()` 增加 host 配额**（可选，进一步省预算）：在 L747 的 `seen` 去重旁加一个 `host_count` 计数，同一 host 最多保留 `MAX_PER_HOST=40` 条进入探测：

```python
    MAX_PER_HOST = 40
    host_count = Counter()
    ...
    for e in lst:
        if e.url in seen:
            continue
        h = host_of(e.url)
        if h and host_count[h] >= MAX_PER_HOST:
            dropped += 1
            continue
        seen.add(e.url)
        if h:
            host_count[h] += 1
        q.append(e)
```

### 2.3 国内测速方案（self-hosted + Docker）

**改 `.github/workflows/update-live.yml` 支持变量切换 runner：**

```yaml
name: update-live
on:
  schedule:
    - cron: "17 */6 * * *"
  workflow_dispatch:

permissions:
  contents: write

concurrency:
  group: update-live
  cancel-in-progress: false

jobs:
  build:
    # 默认海外 Runner；在国内 NAS/VPS 上把 repo variable RUNNER_LABEL 设为 self-hosted 即切换到国内视角
    runs-on: ${{ vars.RUNNER_LABEL || 'ubuntu-latest' }}
    timeout-minutes: 55
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Build live sources
        env:
          PROBE_WORKERS: "16"      # 国内视角可适度调高；海外建议 8
        run: python3 scripts/build_live.py --seeds sources/seeds.json --out output --min-ok 50 --probe-budget 1800
      - name: Commit if changed
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add output/
          if git diff --cached --quiet; then echo "No changes"; else
            git commit -m "chore: update live sources $(date -u +'%Y-%m-%d %H:%M UTC')"
            git push
          fi
```

**self-hosted Runner 注册（国内 NAS/VPS，以 Docker 为例）：**

```bash
# 1) 在 GitHub 仓库 Settings → Actions → Runners → New self-hosted runner 拿到 REGISTRATION_TOKEN
# 2) 用官方镜像起 runner（国内机，测速视角即国内）
docker run -d --name gh-runner --restart unless-stopped \
  -e RUNNER_REPO=https://github.com/<用户名>/<仓库名> \
  -e RUNNER_TOKEN=<REGISTRATION_TOKEN> \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/actions-runner-controller/actions-runner:latest

# 3) 仓库 Settings → Secrets and variables → Actions → Variables 新建：
#    RUNNER_LABEL = self-hosted
```

**不用 Actions、纯本地定时（群晖/OpenMediaVault 通用）：**

```dockerfile
# Dockerfile（放在仓库根目录）
FROM python:3.12-slim
WORKDIR /app
COPY scripts/ /app/scripts/
COPY sources/ /app/sources/
CMD ["python3", "scripts/build_live.py", "--seeds", "sources/seeds.json", "--out", "output", "--min-ok", "50"]
```

```bash
# 宿主机 crontab：每 6 小时跑一次，输出挂载到宿主机
# crontab -e
17 */6 * * * docker run --rm -v /volume1/docker/live-output:/app/output tv-live-aggregator:latest >> /volume1/docker/live.log 2>&1
```

> 关键收益：国内 Runner 直接消除「海外节点把国内 CDN 源误判为不可用」的系统性偏差，这比任何评分权重调整都有效。

---

## 任务三：动态实时择优（极客方案，可选）

静态 M3U 做不到「播放瞬间实时重排」。给出两套轻量方案。

### 架构图

```mermaid
flowchart LR
    A[播放器请求 /live.m3u] --> B{FastAPI 服务}
    B --> C[读 live.json 缓存]
    B --> D[实时探测 Top-N 源<br/>TTFB/抖动]
    C --> E[按 实时延迟×稳定性×历史成功率 重排]
    D --> E
    E --> F[返回 M3U<br/>首条=此刻最优]
    F --> A
    G[定时任务更新 live.json] --> C
```

### 方案 A：FastAPI 实时重排（推荐，核心伪代码）

```python
# realtime.py（新增，依赖：pip install fastapi uvicorn）
from fastapi import FastAPI
from fastapi.responses import PlainTextResponse
import json, time, os, asyncio

app = FastAPI()
CACHE = {"data": None, "ts": 0}
LIVE_JSON = "output/live.json"
REALTIME_TTL = 60          # 实时探测结果缓存 60 秒，避免每次请求都打爆源站

def load_data():
    if time.time() - CACHE["ts"] > REALTIME_TTL or CACHE["data"] is None:
        with open(LIVE_JSON, encoding="utf-8") as f:
            CACHE["data"] = json.load(f)
        CACHE["ts"] = time.time()
    return CACHE["data"]

def host_port(url):
    """从 URL 拆出 (host, port)，供 TCP 首包探测用。"""
    from urllib.parse import urlparse
    u = urlparse(url)
    return u.hostname, u.port or (443 if u.scheme == "https" else 80)

async def quick_probe(url):
    """只测 TCP 建连首包耗时，2 秒超时，用 asyncio 并发（非完整 HTTP TTFB，够用且极轻）。"""
    t = time.monotonic()
    try:
        _, writer = await asyncio.wait_for(
            asyncio.open_connection(*host_port(url)), timeout=2.0)
        writer.close()
        return int((time.monotonic() - t) * 1000)
    except Exception:
        return 99999

@app.get("/live.m3u", response_class=PlainTextResponse)
async def live_m3u():
    data = load_data()
    lines = ["#EXTM3U"]
    for grp in data["groups"]:
        for ch in grp["channels"]:
            srcs = ch["sources"]
            # 实时探测前 N 条（默认 5），并发测首包
            lat = await asyncio.gather(*[quick_probe(s["url"]) for s in srcs[:5]])
            for s, ms in zip(srcs[:5], lat):
                # 综合分：实时延迟越低越好，叠加静态 score 与带宽达标
                rank = ms - s.get("score", 0) * 2 - (500 if s.get("bandwidth_ok") else 0)
                s["_rank"] = rank
            ordered = sorted(srcs[:5], key=lambda s: s["_rank"])
            for s in ordered:
                lines.append(f'#EXTINF:-1 tvg-name="{ch["name"]}" group-title="{grp["group"]}",{ch["name"]}')
                lines.append(s["url"])
    return "\n".join(lines)
```

```bash
uvicorn realtime:app --host 0.0.0.0 --port 8000
# 播放器配置地址填 http://<你的服务器>:8000/live.m3u
```

### 方案 B：Nginx 故障转移（零代码，适合纯分发）

```nginx
location /live.m3u {
    # 主源挂了自动切备用源（只在整源不可达时切，频道级回退仍靠 M3U 多线路）
    proxy_pass https://cdn.jsdelivr.net/gh/<用户名>/<仓库名>@main/output/live.m3u;
    proxy_next_upstream error timeout http_502 http_503 http_504;
    proxy_connect_timeout 5s;
    proxy_read_timeout 10s;
    error_page 502 503 504 = @fallback;
}
location @fallback {
    proxy_pass https://raw.githubusercontent.com/<用户名>/<仓库名>/main/output/live.m3u;
}
```

> 选型建议：普通用户用静态 M3U（线路级回退已够）；极客玩家部署方案 A，能拿到「此刻真实最低延迟」的排序。方案 B 只做整源级兜底，不解决线路级择优。

---

## 任务四：重写 README（降低配置门槛）

**完整替换版：**

```markdown
# tv-live-aggregator

自动抓取公开 IPTV 列表、测速、按「延迟 + 稳定性 + 带宽」加权排序，每 6 小时生成固定地址的 M3U/TXT/JSON/订阅配置。逻辑还原自「影视仓接口助手 V3.0」的直播源模块。

> ⚠️ **免责声明与合规说明**：本项目仅用于**个人学习与技术研究测试**。所聚合的直播流来自公开网络，版权归各权利方所有。请遵守你所在地区的法律法规，**不要用于公开传播、商业运营或任何侵权用途**。因使用本项目产生的任何后果由使用者自行承担。

## WebHTV 傻瓜式三步接入（推荐）

1. **填配置地址**：WebHTV → 设置 → 配置地址 → 粘贴：
   `https://cdn.jsdelivr.net/gh/<用户名>/<仓库名>@main/webhtv.json`
2. **开启智能切源**：设置 → 直播 → 打开「**自动切换 / 智能切源 / 线路回退**」（不同版本叫法不同）。这一步是关键：M3U 里同一频道已内置多条线路，开启后首条卡顿会自动切下一条。
3. **调整超时**：设置 → 直播 → 超时时间设为 **8~10 秒**。太短会把慢但能播的源误杀，太长则卡顿等待久。

完成 → 进入「直播」页 → 8 个分组、打开即播首条最优线路。

## 为什么首条会卡？怎么解决？

- **原因**：首条是「测速时延迟最低」的源，但测速是 6 小时前在 GitHub 海外节点做的。你的网络环境、源站瞬时抖动都可能让它此刻不是最优。
- **解决 1**：开启上面的「自动切换」，卡顿会自动切到下一条（已内置）。
- **解决 2**：把超时设为 8~10 秒，避免等太久。
- **解决 3（进阶）**：部署「动态实时择优」服务（见 [实时择优方案](#任务三动态实时择优极客方案可选)），每次请求都按当前网络重排，`首条=此刻最优`。
- **解决 4**：若长期不准，把工作流 runner 切到国内 self-hosted（见下文「国内测速」），从根源消除海外视角偏差。

## 其他播放器订阅地址

| 格式 | 地址 |
|---|---|
| M3U（FongMi/TVBox/影视仓/WebHTV） | `https://raw.githubusercontent.com/<用户名>/<仓库名>/main/output/live.m3u` |
| TXT（分组格式） | `https://raw.githubusercontent.com/<用户名>/<仓库名>/main/output/live.txt` |
| JSON（含评分/带宽/抖动） | `https://raw.githubusercontent.com/<用户名>/<仓库名>/main/output/live.json` |
| WebHTV 配置（含主备源） | `https://cdn.jsdelivr.net/gh/<用户名>/<仓库名>@main/webhtv.json` |

## 国内测速（self-hosted）

GitHub 海外 Runner 会把只对国内开放的源误判为不可用。将仓库 Variable `RUNNER_LABEL` 设为 `self-hosted`，并在国内 NAS/VPS 注册 runner，即可用国内视角测速。详见 `DEPLOY.md`。

## 本地运行

```bash
python3 scripts/build_live.py --seeds sources/seeds.json --out output
```

## 常用调整

- 增删源：编辑 `sources/seeds.json`。
- 单频道保留条数：`--per-channel 5`。
- 探测并发：`PROBE_WORKERS`（海外建议 8~16）。
- TTFB 采样次数：`TTFB_SAMPLE_N`（默认 3，调低可加快探测）。
```

---

## 落地优先级建议（按投入产出比）

| 顺序 | 任务 | 收益 | 风险 |
|---|---|---|---|
| 1 | M3U 加 `tvg-chno`/`tvg-logo`/UA + 多分组（任务一 1.2） | 高：立刻解决乱序、黑屏 | 低 |
| 2 | webhtv.json 主备 + 占位符（任务一 1.1） | 高：开箱即用 | 低 |
| 3 | TTFB 方差惩罚（任务二 2.1） | 中：治抖动源 | 低 |
| 4 | self-hosted 国内测速（任务二 2.3） | 高：根治海外偏差 | 中：需用户有国内机器 |
| 5 | host 级共享（任务二 2.2） | 中：省探测预算 | 中：缓存一致性 |
| 6 | 实时择优服务（任务三） | 高但重：极客玩法 | 中：需常驻服务 |
| 7 | README 重写（任务四） | 高：降低门槛 | 低 |

建议先落地 1、2、7（纯输出层，零探测风险），再评估 3、4。需要我把某一项直接改成代码并提交吗？告我序号即可。
