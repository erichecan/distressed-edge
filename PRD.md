# 困境资产 Agent — 产品需求文档（PRD）

> 版本：v0.1 · 2026-06-10

---

## 一、产品定位

**DistressedEdge**（暂定名）是一个面向加拿大华人房地产投资者的困境资产情报 SaaS。

核心价值主张：把散落在十几个来源（税务拍卖站、破产管理人官网、政府公告）的困境资产信息，自动采集、AI 分类、统一呈现，让买家每周花 10 分钟就能扫完全国漏网机会。

目标客户：以 Bridgefar 为代表的华人商用地产投资人（商用优先），同时覆盖寻找 tax sale 机会的散户投资人。

---

## 二、核心功能模块

### 模块 1：多源采集器（Collectors）

| 采集器 | 数据源 | 采集方式 | 优先级 |
|--------|--------|----------|--------|
| Tax Sale 聚合 | OntarioTaxSales.ca / Tax Sales Hub / 各市政官网 | 定时爬取（结构化） | P0 |
| Receivership 破产管理人 | KSV / Deloitte / FTI / Alvarez / MNP / Richter 官网 | LLM 解析半结构化页面 | P0 |
| 政府公告 | Ontario Gazette / OSB（Office of the Superintendent of Bankruptcy）| PDF/HTML 解析 | P1 |
| 中文圈 | 51.ca / yorkbbs / 微信群（RSS/爬取） | 半结构化解析 | P1 |
| 商业平台 | Crexi / LoopNet / Spacelist | API/爬取（注意 ToS） | P2 |
| MLS (Power of Sale) | DDF feed（需 brokerage 合作关系） | CREA DDF API | P3 |

### 模块 2：标准化层（Normalizer）

将各源原始数据统一为标准 schema：

```
{
  id, source, source_url, scraped_at,
  asset_class,         // residential | commercial | industrial | land | hotel
  sub_type,            // condo | house | office | retail | warehouse | motel | hotel | land
  distress_type,       // tax_sale | power_of_sale | receivership | estate | private
  province, city, postal_code, lat, lng,
  price_asking,        // null if not listed
  price_assessed,      // MPAC assessed value
  min_tender,          // for tax sales
  key_dates,           // { tender_date, auction_date, deadline }
  raw_text,            // 原始描述文本
  status               // active | expired | sold
}
```

### 模块 3：AI 分类器（Classifier）

用 Claude API 对 raw_text 做三件事：
1. **sub_type 识别**：这是 office 还是 warehouse？是 motel 还是 full-service hotel？
2. **困境信号提取**：识别关键词（under power of sale / receiver / as-is where-is / tax arrears / court order）
3. **跨源去重**：同一资产在多个源出现，识别合并为一条记录

### 模块 4：评分过滤层

按买家 profile 打分（0-100），维度：
- 地区匹配（Ontario / BC / Alberta / 全国）
- 价格区间匹配
- 资产类别偏好
- 困境程度（tax arrears 金额 / receivership 状态）
- 是否 franchise-flagged（酒店品牌 flag）

### 模块 5：推送层

- **每周 Digest Email**：每周一早上 8 点，按评分排序的 Top 20 新增资产
- **实时 Alert**：高分资产（>80）立即推送（email + 未来支持微信/Telegram）
- **Web Dashboard**：可筛选、可收藏、可标记跟进状态

### 模块 6：SaaS 功能层

- 用户注册 / 登录（邮箱 + 密码，JWT）
- 买家 Profile 设置（地区偏好、资产类别、价格区间）
- 订阅计划（Freemium：每周 5 条 / Pro：无限制 + 实时 alert）
- Stripe 支付集成

---

## 三、数据模型（核心表）

```prisma
model Asset {
  id            String    @id @default(cuid())
  source        String    // "ontario_tax_sales" | "ksv" | "deloitte" | ...
  sourceUrl     String
  scrapedAt     DateTime
  assetClass    String    // residential | commercial | industrial | land | hotel
  subType       String    // condo | house | office | retail | warehouse | motel | hotel | land
  distressType  String    // tax_sale | power_of_sale | receivership | estate | private
  province      String
  city          String
  postalCode    String?
  lat           Float?
  lng           Float?
  priceAsking   Float?
  priceAssessed Float?
  minTender     Float?
  keyDates      Json      // { tender_date, auction_date, deadline }
  rawText       String    @db.Text
  status        String    @default("active") // active | expired | sold
  aiClassified  Boolean   @default(false)
  aiScore       Int?      // 0-100
  distressSignals String[] // extracted keywords
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
}

model User {
  id            String    @id @default(cuid())
  email         String    @unique
  passwordHash  String
  name          String?
  plan          String    @default("free") // free | pro
  createdAt     DateTime  @default(now())
  profile       UserProfile?
  savedAssets   SavedAsset[]
}

model UserProfile {
  id            String    @id @default(cuid())
  userId        String    @unique
  user          User      @relation(fields: [userId], references: [id])
  provinces     String[]  // ["ON", "BC", "AB"]
  assetClasses  String[]  // ["hotel", "industrial"]
  priceMin      Float?
  priceMax      Float?
  alertEnabled  Boolean   @default(true)
  digestDay     String    @default("monday")
}

model SavedAsset {
  id        String   @id @default(cuid())
  userId    String
  assetId   String
  user      User     @relation(fields: [userId], references: [id])
  asset     Asset    @relation(fields: [assetId], references: [id])
  notes     String?
  status    String   @default("watching") // watching | contacted | passed
  createdAt DateTime @default(now())
  @@unique([userId, assetId])
}

model ScraperRun {
  id          String   @id @default(cuid())
  source      String
  startedAt   DateTime
  completedAt DateTime?
  newCount    Int      @default(0)
  errorCount  Int      @default(0)
  status      String   // running | success | failed
}
```

---

## 四、页面 / API 路由

### Web 页面
| 路径 | 说明 |
|------|------|
| `/` | Landing page（产品介绍 + 注册入口） |
| `/signup` `/login` | 注册 / 登录 |
| `/dashboard` | 资产列表（支持筛选：省份、类别、困境类型、价格区间） |
| `/asset/[id]` | 资产详情页 |
| `/saved` | 收藏夹 |
| `/settings` | 买家 Profile 设置 + 订阅管理 |
| `/admin` | 后台：爬虫状态监控、手动触发采集（仅 admin 账号可见） |

### API 路由
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/auth/register` | 注册 |
| POST | `/api/auth/login` | 登录 |
| GET | `/api/assets` | 资产列表（分页 + 筛选） |
| GET | `/api/assets/[id]` | 资产详情 |
| POST | `/api/saved` | 收藏资产 |
| DELETE | `/api/saved/[id]` | 取消收藏 |
| GET `/PUT` | `/api/profile` | 读取 / 更新买家 Profile |
| POST | `/api/scrapers/run` | 手动触发采集（admin） |
| GET | `/api/scrapers/status` | 查看采集器状态 |
| POST | `/api/webhooks/stripe` | Stripe 支付回调 |

---

## 五、采集器技术规范

### Tax Sale 采集器（P0）

目标源：
- `ontariotaxsales.ca` — 安省主力，有结构化列表
- `taxsaleshub.ca` — 聚合多省
- 各市政官网（按需添加）

采集频率：每日一次（新 tender 一般周一公告）

关键字段提取：
- 物业地址 → geocoding → lat/lng
- 最低投标价（minimum tender）
- 截止日期
- 市政评估价（MPAC assessed value）

### Receivership 破产管理人采集器（P0）

目标公司（各有"active engagements"页面）：
- KSV Advisory: `ksv.ca/engagements`
- Deloitte Restructuring: `deloitte.com/ca/restructuring`
- FTI Consulting: `fticonsulting.com/ca`
- Alvarez & Marsal: `alvarezandmarsal.com/canada`
- MNP: `mnp.ca/insolvency`
- Richter: `richter.ca/restructuring`

采集方式：
1. 爬取 engagement 列表页
2. 用 Claude API 从非结构化文本提取：资产类型、地址、状态、contact info
3. 定期检查已有 engagement 是否更新（sold/closed）

采集频率：每日一次

---

## 六、开发阶段规划

### Phase 1：后端基础 + 两个核心采集器（2-3周）
- Next.js + Prisma + Neon 初始化
- JWT 认证系统
- Tax Sale 采集器（安省）
- Receivership 采集器（KSV + Deloitte）
- AI 分类器（Claude API）
- Admin 页面（手动触发 + 状态查看）
- 基础资产列表页（无需登录可看 5 条）

### Phase 2：SaaS 核心功能（2周）
- 用户注册 / Profile 系统
- 资产评分过滤（按买家偏好）
- 每周 Digest Email（Resend）
- 资产详情页 + 收藏功能

### Phase 3：订阅变现（1-2周）
- Stripe 订阅集成（Free / Pro 两档）
- 实时 Alert 推送
- 完整 Dashboard 筛选体验

### Phase 4：扩展采集源（持续）
- 政府公告（Ontario Gazette / OSB）
- 中文圈（51.ca / yorkbbs）
- 更多省份（BC / AB）
- 商业平台（Crexi，评估 ToS 后决定）

---

## 七、技术栈

| 层 | 技术 |
|----|------|
| 框架 | Next.js 14（App Router） |
| 数据库 ORM | Prisma |
| 数据库 | Neon（PostgreSQL） |
| UI 样式 | Tailwind CSS |
| UI 组件 | shadcn/ui |
| 语言 | TypeScript |
| AI 分类 | Claude API（claude-sonnet-4-6） |
| 爬虫 | Playwright（浏览器渲染） + Cheerio（静态HTML） |
| Email | Resend |
| 支付 | Stripe |
| 部署 | GCP Cloud Run（GitHub Actions CI/CD） |
| 定时任务 | Vercel Cron / Cloud Scheduler |

---

## 八、法律合规说明

- ✅ Tax sale + receivership + 政府公告：法定公开信息，采集无法律风险
- ✅ 51.ca / yorkbbs：公开论坛，聚合显示符合 fair use
- ⚠️ Crexi / LoopNet：有 ToS 限制，采集前核查条款
- ⛔ Realtor.ca（MLS）：CREA 积极执法，Phase 1-3 不碰，Phase 4 需 brokerage 合作 + DDF 授权

---

## 九、成功指标

| 指标 | Phase 1 目标 | Phase 3 目标 |
|------|-------------|-------------|
| 采集资产数/月 | 200+ | 1000+ |
| 注册用户 | 20（内测邀请） | 200 |
| 付费用户 | - | 20 |
| MRR | $0 | $1000 CAD |
