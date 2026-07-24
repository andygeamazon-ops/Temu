# 竞品数据字段定义

用于 `us-product-market-research` Skill 的 Step 2、Step 3 数据采集。所有字段都要求"来源可追溯"——没有页面证据的字段不要补写。

## 一、竞品样本表（每个竞品 1 行）

### 必备字段（无证据不要写）

| 字段 | 定义 | 数据类型 | 示例 |
|---|---|---|---|
| `platform` | 销售渠道 | string（Amazon/Walmart/eBay/Home Depot/品牌官网/...） | `Amazon US` |
| `url` | 详情页 URL | string（必须是工具实际返回的 URL） | `https://www.amazon.com/dp/B0XXXX` |
| `title` | 商品标题（页面原文截取前 160 字符） | string | `mDesign Plastic Drawer Organizer Tray` |
| `brand` | 品牌或店铺名 | string | `mDesign` |
| `price_usd` | 售价（USD，促销价与原价分开） | number | `19.99` |
| `list_price_usd` | 划线原价（若无则空） | number? | `29.99` |
| `currency` | 货币代码 | string（默认 USD） | `USD` |
| `in_stock` | 是否有货 | boolean | `true` |
| `rating` | 评分 | number 0-5 | `4.6` |
| `review_count` | 评价数 | number | `3214` |
| `sold_hint` | 销量线索（如 "10K+"、"Best Seller" 等页面原文） | string? | `10K+ bought in past month` |
| `ships_from` | 发货地（如 Amazon / Seller Fulfilled） | string? | `Amazon` |
| `page_status` | 页面状态 | enum：`ok` / `out_of_stock` / `unavailable` / `login_wall` / `captcha` | `ok` |

### 可选字段（仅在页面能拿到时写）

- `dimensions`：`12 x 8 x 3 inches`
- `material`：`clear acrylic`
- `features`：3-5 条关键功能，逗号分隔
- `package_includes`：包装清单
- `seller_type`：`first-party` / `third-party`
- `prime_eligible`：boolean

### 不允许的字段

- 不要写"潜在销量"（页面没显示）
- 不要写"月销量估算"（除非 Amazon 显示原文 "X bought past month"）
- 不要补 `list_price` —— 如果页面没划线价，留空

## 二、Temu 前端竞争模块字段（必做）

| 字段 | 定义 | 数据类型 | 示例 |
|---|---|---|---|
| `temu_search_url` | Temu 检索 URL | string | `https://www.temu.com/search_result.html?search_key=clear%20drawer%20organizer` |
| `search_keyword` | 检索关键词 | string | `clear drawer organizer` |
| `floor_price_usd` | 前 10 个最低售价（页面原文，不是结算价） | number | `1.89` |
| `floor_price_source` | 第几名/哪条商品 | string | `第 3 条商品` |
| `same_product_density` | 前 3 页同款（图片+标题高度相似）数量 | number | `42` |
| `density_label` | 红海 / 中等 / 蓝海 | enum | `红海` |
| `seller_count` | 可见的不同卖家数 | number | `12` |
| `data_method` | 数据获取方式 | enum：`web_fetch` / `browser_cdp` / `ego_lite` | `browser_cdp` |
| `soft_block_detected` | 是否触发软封（"sold out" 假页面） | boolean | `false` |

**红海/中等/蓝海阈值**：

- `> 20` 同款：红海（建议 PASS 或深度差异化）
- `5-20`：中等（需要差异化机会才能做）
- `< 5`：蓝海（强候选）

## 三、图片识别产物（图片输入时）

仅在用户给图片时使用：

| 字段 | 定义 | 数据类型 |
|---|---|---|
| `image_confidence` | 识别可信度 | enum：`high` / `medium` / `low` |
| `detected_category` | 推断品类 | string |
| `detected_subject` | 主体物 | string |
| `detected_material` | 推断材质（如可见） | string? |
| `detected_brand` | 可见品牌 logo | string? |
| `english_keywords` | 生成的英文检索词 | string[]（3-5 个） |
| `uncertain_items` | 无法确认的信息 | string[] |

`image_confidence` 判断标准：

- `high`：主体物明确、可见品牌/型号、品类无歧义
- `medium`：主体物清楚但材质/尺寸不明
- `low`：图片模糊、主体物不确定

## 四、成本表字段（Step 4）

```yaml
sourcing_cost:
  unit_price_rmb: 8.5         # 1688 拿货价（CNY）
  domestic_shipping_rmb: 1.5   # 国内运费
  packaging_rmb: 1.0           # 包装
  total_sourcing_rmb: 11.0

landing_cost_usd:
  freight_usd: 1.2             # 头程
  duty_tax_usd: 0.3            # 关税/税费
  platform_fee_pct: 0.10       # 平台佣金百分比
  platform_fee_usd: 0.6        # 平台佣金 USD
  fulfillment_fee_usd: 3.5    # 履约费（用户业务口径，固定 $3.5）
  warehouse_usd: 0.2           # 仓储
  ad_usd: 1.0                  # 广告预留
  return_loss_usd: 0.5         # 退货损耗预留
  total_landing_usd: 7.3

revenue_calc:
  temu_floor_price_usd: 12.99
  payout_ratio: 0.45           # Temu 卖家回款比例（用户业务口径 0.45）
  fx_rate: 7.2                 # 汇率（用户业务口径 7.2）
  payout_rmb: 12.99 * 0.45 * 7.2 = 42.08
  net_profit_rmb: 42.08 - 11.0 - 7.3 * 7.2 = 42.08 - 11.0 - 52.56 = -21.48

decision: PASS                # STRONG GO / GO / MARGINAL / PASS
decision_reason: 卷王价过低 + 履约成本占比超过回款
```

> 履约费口径：**USD 计，默认 $3.5/单**。若汇率换算为 RMB，必须明确标注换算依据。
