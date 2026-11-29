# 堪培拉房源监测

监测 **allhomes.com.au + realestate.com.au** 上 **3 房以上、2 卫以上、$700,000 以下** 的在售房源
（含 Greater Queanbeyan NSW），每日自动跑一次，把新上架和降价挑出来。

自动运行时间：**每天 12:30（AEDT）**。这个时间点来自实测：65 套在售房源的上架时间戳显示
周四占 48%（周五 20%），时段集中在 9:00–15:00、峰值 10–11 点，8 点前全周仅 1 套。
12:30 跑能把「当天的上架」当天看到，延迟控制在 3 小时内。

## 跑一次

```bash
python monitor.py              # 抓两个来源 + 比对 + 重绘看板（3~4 分钟）
python monitor.py --no-rea     # 只抓 allhomes，跳过浏览器（约 40 秒）
python monitor.py --render-only  # 只重绘看板，不抓取
```

看板输出：`index.html`，浏览器直接打开。

首次建立基线用 `--baseline`：记录全部现有房源，但不会把它们全部标成「新上」。

REA 那半程会自己拉起一个**专用 Edge 实例**（独立配置目录 `.edgereal`，窗口摆在屏幕外，
跑完自动关掉），不碰你平时用的浏览器窗口。需要 Node 22+，`node` 要在 PATH 里。

## 改条件

改 `monitor.py` 顶部的 `CONFIG`：

```python
CONFIG = {
    "max_price": 700_000,   # 预算上限
    "min_beds": 3,          # 最少卧室
    "min_baths": 2,         # 最少卫生间
    "include_nsw": True,    # False = 只看 ACT，排除 Queanbeyan
}
```

改完直接重跑。`data/state.json` 记录已有房源，只看新变化就保留它；想重新建基线就删掉它再用 `--baseline`。
状态键用的是「街道 + 区名」而不是各站的房源 id，所以同一套房换了门户站登也不会被当成两套。

`search_cap` 是**抓取**上限，`max_price` 才是**筛选**条件。抓取故意放宽到 $900k 再本地筛，
原因见下面的「数据源的坑」。设成 `None` 就是完全不加价格过滤（64 页、约 3200 套），
但会混进 400 多套无法判断价格的拍卖房，不建议。

## 卧室档位（1 / 2 / 3+ 房）

页头有一排档位按钮，默认停在 `min_beds / min_baths` 那一档（现在是 **3+ 房 2+ 卫**）。

- **3+ 房是唯一的「被跟踪」档位**：新上 / 降价 / 下架、strata 占价比、allhomes 自动估值，
  全部只在这一档做，因为它才是每天要盯的那批房源。
- 「新上」的口径是**近 3 个日历日**（今天含在内），由页面用 `firstSeen` 现算，
  不是「上一次抓取新增」：抓取一天可能跑两次，第二次当然没有新增，那个口径会整天显示 0。
  排序「最新上架」也按 `firstSeen` 倒序，不再只是把标记过的排到前面。
- **1 房 / 2 房是补充档位**，由 `pick_lowbed()` 从**同一份 allhomes 抓取结果**里捞出来。
  allhomes 会忽略自己的卧室筛选参数（见下面的坑 1），所以这份抓取本来就含 1–7 房的全部数据，
  扩成可选**不需要多抓一次**，也不会多碰一次 Kasada。
- 这两档默认**不抓详情页**：没有 strata 金额、没有 AVM 估值，那一列空白，
  也没有新上 / 降价（`isNew` 恒为 false）。页面上的说明条写明了这一点，别当成 bug。
- 想补 strata 就加 `--enrich-lowbed N`，一次最多读 N 个详情页（默认 `lowbed_enrich = 80`，
  也就是每次调度顺带补 80 页、约 2 分钟）。实测单页 **1.35 s / 350 KB**，加 0.2 s 节流约 1.55 s，
  所以 919 套全量约 **24 分钟**：`--enrich-lowbed 5000` 跑一次就清空，之后靠缓存（TTL 30 天）增量。
- ⚠️ 缓存只记「读到了页面」的结果。**抓失败不写缓存**——否则一次网络抖动会把几百套房源
  记成「广告里没写物业费」，30 天内都不再重试。每 40 页落一次盘，中途被打断也能续。

数据是拆开存的，因为 1/2 房的行数是 3+ 房的 4 倍多（919 套 vs 203 套）：

| 文件 | 内容 |
|---|---|
| `index.html` | **自包含**单个文件，1/2/3+ 全部内联，`file://` 直接打开即可用 |
| `share/index.html` | 发布用外壳，只内联 3+ 房（~185KB）；切到 1/2 房时才去取 `lowbed.json` |
| `share/lowbed.json` | 1/2 房那份数据（~265KB），只保留渲染要用的字段 |

拆开是为了公网首屏：整包内联会变成 ~800KB，冷启动那 5 秒里再多等几秒就很难看。
`lowbed.json` 用相对路径取，公网每个资源都要 `?sharecode=`，模板里的 `sharePath()` 会带上。
（注意：`share/` 里**没有** `.gz`，压缩是打包发布时由 `combined-site/build.py` 统一生成的。）

`--render-only` 需要用 `data/current.json` 里的 `lowbed` 字段；旧文件没有这个键时，
可以拿 `data/all_rows.json` 重算一遍（不用联网）：

```bash
python -c "import json,sys; sys.argv=['monitor.py','--render-only']; import monitor; \
raw=json.load(open('data/all_rows.json'))['allhomes']; cur=json.load(open('data/current.json')); \
cur['lowbed']=monitor.pick_lowbed(raw, monitor.CONFIG); \
json.dump(cur, open('data/current.json','w'), ensure_ascii=False, indent=1)"
```

`--render-only` 重绘时**沿用上一次抓取的变更集**（新上 / 降价 / 下架），它和结果一起存在
`data/current.json` 的 `changes` 字段里；老文件没有这个字段时，按 `state.json` 的
`first_seen` / `price_history` 还原（仅当那天只跑过一次才准）。
⛔ **别把这里改回传空集**：重绘出来的看板会把「新上」清成 0，而这件事不报错、不告警，
只会安静地发到线上。2026-11-20 就这么错过一次。

## 怎么筛

筛选条分**两排，两个独立维度，取交集**：

- **类型**（单选）：`全部类型 / Apartment / Unit / Townhouse / House / 其他`。
  Studio、Duplex、Villa 和 allhomes 没标类型的（显示 `—`）统一归「其他」——合计只有二十来套，
  各开一个按钮会盖住真正要用的四个。选中某一类型后，行内那个类型小标签隐藏（每行都印一遍是噪音）。
- **价格档位**（单选）：`全部 / 近 3 天 / 降价 / 固定价 / 起价 / 价格待核实 / 估值够得着 / 双源都收录 / 仅 ACT`。
  「近 3 天」由页面用 `firstSeen` 现算，不是「上一次运行新增」：抓取一天可能跑两次，
  第二次当然没有新增，那个口径会整天显示 0。

搜索框和排序叠加在两排之上；切卧室档位时两排的选择都保留。

## 价格怎么分档

| 档位 | 含义 | 例子 |
|---|---|---|
| **固定价 / 区间** | 报价或区间**上限** ≤ $700k | `$689,000`、`$650,000 - $695,000` |
| **起价** | 只有下限，能谈但有往上走的余地 | `$659,000+`、`Offers over $490,000` |
| **价格待核实** | 拍卖 / 议价 / 完全不公开价 | `Auction 31/10/26`、`By negotiation` |

三档都进列表，各自有筛选按钮。区间一律按**上限**判定，不按下限——
`$550,000 - $2,000,000` 这种上限超预算 15% 以上的区间直接丢掉，不占「待核实」的位置。

## 拍卖 / 议价房源有没有价格参考

分两层，别混：

**1. 中介指导价（priceGuide）——没有。** 实测 52 套 allhomes 的待核实房源，
`"priceGuide": null` **52/52**，页面上直接写着
"This agent hasn't provided a price guide yet. Contact them directly to..."。
所以「指导价」这一层是空的，不是我偷懒没抓。

**2. 站点自动估值（priceEstimate）——有，覆盖 45/65。** allhomes 详情页里带一段
Domain 的 AVM 结果：

```json
"priceEstimate":{"__typename":"PriceEstimate","lower":770000,"medium":900000,
                 "upper":1030000,"confidence":"HIGH","lastUpdated":"2026-10-17"}
```

置信度分布：HIGH 41 套、MEDIUM 1 套，其余没有值（REA 独家的 13 套在 allhomes 上没有页面，自然也没有估值）。
看板把它显示在价格下面一行小字，例如 `估值 $550k–$730k`；
**估值下限仍在 $700k 内的**加一个「估值够得着」标签，并可单独筛选（今天 18 套）。

⚠️ 三条使用纪律：
- 这是**站点的模型**，不是业主要价，也不是我的预测。只能判断「值不值得打电话」，不能当报价依据。
- **不参与筛选**：估值超预算的房源不会因为估值被删掉，仍留在「价格待核实」里，只是排在后面
  （待核实列表按估值下限升序排，够得着的先出现）。
- 归属已验证：45 个页面里 `priceEstimate` **每页最多 1 条**，逐条与缓存比对**不一致 0 条**。
  这条必须查——同一页面如果还渲染"相似房源"的估值，取第一条就会把别人的数字安到这个地址上。

## 数据源的坑（都实测过，别踩第二次）

**1. allhomes 的价格筛选会把无价拍卖房按「内部估价」过滤掉。**
验证：105 Petterd St, Page（4房2卫拍卖）在不加筛选时存在，加 `?price=-900000` 就消失，
加到 `?price=-1500000` 又出现。它没有公开指导价，allhomes 用内部估价参与筛选。
所以只按 $700k 搜会漏掉"估价偏高但实际可能便宜"的拍卖房。放宽到 $900k 抓取可以捞回大部分。

**2. 两家站的卧室/卫生间筛选参数都不能信——都得本地过滤。**

- **allhomes**：试了 7 种写法（`bedrooms=3-any`、`bedrooms=3`、`minbedrooms=3`…），
  结果全部返回同一个数字。服务端完全忽略，只有价格参数生效。
- **realestate.com.au**：`?maxPrice=` / `?minBeds=` 会被 canonical 直接抹掉；
  只认**路径段**。`with-3-bedrooms-between-0-700000-in-…` 有效（标题变成
  "3 Bedroom Properties or more"，结果 222 套 / 9 页）。
- **卫浴段是无效的**：`with-3-bedrooms-with-2-bathrooms-between-0-700000-…` 的 canonical
  会被改回 `with-3-bedrooms-between-0-700000-…`，标题只剩 "3 Bedroom"，
  抓下来 24 张卡里 10 张是 1 卫。换成 `between-0-700000-with-3-bedrooms-with-2-bathrooms-…`
  同样的结果。**两种顺序都试过，卫浴条件一律被丢弃。**
  → 所以 REA 只按「价格 + 卧室」抓，卫浴本地筛（222 套里筛掉 80 套 1 卫的）。

**3. REA 的封锁是真的，但绕得过——代价是要开真浏览器。**

REA 挂 Kasada（`KPSDK` 挑战脚本），HTTP 层直连一律 429；带完整浏览器头、
用 `--headless --dump-dom` 跑 JS 三次，拿到的都只是 768 字节的挑战页。
换成**有头 Edge + `--remote-debugging-port`**，用 CDP 的 `Page.navigate` +
`Runtime.evaluate` 读 `document.documentElement.outerHTML`，就能拿到 1.3~1.6 MB 的真页面。
关键点是「有头」——挑战要靠真实的渲染环境才解得开。

`tools/rea_crawl.js` 就是这套东西：Node 22 自带的 `WebSocket` 说 CDP，
逐页导航、等卡片渲染出来、存 HTML，最后由 `parse_rea.py` 解析。

**4. 两家到底重叠多少——现在有数了：**

合并后 191 套里，**98 套（51%）在两个网站都登了**。也就是说只看一家会漏掉大约一半。
REA 侧还多带来 20 套只有它有「起价」的房源。
（这条以前是空白，因为抓不到 REA，只能猜。）

**5. 中介官网没有独家房源，不值得写 70 个爬虫。**
从 allhomes 房源卡里提取出 110 家中介，82 家找到官网，73 个独立域名，69 个能正常访问。
但实测抽查：homebyholly 全部在售房源里，符合条件且带明确价格的，allhomes 一个不漏。
（中途我把页面上的 `Land Value: $585,000` 误读成要价，误判过一次"中介站有独家低价房"，
已核实是假阳性——那是土地估值，房源本身仍是拍卖无价。）
注意这条只说明"中介官网这一侧没有增量"，不涉及门户站之间。

## 一个源挂了会怎样

- **allhomes 挂** → 直接报错退出，不写看板。它是主源，拿不到就没有可信结果。
- **REA 挂**（Node 不在、Edge 起不来、退出码非 0）→ 打印原因，继续用 allhomes 出看板，
  并**跳过「下架」判定**。否则 90 多套只在 REA 登的房源会集体变成"已售"，全是假警报。
- 合成一条记录时优先选**能证明在预算内**的那个价格。若胜出的一条完全没价、
  另一条有价，就采用另一条的价，并在看板上标「价格来自 XX」。

## 文件

| 文件 | 作用 |
|---|---|
| `parse_allhomes.py` | 解析 allhomes 搜索结果卡片 |
| `parse_rea.py` | 解析 REA 搜索页 DOM（含 schema.org Residence 图取邮编） |
| `monitor.py` | 编排：抓取、合并、过滤、比对变化、渲染看板 |
| `template.html` | 看板模板（数据以 JSON 内联注入） |
| `index.html` | 生成的看板，自包含（1/2/3+ 房全内联，双击可开） |
| `share/index.html` | 发布用的外壳（3+ 房内联，1/2 房按需取 `lowbed.json`，不含 data/ 与源码） |
| `share/lowbed.json` | 1/2 房那份数据，只在切档位时下载 |
| `make_poster.py` | 生成 `poster.html`（750px 宽、数据写死、无 JS），截图成微信长图 |
| `../canberra-YYYY-MM-DD.png` | 当天的分享长图，1500px 宽 |
| `../tools/shot.js` | 整页截图（`--screenshot` 会按窗口裁切，必须用 CDP 的 `captureBeyondViewport`） |
| `../tools/rea_crawl.js` | REA 多页爬虫（CDP 驱动有头 Edge） |
| `../tools/cdp_probe.js` | 手机视口诊断：量 `scrollWidth` 并点名横向溢出的元素 |
| `../combined-site/` | 一个链接的入口页：`3br/` + `history/` 两个子应用。`build.py` 从各自产物装配并生成 `.gz`，`serve.py` 是带预压缩的静态服务（发布时必须用它，否则退回不压缩） |
| `data/state.json` | 已见房源 + 价格历史（键 = 街道\|区名） |
| `data/current.json` | 本次抓取结果 |
| `data/all_rows.json` | 两源原始抓取结果，留着核对覆盖率 |
| `data/detail_cache.json` | 无价房源的详情页价格缓存 |
| `data/estimate_cache.json` | 站点估值（AVM）缓存，7 天过期 |
| `data/rea_raw/page-N.html` | 本次 REA 页面转储，可离线复跑解析 |

## 在手机 / 微信里看

看板是纯静态单文件，`share/index.html` 就是给外网用的那份（只有 HTML，不含 `data/`、不含 Python）。
发布后的链接可以直接在微信里打开，也可以转发。

`@media(max-width:640px)` 下做了手机版：统计卡改 3 列、筛选条改成可横滑的单行、
行内价格左对齐。**踩过的坑**：筛选条改成 `nowrap` 后，`.bar` 仍是横排 flex，
未设 `min-width:0` 的换行容器会被内容撑宽，整页超出视口、右侧全部被裁——
用 `tools/cdp_probe.js` 量 `document.documentElement.scrollWidth` 才定位到，肉眼看截图只会误判。

注意链接是**快照**：每天 12:30 的调度只重写本地文件，不会自动覆盖线上那份（覆盖线上需要你点头）。
要看最新数据，让线上同步一次即可。

**⚠️ 冷启动：** 托管沙箱空闲会休眠，**闲置后第一次打开仍有约 5 秒唤醒**（实测 TTFB 5.07s），
这一段是平台行为，页面侧压不掉。唤醒之后的传输已经优化过：网关**完全不压缩**（带不带
`Accept-Encoding` 都返回 184,620 B），所以 `combined-site/serve.py` 改成发预压缩的 `.gz`，
带宽又只有 ~45KB/s，这一改把在售页从 185KB→27KB、`lowbed.json` 265KB→23KB：

| | 优化前 | 优化后 |
|---|---|---|
| 3br 首屏（热） | 3.7 s | **1.3–1.6 s** |
| lowbed.json | 4.0–6.4 s | **1.5–2.8 s** |
| 历史看板 | 3.6–4.3 s | **1.9–2.3 s** |

冷启动合计从 7.5 s 降到约 5.6 s，热访问从约 4 s 降到约 1.4 s。想彻底没有那 5 秒，
只能换到不休眠的静态托管（GitHub Pages 之类），沙箱做不到。

在微信里那 5 秒仍像卡死，所以别把链接当唯一入口——重要场合直接发长图：

```bash
python make_poster.py     # 生成 poster.html
node ../tools/shot.js "file:///<abs>/poster.html" canberra-$(date +%F).png 750 2
```

长图内容 = 顶部四宫格数字 + 「估值够得着」全部 + 有明确报价里最便宜的 12 套，
不联网、不等待、可直接转发。

## 已知边界（别当它是全市场）

- **覆盖 allhomes + REA 两个门户**。Domain 官方 API（`api.domain.com.au`）没接——
  allhomes 本身就是 Domain 集团的堪培拉站，同一套组件，接 API 只加固 Domain 侧，
  对 REA 独家的房源没有帮助。
- **REA 只按「卧室 + 价格」抓，卫浴在本地筛**（原因见坑 2）。这只影响抓取页数，不影响准确性。
- **REA 抓取依赖本机装了 Edge 和 Node**。换机器、Edge 大版本升级、Kasada 换算法都可能失效；
  失效时脚本会明确报错并降级到只用 allhomes，不会悄悄少一半数据还装作正常。
- **「价格待核实」两类**：拍卖/议价没有中介指导价（只有站点估值兜底）；或者价格区间上限超预算。
- 站点估值是 allhomes 的模型，本工具**不训练也不修正**它；它算错了本工具也跟着错，
  只是把「业主没说」和「模型猜的」在措辞上分清楚了。
- 站点改版会导致解析失效。脚本会打印解析数量，若明显低于站点报告的总数（allhomes 1878 / REA 221），
  说明解析规则需要更新。
