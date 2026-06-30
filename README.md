# AI Product Skill

面向 AI 产品团队的产品文档 Skill 共建资料包，覆盖从业务立项、市场需求、用户研究、AI PRD 到增长传播的完整产品工作链路。

本仓库不是通用文档模板集合，也不是用 AI 替代产品、用研、增长或市场团队的专业判断；它的目标是把真实产品工作中的流程、判断标准、模板、案例和验收方法沉淀为可复用的 AI Skill / Agent 能力。

## 项目定位

AI 产品从想法到落地，通常要连续回答五类问题：

| 阶段 | 核心问题 | 主要产出 |
| --- | --- | --- |
| BRD | 业务上是否值得做 | 业务机会、商业价值、资源约束、风险假设、立项建议 |
| MRD | 市场和用户需求是否成立 | 目标用户、场景痛点、竞品替代方案、需求优先级、验证假设 |
| 用研 | 用户证据如何获取、分析和沉淀 | VOC、竞品情报、研究方案、洞察交付、知识库条目 |
| AI PRD | AI 产品如何定义、评测、上线和迭代 | AI 场景判断、模型/数据/工具链路、评测体系、安全兜底 |
| 增长传播 | AI 产品价值如何被看懂、传播并反馈回流 | 卖点提炼、平台策略、内容脚本、Demo、KOL Brief、评论 VOC |

整体链路：

```text
BRD → MRD → User Research → AI PRD → Growth Communication
```

## 仓库内容

```text
.
├── ai-product-skill-project-overview.md
├── ai-product-skill-project-schedule-gantt.html
├── brd-skill-workflow/
│   ├── brd-skill-project-plan.md
│   ├── brd-skill-meeting.html
│   └── brd-skill-proposal.html
├── mrd-skill-workflow/
│   ├── mrd-skill-project-plan.md
│   ├── mrd-skill-meeting.html
│   └── mrd-skill-proposal.html
├── user-research-skill-workflow/
│   ├── ai-ux-research-skill-project-plan-external.md
│   ├── ai-ux-research-skill-meeting-external.html
│   └── ai-ux-research-skill-proposal-external.html
├── prd-skill-workflow/
│   ├── prd-skill-project-plan.md
│   ├── prd-skill-meeting.html
│   └── prd-skill-proposal.html
└── growth-communication-skill-workflow/
    ├── growth-communication-skill-project-plan.md
    ├── growth-communication-skill-meeting.html
    └── growth-communication-skill-proposal.html
```

## 推荐阅读顺序

1. 先阅读 [项目总览](./ai-product-skill-project-overview.md)，理解整体定位、目标、五条主线和协作机制。
2. 再打开 [项目甘特排期](./ai-product-skill-project-schedule-gantt.html)，查看各模块推进节奏。
3. 根据你的角色选择对应模块：
   - 战略、业务、产品负责人：阅读 [BRD Skill 共建方案](./brd-skill-workflow/brd-skill-project-plan.md)。
   - 市场、产品、销售、客服、运营：阅读 [MRD Skill 共建方案](./mrd-skill-workflow/mrd-skill-project-plan.md)。
   - 用研、设计、产品、算法、硬件、运营：阅读 [用研 Skill 共建方案](./user-research-skill-workflow/ai-ux-research-skill-project-plan-external.md)。
   - AI 产品、设计、研发、算法、测试、数据、运营：阅读 [AI PRD Skill 共建方案](./prd-skill-workflow/prd-skill-project-plan.md)。
   - 增长、市场、品牌、内容、社群、合规：阅读 [AI 产品增长传播 Skill 共建方案](./growth-communication-skill-workflow/growth-communication-skill-project-plan.md)。

## 五条 Skill 工作流

### BRD Skill

用于判断一个新产品机会或产品迭代事项是否值得推进。重点沉淀战略承接、业务机会识别、商业价值假设、资源约束、风险假设和立项建议。

典型能力：

- BRD 初稿生成
- 战略与业务背景梳理
- 商业价值和资源约束评估
- 风险与关键假设识别
- BRD 评审检查

### MRD Skill

用于判断市场、用户、场景、痛点和竞品维度的需求是否成立。重点沉淀目标用户定义、场景任务分析、痛点识别、竞品替代方案、需求优先级和待验证假设。

典型能力：

- MRD 初稿生成
- 市场和竞品分析
- 用户场景与痛点提炼
- 需求优先级排序
- MRD 转用研 Brief / PRD 输入

### User Research Skill

用于将用研团队的专业流程转化为可复用、可评审、可推广的 AI 能力。覆盖 VOC 管理、竞品与市场情报、研究立项、方案设计、执行管理、洞察交付和知识沉淀。

典型能力：

- VOC 标准化记录与归类
- 研究 Brief 和研究方案生成
- 访谈、问卷、日志、竞品、AI bad case 等多源资料整理
- 洞察分析、证据分级和分角色交付
- 洞察转 PRD / 设计 / 算法 / 运营动作

### AI PRD Skill

用于把 BRD、MRD、用研、VOC、竞品和数据输入转化为可设计、可研发、可测试、可上线、可评测、可持续迭代的 AI 产品方案。

典型能力：

- AI 场景适用性判断
- 理想态、成功指标和 AI 输出标准定义
- Prompt / RAG / Agent / 工具链路草案生成
- AI 评测集、bad case 分类和验收门槛生成
- 安全兜底、上线检查、复盘闭环检查

### Growth Communication Skill

用于把 AI 产品能力转化为用户看得懂、愿意试、能反馈的增长传播内容。覆盖卖点提炼、平台策略、脚本创作、Demo 展示、达人 Brief、内容复盘、评论 VOC 回流和合规检查。

典型能力：

- AI 产品卖点和传播定位提炼
- 小红书、抖音、TikTok、B 站、视频号等平台内容策略
- 图文笔记、短视频脚本、Demo 分镜生成
- KOL / KOC Brief 生成
- 评论 VOC、内容复盘和宣传合规检查

## Skill 与 Agent 形态

基础形态是 `SKILL.md`，用于沉淀：

- 工作流说明
- 输入输出规范
- 判断规则
- 输出模板
- 示例 Prompt
- 示例输入输出
- 质量检查清单
- 验收标准

当某个环节需要多步骤处理、批量资料分析、调用工具或接入知识库时，可进一步升级为 Agent，例如 BRD 生成 Agent、MRD 竞品分析 Agent、用研资料整理 Agent、AI PRD 评测集 Agent、增长传播评论 VOC Agent。

## 交付物类型

每条工作流目录通常包含三类文件：

| 文件类型 | 用途 |
| --- | --- |
| `*-project-plan.md` | 完整规划文档，说明工作流、Skill Map、协作机制、验收标准和排期 |
| `*-meeting.html` | 共创评审会材料，用于会议讲解和对齐 |
| `*-proposal.html` | 对外展示方案，用于说明项目背景、建设内容和推进方式 |

## 验收标准

本项目建议从以下维度评估每条 Skill 是否达到可推广版本：

| 维度 | 验收问题 | 建议指标 |
| --- | --- | --- |
| 完整性 | 是否覆盖对应岗位或文档的核心环节 | 关键字段完整率 ≥ 90% |
| 专业性 | 是否符合正式员工的真实工作判断 | 共建团队评分平均 ≥ 4/5 |
| 可用性 | 是否能在真实案例中试跑 | 试点使用者认可率 ≥ 80% |
| 可推广性 | 是否具备模板、说明、示例和检查清单 | 每条线形成可推广版本 |
| 效能价值 | 是否减少资料整理、文档初稿和评审检查时间 | 典型任务耗时降低 ≥ 30% |
| 知识沉淀 | 是否沉淀样例、规则、反例和复盘 | 形成知识库条目和试跑记录 |

## 推进计划

项目从 2026 年 5 月启动，各模块按复杂度分层推进：

| 模块 | 周期建议 | 目标完成时间 |
| --- | --- | --- |
| BRD | 4 周可用版 + 1 周验收 | 2026 年 6 月 10 日前 |
| MRD | 4 周可用版 + 1 周验收 | 2026 年 6 月 10 日前 |
| AI 产品增长传播 | 6 周 | 2026 年 6 月 17 日前 |
| 用研 | 2 个月 | 2026 年 7 月 6 日前 |
| AI PRD | 2 个月 | 2026 年 7 月 6 日前 |

## 协作方式

建议采用“共创评审 + 异步反馈 + 案例试跑”的方式推进：

- 协作团队提供真实流程、模板、专业判断、优秀案例、反面案例和验收反馈。
- AI 创新产品团队负责资料吸收、结构化整理、Skill 编写、Agent 设计、试跑迭代和交付沉淀。
- 每个模块保留真实或脱敏案例，用于验证输出质量。
- 关键节点通过共创评审会确认是否进入下一阶段。

## 适用对象

- AI 产品经理
- 产品负责人和业务负责人
- 用户研究、市场、增长、内容、品牌团队
- 研发、算法、测试、数据、运营和客服团队
- 希望把岗位经验沉淀为 AI Skill / Agent 的组织或团队

## 使用注意

- 公开使用时请替换或脱敏所有公司内部材料、用户数据、业务数据和案例细节。
- 本仓库提供的是 Skill 共建方法和项目资料，不包含可直接运行的软件服务。
- 若要落地为实际 Codex / Agent Skill，需要进一步补充 `SKILL.md`、示例输入输出、测试样例和执行脚本。
