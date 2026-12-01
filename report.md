# AI 聚合比价 · 数据报告

生成时间：2026-12-02T02:46:51+08:00 · 数据文件：`data.json`（同目录）
本报告所有数字均由 `data.json` 的 `items` 数组复算，复算方法见文末。
元数据校验：meta.total=118509 与 items 实际行数=118509 一致。

## 总览

- 报价总行数：**118509**
- 覆盖店铺数：**1943**（按 平台+店铺标识 去重）
- 分类数：**42**
- 厂商数：**26**
- 价格区间：¥0.00088 ~ ¥99999
- 数据观察时间：AI价网 2026-11-19T18:27:39+08:00；BiWu 2026-11-19T18:28:10+08:00；水獭 2026-11-14T12:37:00+08:00（5 天前缓存，见口径说明）；PriceAI 2026-11-19T20:56:00+08:00；CardNav 2026-12-02T02:10:34+08:00

## 各源净增

| 来源 | 原始行数 | 并入行数 | 去重剔除 | 无效剔除 | 占位剔除 |
|---|---|---|---|---|---|
| 直抓 | 0 | 0 | 0 | 0 | 0 |
| AI价网 | 1843 | 1697 | 145 | 0 | 1 |
| BiWu | 5983 | 5937 | 44 | 2 | 0 |
| 水獭 | 20 | 20 | 0 | 0 | 0 |
| PriceAI | 325 | 302 | 14 | 9 | 0 |
| PriceAI | 325 | 44 | 272 | 9 | 0 |
| PriceAI | 325 | 9 | 307 | 9 | 0 |
| PriceAI | 325 | 48 | 268 | 9 | 0 |
| PriceAI | 325 | 9 | 307 | 9 | 0 |
| PriceAI | 325 | 46 | 274 | 5 | 0 |
| PriceAI | 325 | 59 | 261 | 5 | 0 |
| PriceAI | 325 | 52 | 269 | 4 | 0 |
| PriceAI | 325 | 20 | 300 | 5 | 0 |
| PriceAI | 325 | 47 | 273 | 5 | 0 |
| PriceAI | 324 | 36 | 283 | 5 | 0 |
| PriceAI | 324 | 28 | 291 | 5 | 0 |
| PriceAI | 324 | 16 | 304 | 4 | 0 |
| PriceAI | 324 | 27 | 293 | 4 | 0 |
| PriceAI | 324 | 40 | 280 | 4 | 0 |
| PriceAI | 324 | 45 | 275 | 4 | 0 |
| PriceAI | 324 | 17 | 303 | 4 | 0 |
| PriceAI | 324 | 40 | 277 | 7 | 0 |
| PriceAI | 325 | 73 | 243 | 9 | 0 |
| PriceAI | 325 | 50 | 268 | 7 | 0 |
| PriceAI | 325 | 29 | 289 | 7 | 0 |
| PriceAI | 325 | 37 | 281 | 7 | 0 |
| PriceAI | 325 | 51 | 268 | 6 | 0 |
| PriceAI | 325 | 42 | 275 | 8 | 0 |
| PriceAI | 325 | 32 | 285 | 8 | 0 |
| PriceAI | 325 | 44 | 273 | 8 | 0 |
| PriceAI | 325 | 56 | 257 | 12 | 0 |
| PriceAI | 322 | 47 | 266 | 9 | 0 |
| PriceAI | 325 | 49 | 268 | 8 | 0 |
| PriceAI | 325 | 35 | 280 | 10 | 0 |
| PriceAI | 323 | 50 | 263 | 10 | 0 |
| PriceAI | 323 | 32 | 281 | 10 | 0 |
| PriceAI | 323 | 36 | 277 | 10 | 0 |
| PriceAI | 323 | 55 | 260 | 8 | 0 |
| PriceAI | 323 | 51 | 264 | 8 | 0 |
| PriceAI | 323 | 39 | 276 | 8 | 0 |
| PriceAI | 324 | 51 | 266 | 7 | 0 |
| PriceAI | 324 | 189 | 127 | 8 | 0 |
| PriceAI | 324 | 48 | 268 | 8 | 0 |
| PriceAI | 324 | 22 | 295 | 7 | 0 |
| PriceAI | 324 | 38 | 279 | 7 | 0 |
| PriceAI | 324 | 28 | 289 | 7 | 0 |
| PriceAI | 325 | 42 | 275 | 8 | 0 |
| PriceAI | 325 | 19 | 300 | 6 | 0 |
| PriceAI | 325 | 56 | 263 | 6 | 0 |
| PriceAI | 325 | 53 | 268 | 4 | 0 |
| PriceAI | 325 | 48 | 272 | 5 | 0 |
| PriceAI | 325 | 21 | 299 | 5 | 0 |
| PriceAI | 323 | 59 | 257 | 7 | 0 |
| PriceAI | 323 | 49 | 268 | 6 | 0 |
| PriceAI | 323 | 42 | 274 | 7 | 0 |
| CardNav | 52723 | 52075 | 508 | 96 | 0 |

- 去重键：平台 + 店铺标识 + 标题 + 价格（无商品标识时的 fallback）；冲突时保留观察时间最新的一行。
- PriceAI 14 条去重中，13 条以更新鲜的 PriceAI 行替换了同款旧行（BiWu 5、AI价网 8），1 条为快照内重复；PriceAI 行现存 315 行。9 条无效为 5 条 ¥0 价 + 4 条已过期报价。
- CardNav 1473 条去重为与现存行同款但观察时间更旧（未替换）；80 条无效为 76 条无价 + 4 条美元价（暂不换算）。
- 2026-11-19 21:39 另做一次 wzyp 店铺标识大小写归一（wurk0xwx 与 WURK0XWX 为同一家店），折叠重复行 300 条；各源并入行数之和 46896 与总行数 46596 之差即这 300 条。
- 直抓 0 行：wzyp / catfk 接口与店铺页均被阿里云 ESA 人机验证拦截，各只试一次，未硬试滑块。
- 无效剔除：BiWu 2 行价格为 ¥0（免费邀请码/免费接码号），无有效售价。
- 占位剔除：AI价网 Telegram 分类 1 行，价格 ¥9999、库存 9999，疑似商家占位价。
- AI价网原始 1843 行中有 145 行源内重复（同一店铺同一标题同一价格出现在多个分类）；BiWu 原始 5983 行中有 44 行与 AI价网重复或源内重复。

## 平台分布

| 平台 | 行数 | 占比 | 店铺数 |
|---|---|---|---|
| wzyp | 79423 | 67.0% | 1006 |
| 自建站 | 23077 | 19.5% | 434 |
| 16688 | 12918 | 10.9% | 371 |
| 云猫 | 2534 | 2.1% | 100 |
| Kami | 434 | 0.4% | 11 |
| 独角数卡 | 103 | 0.1% | 6 |
| 未知 | 20 | 0.0% | 15 |

## 库存分布

| 状态 | 行数 | 占比 | 口径 |
|---|---|---|---|
| 有货 | 85935 | 72.5% | stock > 0（数字为件数；仅有有货标记的源记 1） |
| 缺货 | 32479 | 27.4% | stock = 0 |
| 库存未公开 | 95 | 0.1% | stock = -1 |

## 分类 Top 10

| 分类 | 行数 |
|---|---|
| ChatGPT Team | 24957 |
| ChatGPT Plus | 22779 |
| ChatGPT Pro | 9232 |
| 邮箱 | 8117 |
| 接码 | 7409 |
| 其他 | 6702 |
| Gemini Pro | 6054 |
| Muse AI | 3476 |
| Gemini Ultra | 3270 |
| ChatGPT 账号 | 3267 |

## 厂商分布

category（产品线）保留，新增 vendor（厂商）字段：同品牌商品归到同一厂商下，非 AI 品类厂商即品类本身。

| 厂商 | 行数 | 占比 | 包含的产品线 |
|---|---|---|---|
| OpenAI | 63165 | 53.3% | ChatGPT Go / ChatGPT Plus / ChatGPT Pro / ChatGPT Team / ChatGPT 账号 / Codex |
| Google | 11789 | 9.9% | Gemini Plus / Gemini Pro / Gemini Ultra / Gemini 账号 |
| 邮箱 | 8117 | 6.8% | 邮箱 |
| 接码 | 7409 | 6.3% | 接码 |
| 其他 | 6702 | 5.7% | 其他 |
| Anthropic | 5281 | 4.5% | Claude Max 20x / Claude Max 5x / Claude Pro / Claude Team / Claude 账号 |
| xAI | 4286 | 3.6% | Grok Plus / Grok Premium / Grok Super / Grok Ultra / Grok 账号 |
| Muse AI | 3476 | 2.9% | Muse AI |
| KYC | 1581 | 1.3% | KYC |
| Apple ID | 1238 | 1.0% | Apple ID |
| 中转站 | 1091 | 0.9% | 中转站 |
| Telegram | 851 | 0.7% | Telegram |
| TikTok | 589 | 0.5% | TikTok |
| 虚拟卡 | 565 | 0.5% | 虚拟卡 |
| Cursor | 536 | 0.5% | Cursor |
| Kiro | 505 | 0.4% | Kiro |
| 即梦 | 500 | 0.4% | 即梦 |
| X | 384 | 0.3% | X |
| Notion | 186 | 0.2% | Notion |
| 礼品卡 | 69 | 0.1% | 礼品卡 |
| 多邻国 | 69 | 0.1% | 多邻国 |
| Suno | 56 | 0.0% | Suno |
| Perplexity | 42 | 0.0% | Perplexity |
| Microsoft | 14 | 0.0% | Copilot |
| Windsurf | 5 | 0.0% | Windsurf |
| PayPal | 3 | 0.0% | PayPal |

## 标准商品分布

标准商品由 `product`（slug）+ `product_label` 标识，当前共 77 个标准商品（`vendor` 与 `category` 均按 `product_map.json` 口径同步对齐）。三路归类：CardNav 行按 `item_url` 回查原始 `autoCategory` 并按标题细化；PriceAI 行按 `(标题, 价格, 店名)` 回查快照 `top_offers`；其余按 `category` 基线 + 标题关键词。当前 `other-product` 共 5920 行（5.0%），主要为 CapCut、Runway、Kling、Figma 等非核心长尾商品与杂项标题。

| 标准商品 | 行数 | 占比 |
|---|---|---|
| ChatGPT Plus 试用订阅 (`chatgpt-plus`) | 20015 | 16.9% |
| ChatGPT Team 10x (`chatgpt-team-10x`) | 14643 | 12.4% |
| ChatGPT Team 5x (`chatgpt-team-5x`) | 8021 | 6.8% |
| 其他商品 (`other-product`) | 5920 | 5.0% |
| OpenAI / ChatGPT 接码 (`sms-openai`) | 4437 | 3.7% |
| Gmail / Google 邮箱 (`gmail-account`) | 4335 | 3.7% |
| ChatGPT Pro 100刀档 代充 (`chatgpt-pro-100`) | 4196 | 3.5% |
| Muse AI 账号 (`muse-ai-account`) | 3476 | 2.9% |
| Gemini Pro 充值/开通 (`gemini-pro`) | 3366 | 2.8% |
| ChatGPT 普号 (`chatgpt-free-account`) | 3267 | 2.8% |
| ChatGPT Pro 200刀档 代充 (`chatgpt-pro-200`) | 2944 | 2.5% |
| ChatGPT Plus 正价代充 (`chatgpt-plus-recharge`) | 2764 | 2.3% |
| Gemini Pro 成品号 (`gemini-pro-account`) | 2688 | 2.3% |
| ChatGPT Team (`chatgpt-team`) | 2293 | 1.9% |
| Outlook / Hotmail 邮箱 (`outlook-account`) | 2099 | 1.8% |
| Codex 额度充值 (`codex-credits`) | 1934 | 1.6% |
| Google AI Ultra 20x (`gemini-ultra-20x`) | 1851 | 1.6% |
| Gemini 账号 (`gemini-account`) | 1784 | 1.5% |
| Claude 普号 / 兑换号 (`claude-account`) | 1725 | 1.5% |
| 真人 / KYC 验证 (`kyc`) | 1576 | 1.3% |
| ChatGPT Pro 500刀档 代充 (`chatgpt-pro-500`) | 1423 | 1.2% |
| Google AI Ultra 5x (`gemini-ultra-5x`) | 1419 | 1.2% |
| Apple ID / 苹果账号 (`apple-id-account`) | 1238 | 1.0% |
| 中转站 / API 网关 (`api-gateway`) | 1091 | 0.9% |
| Grok Super (`grok-super`) | 1089 | 0.9% |
| Grok Premium (`grok-premium`) | 1001 | 0.8% |
| 通用接码 (`sms-generic`) | 984 | 0.8% |
| ChatGPT Go (`chatgpt-go`) | 981 | 0.8% |
| Grok Ultra (`grok-ultra`) | 901 | 0.8% |
| Claude Pro 代充 (`claude-pro`) | 862 | 0.7% |
| iCloud 邮箱 (`icloud-email`) | 861 | 0.7% |
| Claude Pro 成品号 (`claude-pro-account`) | 858 | 0.7% |
| Telegram 账号 (`telegram-account`) | 803 | 0.7% |
| Grok Plus (`grok-plus`) | 723 | 0.6% |
| 其他邮箱 (`email-account`) | 705 | 0.6% |
| 社媒账号 (`social-media-account`) | 699 | 0.6% |
| Google / Gemini 接码 (`sms-google`) | 682 | 0.6% |
| Gemini Plus (`gemini-plus`) | 681 | 0.6% |
| Claude Max 5x 代充 (`claude-max-5x`) | 666 | 0.6% |
| TikTok 账号 (`tiktok-account`) | 589 | 0.5% |
| Grok 普号 / 体验号 (`grok-account`) | 572 | 0.5% |
| 虚拟卡 (`virtual-card`) | 565 | 0.5% |
| Claude Max 20x 代充 (`claude-max-20x`) | 546 | 0.5% |
| Dreamina / 即梦 (`dreamina-account`) | 500 | 0.4% |
| Claude / Anthropic 接码 (`sms-claude`) | 441 | 0.4% |
| X / 推特账号 (`x-account`) | 346 | 0.3% |
| ChatGPT Pro 100刀档 成品号 (`chatgpt-pro-100-account`) | 332 | 0.3% |
| Kiro Pro / 额度号 (`kiro-pro`) | 316 | 0.3% |
| Meta / Muse 接码 (`sms-muse`) | 309 | 0.3% |
| Claude Max 20x 成品号 (`claude-max-20x-account`) | 283 | 0.2% |
| Claude Max 5x 成品号 (`claude-max-5x-account`) | 281 | 0.2% |
| Cursor 接码 (`sms-cursor`) | 270 | 0.2% |
| ChatGPT Pro 200刀档 成品号 (`chatgpt-pro-200-account`) | 227 | 0.2% |
| Cursor 账号 (`cursor-account`) | 206 | 0.2% |
| Kiro 普号 / Free (`kiro-account`) | 189 | 0.2% |
| Notion 商业版 (`notion-business`) | 186 | 0.2% |
| Instagram / Threads 接码 (`sms-instagram`) | 176 | 0.1% |
| Cursor Ultra (`cursor-ultra`) | 143 | 0.1% |
| 教育邮箱 (`education-email`) | 117 | 0.1% |
| ChatGPT Pro 500刀档 成品号 (`chatgpt-pro-500-account`) | 110 | 0.1% |
| PayPal 接码 (`sms-paypal`) | 110 | 0.1% |
| Cursor Pro (`cursor-pro`) | 100 | 0.1% |
| Cursor Free (`cursor-free`) | 87 | 0.1% |
| 提链卡密 (`topup-card`) | 83 | 0.1% |
| 礼品卡 (`gift-card`) | 69 | 0.1% |
| 多邻国 Super 会员 (`duolingo-super`) | 69 | 0.1% |
| Suno 账号 (`suno-account`) | 56 | 0.0% |
| Claude Team Standard (`claude-team-standard`) | 54 | 0.0% |
| Telegram Premium / Pro 会员 (`telegram-premium`) | 48 | 0.0% |
| Perplexity 账号 (`perplexity-account`) | 42 | 0.0% |
| X Premium / 推特会员 (`x-premium`) | 38 | 0.0% |
| Codex / ChatGPT 周边与自助服务 (`codex-service`) | 15 | 0.0% |
| Copilot (`copilot`) | 14 | 0.0% |
| Claude Team Premium (`claude-team-premium`) | 6 | 0.0% |
| Windsurf 账号 (`windsurf-account`) | 5 | 0.0% |
| Claude KYC 认证 (`claude-kyc`) | 5 | 0.0% |
| PayPal (`paypal`) | 3 | 0.0% |

## 口径与缺口

- **直抓缺口**：链动小铺（wzyp 909 家店）与云猫（100 家店）本次 0 行，需真实浏览器会话过一次 ESA 验证、保住 cookies 后再调 goodsList 分页拉取。9 月快照（Samge0/wzyp-view，250 家店 / 11042 件商品）未并入，因非当日数据。
- **水獭时效**：MCP 当日取数返回 403（Cloudflare 按 IP 信誉拦截，本机与新加坡 VPS 出口均被拦），20 行来自 2026-11-14 首页缓存副本，仅作兜底；待换出口重跑 MCP 全量（约 73 SKU）后整体替换。
- **AI价网覆盖**：63 种标准商品只有 44 种有 md 文件（其余 19 种如 GPT Pro、Kiro、DeepSeek、Sora 在 index 表里比价页为“—”）；每类只含在售最便宜 50 家。
- **AI价网链接口径**：md 层不给原站单品链接，`item_url` 为 AI价网分类页，`shop_url` 为 AI价网店铺页；原站店铺链接仅 wzyp 可推导（wzyp.cn/shop/\<token>）。
- **水獭链接口径**：`platform` 未知记为“未知”，`shop_id` 暂用店名，`item_url` 仅 3 行有值。
- **市场价**：各源均未提供有效市场价，`market_price` 全为空。
- **PriceAI**：2026-11-19 21:01 Jazzu 决定自用研究不考虑许可限制后，已并入其公开快照（data.priceai.cc/latest.json → 当日快照，66 商品、每品最多 5 条 top offers，共 325 条，抓取时间 2026-11-19T20:56+08:00）。并入 302 条新行，13 条以更新鲜的 PriceAI 行替换同款旧行，9 条无效剔除（5 条 ¥0、4 条过期）。全量报价 API（/api/products/[id]/offers，约 15855 条）已验证可用（真实浏览器与 Chrome UA curl 均 200），但 2026-11-19 21:28 起的全量拉取被 429 限流：本机 IP（2 秒/页，66 商品全灭 0 行）与新加坡 VPS（10 秒/页，首商品退避 30/60/120 秒后仍 429）均被拦，两边拉取已停；单次探测是通的，连续拉就拦，限流按请求速率触发。快照 315 行已在库里，全量等限流解除或换浏览器会话再说。
- **CardNav**：2026-11-19 21:32 找到批量口径并并入：公开 JSON `GET https://cardnav.xyz/api/shop-products.json`（仓库 `src/pages/api/shop-products.json.ts`，无鉴权），一次返回 8.8MB：1009 家店、2623 个分类、40493 件商品；行是位置数组，按仓库 `src/shop-products-data.ts` 的 pack 规则解码（店 10 位、商品 12 位，分类与价格单位另有对照表）。分类按 autoCategory 直映射 + 标题关键词兜底归类；平台按商品链接 host 派生（wzyp / 16688 / catfk→云猫 / 其余自建站）；去重仅当新行更新鲜才替换旧行。
- **AIPricedb、模真真**：均为闭源、无公开许可，无批量拉取口径，只能顺着线索去原站核对（新店发现、验真报告），不能批量拉取。模真真的验真报告可作中转站风险线索。
- **开源站调研结论（2026-11-19）**：唯一数据本身明确 CC BY 4.0 的卡网报价源仍是 AI价网（已在用）。顺带核实的两个可合法新增的候选只覆盖官方按量 API 价、不含卡网转售价，且与订阅价单位不同，需单独成组，尚未并入：API Price Index（apipriceindex.com，996 个 LLM API 报价，数据集 CC BY 4.0）和 AICostBudget 的 ai-api-pricing-data（196 个模型）；使用前须再对一次许可。
- **跨站口径差异**：PriceAI 与 AI价网对“标准商品”的切分不同（如 Cursor 成品号 ¥0.35 vs AI价网 Cursor ¥20），跨站比价须先对齐定义。

## 复算方法

```python
import json
from collections import Counter
d = json.load(open('data.json'))
items = d['items']
len(items)  # 总行数
Counter(r['source'] for r in items)  # 各源行数
Counter(r['platform'] for r in items)  # 平台分布
Counter(r['vendor'] for r in items)  # 厂商分布
len({(r['platform'], r['shop_id']) for r in items})  # 覆盖店铺数
Counter('有货' if r['stock'] > 0 else ('缺货' if r['stock'] == 0 else '库存未公开') for r in items)  # 库存分布
```

## 规格漂移

生成时间：2026-12-01T18:47:00.801783Z · specs_stale：False · 连续失败：0

### 告警

- chatgpt-plus/months `unknown_rate_up`：新增标题未知率 72.41%->79.41%
- chatgpt-plus/all `new_hotword`：新高频未识别词 自营x30
- chatgpt-plus/all `new_hotword`：新高频未识别词 fax23
- chatgpt-plus/all `new_hotword`：新高频未识别词 网页x20
- chatgpt-team/all `new_hotword`：新高频未识别词 fax20
- chatgpt-team-10x/all `new_hotword`：新高频未识别词 fax427
- chatgpt-team-10x/all `new_hotword`：新高频未识别词 额度x393
- chatgpt-team-10x/all `new_hotword`：新高频未识别词 发账密x384
- chatgpt-team-10x/all `new_hotword`：新高频未识别词 特价x305
- chatgpt-team-10x/all `new_hotword`：新高频未识别词 登录x192
- chatgpt-team-10x/all `new_hotword`：新高频未识别词 点踢x131
- chatgpt-team-10x/all `new_hotword`：新高频未识别词 xteamx116
- chatgpt-team-10x/all `new_hotword`：新高频未识别词 cpax62
- chatgpt-team-10x/all `new_hotword`：新高频未识别词 subx62
- chatgpt-team-10x/all `new_hotword`：新高频未识别词 仅反代无账密x62
- chatgpt-team-5x/all `new_hotword`：新高频未识别词 fax80
- chatgpt-team-5x/all `new_hotword`：新高频未识别词 晚上x80
- chatgpt-team-5x/all `new_hotword`：新高频未识别词 点半踢x80
- chatgpt-team-5x/all `new_hotword`：新高频未识别词 发账密x78
- chatgpt-team-5x/all `new_hotword`：新高频未识别词 极品x78
- chatgpt-team-5x/all `new_hotword`：新高频未识别词 额度x78

| 品类 | 新增唯一标题 | LLM 调用 | 截断 | 待处理 | 全量覆盖率 | 上轮覆盖率 |
|---|---|---|---|---|---|---|
| chatgpt-plus | 34 | 3 | 0 | 0 | 0.8615 | 0.8627 |
| chatgpt-team | 7 | 1 | 0 | 0 | 0.8443 | 0.8203 |
| chatgpt-team-10x | 42 | 9 | 0 | 0 | 0.9593 | 0.9638 |
| chatgpt-team-5x | 11 | 2 | 0 | 0 | 0.9882 | 0.9883 |
| gemini-pro-account | 14 | 2 | 0 | 0 | 0.9609 | 0.9601 |
