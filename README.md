# ZhuaTech CRM — 知华科技 CRM 社区源码版


## 导入核算台账并核对覆盖范围

入口：登录 /operations.html，打开「台账导入与校验」。本项目字段：记录编号、整单标价、整单折扣额、整单直接成本、最低毛利率%、本人折扣权限%。

1. 下载空白模板或填写示例。保存为 UTF-8 CSV，首行为表头，可重新排序。编号和数值务必按文本保存，日期用 YYYY-MM-DD，枚举用字段格式中列出的编码。最多 100 条，1 MiB。现有结果 CSV 与导入模板用途不同。
2. 仅追加会拒绝已有编号；按编号更新并新增会保留未提到的明细；替换全部可能移出旧记录。编号忽略大小写。点击「校验并预览」，核对新增、更新、相同与移出，查看调整前后值。有错误时可下载错误清单，修正原文件后再选取，整批不改动原表。
3. 涉及覆盖时先勾选确认。导入后执行核算；如已设基线可继续对照两期。仍在同一会话、未改变录入或核对日期时可撤销最近一次导入。切换账号、结束本次核算或刷新会清除预览和撤销缓存。

文件解析在当前浏览器完成，只有主动执行核算才向当前服务提交业务字段。此操作不向业务数据库写单，不执行审批或过账。导出文件需自行妥善保管。实现：[ledger-import.js](frontend/public/ledger-import.js)。

## 报价净毛利与折扣权限复核 · 两期差异复核

**共用电脑交接：** 点击「结束本次核算」清除本页凭据、输入、基线和结果。接口返回 401 或 403 时也会清除。此操作不退出原业务系统；交接前请另行退出原系统并妥善处理已下载文件。

登录 [专项业务核算](/operations.html)，核算后点击「设为基线」，调整本期明细或日期，重新核算并点击「对照两期」。同一编号忽略大小写，按结论定位恶化、改善及持续异常，展开指标即可核对折扣后报价、直接成本毛利、毛利率%、折扣比例%、超输入折扣权限。支持按变化类型筛选、导出带原值和新值的 CSV。缺失不等于整改完成，改善也可能仍待复核。

登录后 POST `/api/operations-review/movement`，提交 `{"baseline":原核算输入,"current":本期核算输入}`（两份均使用 evaluate 的请求格式，整体 256 KiB 及原解析预算）。服务端独立重算，不接受外部指定结论；无审批或业务写入。页面基线只在本次会话中暂存，重新加载后清除。

**追溯录入变化：** 对照两期时，可按编号、核算变化、录入变化联合筛选。录入对照按编号匹配，数值按十进制比较，1.00 与 1 视为相同。核对日期单列，新增和缺失不推算输入差值。CSV 按当前筛选分别列出输入和输出，差值为本期减基线。指标未变化不代表原始输入相同。

## 本次升级：报价净毛利与折扣权限复核

在整单折扣后同时核对贡献毛利底线和输入的个人折扣权限，识别低毛利报价及需升级审批的折扣。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

这是**只读核算**：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。
## 本次升级：销售线索阶段与赢单概率预检

支持 UTF-8 CSV 文件/粘贴预检、物理行定位、批次重复业务键检查、模板下载和安全 CSV 导出。

- 已赢单概率必须为100。
- 已丢单概率必须为0。

入口：`/preflight.html`（沿用现有后端认证）。预检不写库、不执行审批，也不替代主数据存在性、库存/余额锁定及正式入库事务校验。[规则、接口与边界说明](docs/BATCH-PREFLIGHT.md)。

[简体中文](README.md) | [English](README.en.md)

## 企业级增强：客户归属转移

新增销售权限、目标人员状态、客户容量、销售区域、保护客户、渠道冲突和在途商机交接检查，详见[客户归属转移治理](docs/ENTERPRISE_ACCOUNT_OWNERSHIP_TRANSFER.md)。

## 企业级增强：报价与毛利审批

新增客户/商机核验、价格版本、折扣权限、毛利底线、信用、法务、职责分离和审批路由，详见[报价审批治理](docs/ENTERPRISE_QUOTATION_APPROVAL.md)。

## 企业级增强：商机阶段门禁

新增客户联系授权、阶段证据、折扣权限、决策人、下一步计划和交付可行性联合校验，输出 `ADVANCE / REVIEW / BLOCKED` 决策，详见 [商机阶段门禁](docs/ENTERPRISE_OPPORTUNITY_GATE.md)。

## 企业级增强：客户主数据合并

新增重复客户合并治理，统一校验法律主体、数据归属、联系人授权、商机、合同、应收、服务工单、营销偏好、字段冲突、双负责人审批、职责分离和审计证据，详见[客户主数据合并治理](docs/ENTERPRISE_CUSTOMER_ACCOUNT_MERGE.md)。

[![License](https://img.shields.io/badge/license-Community_Source_Noncommercial-orange.svg)](LICENSE)
[![Java](https://img.shields.io/badge/Java-21-ED8B00.svg)](backend/pom.xml)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0-6DB33F.svg)](backend/pom.xml)
[![Vue](https://img.shields.io/badge/Vue-3-42b883.svg)](frontend/package.json)

ZhuaTech CRM（知华 CRM）是由 **[知华科技（上海如静知华信息科技有限公司）](https://www.zhuatech.cn/)** 提供源码的移动客户关系管理系统。项目采用 Java、Spring Boot、Vue 3、H5 和 MySQL 构建，包含客户、联系人、销售商机、跟进记录和销售任务等 CRM 基础能力，可用于个人学习 Java CRM、Vue CRM、销售管理系统和客户管理系统的设计与实现。

> [!IMPORTANT]
> **使用限制：本工程仅允许个人用于非商业性的学习、研究与技术交流，不得用于任何商业用途。企业内部使用、生产部署、SaaS、项目交付、咨询实施、二次开发后销售或其他直接、间接商业使用，均须事先取得上海如静知华信息科技有限公司的书面商业授权。完整条款请阅读 [LICENSE](LICENSE)。**

> 本项目为“源码开放/社区源码版”，因包含非商业限制，不属于 OSI 定义的开源软件。

> 官方网站：[https://www.zhuatech.cn/](https://www.zhuatech.cn/) · 商业授权、深度开发、私有化部署与定制功能，请联系知华科技。

## 可解释线索评分

`POST /api/crm/insights/lead-score` 将客户匹配度、购买意向、互动活跃度、沉默天数、预算和决策人触达情况组合为 0—100 分，返回 `HOT / WARM / COLD` 分级和下一步销售动作。评分规则保持透明，适合在此基础上接入企业自己的线索字段与权重。

## 功能特性

- 客户管理：客户档案、等级、状态、来源、行业、负责人和下次跟进日期
- 联系人管理：客户联系人、主要联系人、职位、电话、邮箱和备注
- 销售商机：预计金额、销售阶段、成交概率、预计成交日期和下一步计划
- 跟进记录：电话、微信、拜访、邮件等方式，跟进内容与后续行动可追溯
- 销售任务：关联客户、优先级、截止日期、完成状态和个人任务清单
- 销售工作台：客户数量、进行中商机、预计销售漏斗、待跟进和待办统计
- 权限基础：管理员、销售经理、销售人员角色及销售数据范围控制
- 移动 H5：面向手机端的客户卡片、商机推进、快速拨号与跟进录入
- 工程能力：JWT、MySQL 迁移、Docker Compose、Nginx 和 GitHub Actions CI

## 技术架构

| 层级 | 技术 |
| --- | --- |
| H5 前端 | Vue 3、Vite、Vant、Pinia、Vue Router、Axios |
| Java 后端 | Java 21、Spring Boot、Spring Security、Spring Data JPA、Flyway |
| 数据库 | MySQL 8.4（测试环境可使用 H2） |
| 部署 | Docker、Docker Compose、Nginx |

后端使用 `cn.zhuatech.crm` 根包名，前后端通过 REST API 解耦。详细设计见 [架构文档](docs/ARCHITECTURE.md) 和 [API 文档](docs/API.md)。

## 5 分钟启动

前置条件：Docker Desktop / Docker Engine 24+ 与 Docker Compose v2。以下方式仅供个人非商业学习环境使用；商业或生产部署前须取得书面授权。

```bash
cp .env.example .env
docker compose up --build -d
```

浏览器访问：<http://localhost:8088>

| 类型 | 账号 | 密码 |
| --- | --- | --- |
| 销售体验 | `demo` | `Demo@2026` |
| 销售经理 | `manager` | `Demo@2026` |
| 管理员 | `admin` | `ZhuaTech@2026` |

系统首次启动会创建两家示例客户、一条销售商机、联系人、跟进记录和销售任务，方便体验完整 CRM 流程。

> 体验密码与示例数据仅用于个人本地学习。部署到公网前必须修改初始化账号、数据库密码和 `JWT_SECRET`，并清除示例数据。

停止服务：

```bash
docker compose down
```

删除数据库卷会永久清除数据，仅在明确需要重置演示数据时执行：`docker compose down -v`。

## 本地开发

后端需要 JDK 21、Maven 3.9 和 MySQL 8：

```bash
cd backend
mvn spring-boot:run
```

前端需要 Node.js 24 与 npm 11：

```bash
cd frontend
npm install
npm run dev
```

默认开发地址为 <http://localhost:5173>，Vite 会将 `/api` 代理到 <http://localhost:8080>。环境变量说明见 [.env.example](.env.example)。

## 项目结构

```text
zhuatech-crm/
├── backend/        # cn.zhuatech.crm Java 后端
├── frontend/       # Vue 3 移动端 H5
├── deploy/         # 部署说明
├── docs/           # 架构与 REST API 文档
├── compose.yaml    # MySQL、后端与前端编排
└── README.md
```

## 路线图

- [ ] 线索池、公海客户、客户查重与分配回收
- [ ] 产品、报价、合同、订单、回款和开票管理
- [ ] 销售目标、业绩排行、漏斗分析和预测报表
- [ ] PC 管理后台、字段配置、操作审计和细粒度数据权限
- [ ] 企业微信、钉钉、短信、邮件和呼叫中心集成
- [ ] 多租户、开放 API、Webhook 与低代码流程配置

欢迎按 [贡献指南](CONTRIBUTING.md) 提交 Issue 和 Pull Request。安全问题请不要公开披露，处理方式见 [安全策略](SECURITY.md)。

## 使用许可与商业授权

本项目版权归 **上海如静知华信息科技有限公司** 所有，并按照 [ZhuaTech CRM 社区源码许可协议](LICENSE)提供源码：

- 允许自然人用于个人、非商业性的学习、研究、实验和技术交流。
- 允许为上述目的在个人设备上运行和修改，但必须保留许可证、版权与 NOTICE 声明。
- **未经我方事先书面授权，不得用于任何商业用途。** 企业内部使用、生产环境部署、SaaS、托管、项目交付、商业集成、收费或免费商业产品、咨询实施以及可产生直接或间接商业利益的使用，均属于商业使用。
- 商业使用、私有化部署或基于本工程进行商业二次开发，须联系知华科技取得书面商业授权。
- “知华科技”“ZhuaTech”相关名称及标识不因源码可见而授予商标许可。

如果你需要商业授权、CRM 系统深度开发、销售流程定制、私有化部署、系统集成或技术支持，请访问 **[知华科技官网](https://www.zhuatech.cn/)** 联系上海如静知华信息科技有限公司。

### 微信咨询

扫描下方任一二维码添加微信，可咨询 ZhuaTech CRM 部署、二次开发、功能定制及企业数字化解决方案。

<p align="center">
  <img src="docs/images/zhuatech-wechat-consulting.png" width="280" alt="知华科技微信咨询二维码一｜上海如静知华信息科技有限公司" />
  &nbsp;&nbsp;
  <img src="docs/images/zhuatech-wechat-consulting-2.png" width="280" alt="知华科技微信咨询二维码二｜上海如静知华信息科技有限公司" />
</p>

<p align="center">任选一个二维码扫码添加微信，联系知华科技</p>

### 相关关键词

CRM 社区源码、Java CRM 学习项目、Spring Boot CRM、Vue CRM、H5 客户管理、销售管理系统、客户关系管理系统、商机管理、客户跟进系统、CRM 商业授权、CRM 私有化部署。

---

Copyright © 2026 上海如静知华信息科技有限公司（知华科技）

## 客户经营新增健康度雷达

社区版现在可以把互动活跃度、付款风险、未结商机、静默天数和重大客诉合并为 0–100 的客户健康分，并给出 `HEALTHY / WATCH / RISK` 分层。风险客户会返回回访、账期复核和客诉闭环建议，方便销售主管把有限精力放在最需要干预的客户上。

调用入口为 `POST /api/customer-intelligence/health-score`，该能力已加入登录态集成测试。

## 商机加权预测与风险排序

新增 `POST /api/customer-intelligence/opportunity-forecast`，把商机金额、成交概率、销售阶段、预计签约日和停滞天数组合成加权预测、Commit、Upside 与目标覆盖率，并按赢单风险输出主管干预顺序。商机 H5 页面可以基于当前销售漏斗一键生成预测，让团队既看到“可能成交多少钱”，也看到“哪些单子最需要推进”。

## 下一最佳销售动作

`POST /api/crm/insights/next-best-action` 综合商机金额、沉默天数、阶段概率、关系覆盖、未结问题与合同到期时间，对客户进行优先级排序，并给出续约、问题闭环、决策链补齐或价值回顾等下一步动作。

## AI 销售教练与异议处理

新增 `POST /api/crm/ai/sales-coach`，根据阶段停留、联系频率、客户关系覆盖、竞争对手和异议清单形成商机风险分、下一步销售动作及沟通建议。未配置模型时使用透明规则；用户可通过 `ZHUATECH_AI_PROVIDER`、`ZHUATECH_AI_BASE_URL`、`ZHUATECH_AI_MODEL`、`ZHUATECH_AI_API_KEY` 自行连接 DeepSeek 或任意 OpenAI 兼容模型，生成提问清单与异议处理话术。

检索关键词：AI CRM、智能销售系统、AI 销售教练、商机分析、销售话术生成、DeepSeek CRM、客户关系管理 AI、知华科技 CRM。

## 企业线索转客户门禁

新增 `POST /api/enterprise/crm/lead-conversion`，在线索转为正式客户前检查资格分、联系人核验与授权、客户负责人、重复企业、法律主体及下游同步准备。精确命中已有主体时只允许关联现有客户；疑似重复进入 `REVIEW`，缺少授权或资格不足返回 `BLOCKED`，从源头减少重复客户、无效线索和未经授权的营销数据。

## 客户信用额度治理

新增 `POST /api/enterprise/crm/customer-credit-limit`，实时计算应收与未开票订单暴露，结合逾期天数、制裁命中、风险等级和证据完整性给出授信决策。详细规则见 [客户信用额度治理](docs/ENTERPRISE_CUSTOMER_CREDIT_LIMIT.md)。
