# 知识产权数据库与查询语法

用于 `us-product-market-research` Skill 的 Step 5（侵权初筛）。**这是初步筛查，不是 FTO 意见。**

## 一、商标查询

### USPTO TSDR（Trademark Status & Document Retrieval）

- URL：`https://tsdr.uspto.gov/`
- 检索词：品牌名、型号、商标序号（serial number / registration number）
- 输出字段：status（live / dead / pending）、owner、goods/services 类别、filing date
- 适用场景：核心品牌词、型号是否已被他人注册

### USPTO Search（Trademark Electronic Search System, TESS）

- URL：`https://tmsearch.uspto.gov/`
- 支持模糊检索：`acme*` 匹配 acme/acsme/acsmae 等近似词
- 必须分别查：
  - 完整品牌词
  - 品牌词 + 商品类（Class 35 retail、Class 21 kitchen、...）
  - 近似词（去元音、加后缀）

### 商标分类（Nice Classification）

- 第 21 类：家居、厨房用具
- 第 35 类：零售、电商服务
- 第 8 类：工具
- 第 9 类：3C 电子
- 第 14 类：首饰
- 第 18 类：包、伞
- 第 20 类：家具、装饰品
- 第 25 类：服饰
- 第 28 类：玩具、运动器材

查询时按产品实际落入的类别检索。

## 二、专利查询

### Google Patents

- URL：`https://patents.google.com/`
- 检索语法：
  - 关键词：`acrylic drawer organizer`
  - 申请人：`assignee:mDesign`
  - 公开号：`patent:US12345678B2`
- 过滤条件：
  - 国家：US（美国）
  - 类型：Utility Patent / Design Patent（**美国外观设计专利要单独查**）
  - 状态：Granted（已授权）vs Pending（申请中）
- 排序：按相关度或日期

### USPTO Patent Public Search

- URL：`https://ppubs.uspto.gov/`
- 高级检索语法（CPC/IPC 分类号）：
  - CPC B65D1/00：容器
  - CPC A47B88/00：抽屉
  - CPC A47L23/00：清洁工具
  - 设计专利：D + 6 位数字
- 检索后必查：权利人（assignee）、claims（权利要求书）、family（专利族）

### 设计专利（Design Patent）专项

- 区分于实用专利：
  - 实用专利保护功能/方法
  - 设计专利保护外观（线条、轮廓、装饰）
- 检索方法：用 Google Patents 过滤 `type:DESIGN`
- 重点比对：整体轮廓、独特布局、装饰纹样
- **功能相同 ≠ 外观相同**：但功能常见也不自动排除设计专利

## 三、图片/视频版权

### 1688 货源页面识别要点

每张图都要查：

- 是否含水印（供应商自己的除外）
- 是否含他人品牌 logo
- 是否含他人模特/真人照片
- 是否含第三方素材（背景图、装饰元素）
- 是否是盗用 Amazon/eBay 头部款主图

### 检查方法

1. Google 反向图片搜索：`https://images.google.com/`
2. TinEye：`https://tineye.com/`
3. 1688 主图直接保存后反向搜索

## 四、输出规范

报告中每个侵权结论必须包含：

- 数据库名（USPTO TSDR / Google Patents / ...）
- 检索词
- 检索日期
- 检索到的关键记录（注册号 / 专利号 / 权利人）
- 风险判断（高/中/低）

**禁止表述**：

- ❌ "无侵权"
- ❌ "无专利"
- ❌ "绝对安全"
- ❌ "通过初步检索未发现"（必须写"未检索到明确对应记录"）

**允许表述**：

- ✅ "初步未检索到明确对应记录"
- ✅ "需向供应商索要书面授权"
- ✅ "建议重新拍摄并替换主图"
- ✅ "建议专业 FTO 检索进一步确认"
