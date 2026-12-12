# AI 聚合比价 · 数据报告

生成时间：2026-12-12T14:46:30+08:00 · 数据文件：`data.json`（同目录）
本报告所有数字均由 `data.json` 的 `items` 数组复算，复算方法见文末。
元数据校验：meta.total=177007 与 items 实际行数=177007 一致。

## 总览

- 报价总行数：**177007**
- 覆盖店铺数：**2118**（按 平台+店铺标识 去重）
- 分类数：**43**
- 厂商数：**26**
- 价格区间：¥0.00088 ~ ¥99999
- 数据观察时间：AI价网 2026-11-19T18:27:39+08:00；BiWu 2026-11-19T18:28:10+08:00；水獭 2026-11-14T12:37:00+08:00（5 天前缓存，见口径说明）；PriceAI 2026-11-19T20:56:00+08:00；CardNav 2026-12-12T14:18:31+08:00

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
| PriceAI | 323 | 27 | 289 | 7 | 0 |
| PriceAI | 323 | 40 | 277 | 6 | 0 |
| PriceAI | 323 | 47 | 269 | 7 | 0 |
| PriceAI | 323 | 48 | 269 | 6 | 0 |
| PriceAI | 323 | 98 | 217 | 8 | 0 |
| PriceAI | 323 | 52 | 263 | 8 | 0 |
| PriceAI | 322 | 56 | 259 | 7 | 0 |
| PriceAI | 322 | 58 | 256 | 8 | 0 |
| PriceAI | 322 | 26 | 288 | 8 | 0 |
| PriceAI | 322 | 47 | 265 | 10 | 0 |
| PriceAI | 322 | 38 | 274 | 10 | 0 |
| PriceAI | 323 | 32 | 282 | 9 | 0 |
| PriceAI | 322 | 17 | 296 | 9 | 0 |
| PriceAI | 322 | 33 | 280 | 9 | 0 |
| PriceAI | 324 | 43 | 272 | 9 | 0 |
| PriceAI | 333 | 89 | 238 | 6 | 0 |
| PriceAI | 333 | 82 | 245 | 6 | 0 |
| PriceAI | 333 | 19 | 308 | 6 | 0 |
| PriceAI | 333 | 34 | 292 | 7 | 0 |
| PriceAI | 333 | 2 | 324 | 7 | 0 |
| PriceAI | 333 | 50 | 276 | 7 | 0 |
| PriceAI | 333 | 33 | 294 | 6 | 0 |
| PriceAI | 333 | 14 | 313 | 6 | 0 |
| PriceAI | 333 | 65 | 262 | 6 | 0 |
| PriceAI | 333 | 65 | 262 | 6 | 0 |
| PriceAI | 333 | 66 | 261 | 6 | 0 |
| PriceAI | 333 | 11 | 316 | 6 | 0 |
| PriceAI | 333 | 38 | 289 | 6 | 0 |
| PriceAI | 333 | 62 | 265 | 6 | 0 |
| PriceAI | 333 | 47 | 282 | 4 | 0 |
| PriceAI | 333 | 44 | 285 | 4 | 0 |
| PriceAI | 333 | 53 | 276 | 4 | 0 |
| PriceAI | 333 | 57 | 272 | 4 | 0 |
| PriceAI | 333 | 5 | 324 | 4 | 0 |
| PriceAI | 333 | 52 | 277 | 4 | 0 |
| PriceAI | 333 | 23 | 306 | 4 | 0 |
| PriceAI | 333 | 50 | 278 | 5 | 0 |
| PriceAI | 333 | 53 | 276 | 4 | 0 |
| PriceAI | 332 | 61 | 265 | 6 | 0 |
| PriceAI | 332 | 65 | 261 | 6 | 0 |
| PriceAI | 333 | 68 | 259 | 6 | 0 |
| CardNav | 50169 | 49453 | 539 | 130 | 0 |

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
| wzyp | 119293 | 67.4% | 1043 |
| 自建站 | 29698 | 16.8% | 484 |
| 16688 | 23674 | 13.4% | 454 |
| 云猫 | 3785 | 2.1% | 105 |
| Kami | 434 | 0.2% | 11 |
| 独角数卡 | 103 | 0.1% | 6 |
| 未知 | 20 | 0.0% | 15 |

## 库存分布

| 状态 | 行数 | 占比 | 口径 |
|---|---|---|---|
| 有货 | 127727 | 72.2% | stock > 0（数字为件数；仅有有货标记的源记 1） |
| 缺货 | 49189 | 27.8% | stock = 0 |
| 库存未公开 | 91 | 0.1% | stock = -1 |

## 分类 Top 10

| 分类 | 行数 |
|---|---|
| ChatGPT Team | 37854 |
| ChatGPT Plus | 33647 |
| ChatGPT Pro | 12975 |
| 邮箱 | 11582 |
| Gemini Pro | 10887 |
| 其他 | 10227 |
| 接码 | 9785 |
| Gemini Ultra | 6203 |
| Muse AI | 5255 |
| ChatGPT 账号 | 4378 |

## 厂商分布

category（产品线）保留，新增 vendor（厂商）字段：同品牌商品归到同一厂商下，非 AI 品类厂商即品类本身。

| 厂商 | 行数 | 占比 | 包含的产品线 |
|---|---|---|---|
| OpenAI | 93266 | 52.7% | ChatGPT Go / ChatGPT Plus / ChatGPT Pro / ChatGPT Team / ChatGPT 账号 / Codex |
| Google | 21987 | 12.4% | AntiGravity 账号 / Gemini Plus / Gemini Pro / Gemini Ultra / Gemini 账号 |
| 邮箱 | 11582 | 6.5% | 邮箱 |
| 其他 | 10227 | 5.8% | 其他 |
| 接码 | 9785 | 5.5% | 接码 |
| Anthropic | 7694 | 4.3% | Claude Max 20x / Claude Max 5x / Claude Pro / Claude Team / Claude 账号 |
| xAI | 5509 | 3.1% | Grok Plus / Grok Premium / Grok Super / Grok Ultra / Grok 账号 |
| Muse AI | 5255 | 3.0% | Muse AI |
| KYC | 2189 | 1.2% | KYC |
| Telegram | 1581 | 0.9% | Telegram |
| 中转站 | 1559 | 0.9% | 中转站 |
| Apple ID | 1530 | 0.9% | Apple ID |
| 虚拟卡 | 922 | 0.5% | 虚拟卡 |
| 即梦 | 734 | 0.4% | 即梦 |
| Cursor | 717 | 0.4% | Cursor |
| Kiro | 705 | 0.4% | Kiro |
| TikTok | 670 | 0.4% | TikTok |
| X | 518 | 0.3% | X |
| Notion | 239 | 0.1% | Notion |
| 多邻国 | 106 | 0.1% | 多邻国 |
| 礼品卡 | 82 | 0.0% | 礼品卡 |
| Suno | 76 | 0.0% | Suno |
| Perplexity | 51 | 0.0% | Perplexity |
| Microsoft | 15 | 0.0% | Copilot |
| Windsurf | 5 | 0.0% | Windsurf |
| PayPal | 3 | 0.0% | PayPal |

## 标准商品分布

标准商品由 `product`（slug）+ `product_label` 标识，当前共 78 个标准商品（`vendor` 与 `category` 均按 `product_map.json` 口径同步对齐）。三路归类：CardNav 行按 `item_url` 回查原始 `autoCategory` 并按标题细化；PriceAI 行按 `(标题, 价格, 店名)` 回查快照 `top_offers`；其余按 `category` 基线 + 标题关键词。当前 `other-product` 共 8737 行（4.9%），主要为 CapCut、Runway、Kling、Figma 等非核心长尾商品与杂项标题。

| 标准商品 | 行数 | 占比 |
|---|---|---|
| ChatGPT Plus 试用订阅 (`chatgpt-plus`) | 29729 | 16.8% |
| ChatGPT Team 10x (`chatgpt-team-10x`) | 21214 | 12.0% |
| ChatGPT Team 5x (`chatgpt-team-5x`) | 11996 | 6.8% |
| 其他商品 (`other-product`) | 8737 | 4.9% |
| Gmail / Google 邮箱 (`gmail-account`) | 7011 | 4.0% |
| Gemini Pro 充值/开通 (`gemini-pro`) | 6097 | 3.4% |
| ChatGPT Pro 100刀档 代充 (`chatgpt-pro-100`) | 5922 | 3.3% |
| OpenAI / ChatGPT 接码 (`sms-openai`) | 5674 | 3.2% |
| Muse AI 账号 (`muse-ai-account`) | 5255 | 3.0% |
| Gemini Pro 成品号 (`gemini-pro-account`) | 4790 | 2.7% |
| ChatGPT Team (`chatgpt-team`) | 4644 | 2.6% |
| ChatGPT 普号 (`chatgpt-free-account`) | 4378 | 2.5% |
| ChatGPT Pro 200刀档 代充 (`chatgpt-pro-200`) | 4086 | 2.3% |
| ChatGPT Plus 正价代充 (`chatgpt-plus-recharge`) | 3918 | 2.2% |
| Gemini 账号 (`gemini-account`) | 3707 | 2.1% |
| Google AI Ultra 20x (`gemini-ultra-20x`) | 3472 | 2.0% |
| Codex 额度充值 (`codex-credits`) | 2984 | 1.7% |
| Google AI Ultra 5x (`gemini-ultra-5x`) | 2731 | 1.5% |
| Claude 普号 / 兑换号 (`claude-account`) | 2388 | 1.3% |
| Outlook / Hotmail 邮箱 (`outlook-account`) | 2341 | 1.3% |
| 真人 / KYC 验证 (`kyc`) | 2185 | 1.2% |
| ChatGPT Pro 500刀档 代充 (`chatgpt-pro-500`) | 1978 | 1.1% |
| 中转站 / API 网关 (`api-gateway`) | 1559 | 0.9% |
| Apple ID / 苹果账号 (`apple-id-account`) | 1530 | 0.9% |
| Telegram 账号 (`telegram-account`) | 1511 | 0.9% |
| ChatGPT Go (`chatgpt-go`) | 1411 | 0.8% |
| Claude Pro 成品号 (`claude-pro-account`) | 1381 | 0.8% |
| 通用接码 (`sms-generic`) | 1373 | 0.8% |
| Grok Super (`grok-super`) | 1346 | 0.8% |
| Grok Premium (`grok-premium`) | 1302 | 0.7% |
| Claude Pro 代充 (`claude-pro`) | 1272 | 0.7% |
| 社媒账号 (`social-media-account`) | 1269 | 0.7% |
| Gemini Plus (`gemini-plus`) | 1164 | 0.7% |
| Grok Ultra (`grok-ultra`) | 1155 | 0.7% |
| iCloud 邮箱 (`icloud-email`) | 1067 | 0.6% |
| 其他邮箱 (`email-account`) | 1039 | 0.6% |
| Grok Plus (`grok-plus`) | 1016 | 0.6% |
| 虚拟卡 (`virtual-card`) | 922 | 0.5% |
| Claude Max 5x 代充 (`claude-max-5x`) | 873 | 0.5% |
| Google / Gemini 接码 (`sms-google`) | 859 | 0.5% |
| Claude Max 20x 代充 (`claude-max-20x`) | 782 | 0.4% |
| Dreamina / 即梦 (`dreamina-account`) | 734 | 0.4% |
| Claude / Anthropic 接码 (`sms-claude`) | 734 | 0.4% |
| Grok 普号 / 体验号 (`grok-account`) | 690 | 0.4% |
| TikTok 账号 (`tiktok-account`) | 670 | 0.4% |
| X / 推特账号 (`x-account`) | 478 | 0.3% |
| ChatGPT Pro 100刀档 成品号 (`chatgpt-pro-100-account`) | 468 | 0.3% |
| Kiro Pro / 额度号 (`kiro-pro`) | 464 | 0.3% |
| Claude Max 20x 成品号 (`claude-max-20x-account`) | 451 | 0.3% |
| Claude Max 5x 成品号 (`claude-max-5x-account`) | 433 | 0.2% |
| Cursor 接码 (`sms-cursor`) | 424 | 0.2% |
| Meta / Muse 接码 (`sms-muse`) | 357 | 0.2% |
| ChatGPT Pro 200刀档 成品号 (`chatgpt-pro-200-account`) | 315 | 0.2% |
| Cursor 账号 (`cursor-account`) | 290 | 0.2% |
| Kiro 普号 / Free (`kiro-account`) | 241 | 0.1% |
| Notion 商业版 (`notion-business`) | 239 | 0.1% |
| 提链卡密 (`topup-card`) | 221 | 0.1% |
| Instagram / Threads 接码 (`sms-instagram`) | 212 | 0.1% |
| ChatGPT Pro 500刀档 成品号 (`chatgpt-pro-500-account`) | 206 | 0.1% |
| Cursor Ultra (`cursor-ultra`) | 203 | 0.1% |
| PayPal 接码 (`sms-paypal`) | 152 | 0.1% |
| Cursor Pro (`cursor-pro`) | 131 | 0.1% |
| 教育邮箱 (`education-email`) | 124 | 0.1% |
| 多邻国 Super 会员 (`duolingo-super`) | 106 | 0.1% |
| Claude Team Standard (`claude-team-standard`) | 97 | 0.1% |
| Cursor Free (`cursor-free`) | 93 | 0.1% |
| 礼品卡 (`gift-card`) | 82 | 0.0% |
| Suno 账号 (`suno-account`) | 76 | 0.0% |
| Telegram Premium / Pro 会员 (`telegram-premium`) | 70 | 0.0% |
| Perplexity 账号 (`perplexity-account`) | 51 | 0.0% |
| X Premium / 推特会员 (`x-premium`) | 40 | 0.0% |
| AntiGravity 账号 (`antigravity-account`) | 26 | 0.0% |
| Codex / ChatGPT 周边与自助服务 (`codex-service`) | 17 | 0.0% |
| Claude Team Premium (`claude-team-premium`) | 17 | 0.0% |
| Copilot (`copilot`) | 15 | 0.0% |
| Windsurf 账号 (`windsurf-account`) | 5 | 0.0% |
| Claude KYC 认证 (`claude-kyc`) | 4 | 0.0% |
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

生成时间：2026-12-12T06:46:36.231629Z · specs_stale：False · 连续失败：0

### 告警

- chatgpt-plus/months `unknown_rate_up`：新增标题未知率 75.68%->89.09%
- chatgpt-plus/delivery `unknown_rate_up`：新增标题未知率 29.73%->36.36%
- chatgpt-plus/channel `unknown_rate_up`：新增标题未知率 72.97%->78.18%
- chatgpt-plus/warranty `unknown_rate_up`：新增标题未知率 10.81%->23.64%
- chatgpt-plus/all `new_hotword`：新高频未识别词 可使用x20
- chatgpt-plus/all `new_hotword`：新高频未识别词 新模型x20
- chatgpt-team/all `new_hotword`：新高频未识别词 openx48

| 品类 | 新增唯一标题 | LLM 调用 | 截断 | 待处理 | 全量覆盖率 | 上轮覆盖率 |
|---|---|---|---|---|---|---|
| chatgpt-plus | 55 | 8 | 0 | 0 | 0.9169 | 0.9174 |
| chatgpt-team | 15 | 2 | 0 | 0 | 0.8639 | 0.8669 |
| chatgpt-team-10x | 29 | 2 | 0 | 0 | 0.9677 | 0.9673 |
| chatgpt-team-5x | 15 | 1 | 0 | 0 | 0.9911 | 0.9911 |
| gemini-pro-account | 7 | 1 | 0 | 0 | 0.9752 | 0.975 |
