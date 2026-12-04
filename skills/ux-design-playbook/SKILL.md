---
name: ux-design-playbook
description: |
  产品设计、UX 用户研究、跨端设计系统与生成式 AI / Agent 交互全栈方法论技能库（源自 Will's S Design Note 2,667 篇双语笔记蒸馏）。 当用户需要设计 AI Agent 全链路交互与信任校准（12 环节 × 6 议题、行内引用 Citations）、在传统界面嵌入 Context Bundling 或编写 Promptframe 线框原型、进行专用模型 vs 大模型三层混合架构选型与量化异常路径 PRD 定义、执行 Jakob Nielsen 10 大可用性启发式与表单报错恢复走查、规划用户访谈 / 5 步竞品审计 / 亲和图 P0-P2 综合、核算 HEART 基准测试与商业 UX ROI 单位转换、重构战术级 UI 视觉层级（rem/em 字阶、反向弱化、Material 3 色彩角色）、使用 Kupferschmid 字体矩阵配对字体、审查数字图标 10 项原则、应用菲茨法则触控热区 / iOS Tab 导航 / Apple PACE 文案、用多邻国绿色引擎 6 步法推进实验与双价值拆解、或重构高级 UX 作品集技术权衡叙事时调用。 不用于纯视觉生图、虚构未验证用户数据、替代真实受试者统计实验、或让大模型直接无护栏裁决高风险金融医疗业务。 Triggers: AI Agent UX, Trust Calibration, Promptframe, Context Bundling, AI PM PRD, Usability Heuristics, Form Validation, Competitive Audit, Affinity Mapping, HEART, UX ROI, Refactoring UI, Material 3 Color Roles, Font Matrix, Digital Icons, Fitts Law, PACE, Green Machine, UX Portfolio Case Study.
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.ux-design-playbook
  cangjie.capability-count: 12
  cangjie.entrypoint-count: 1
---
# Will's S Design Note — 产品设计、UX 研究与 AI 体验全栈方法论 — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 纯艺术插画绘制、3D 渲染、品牌吉祥物造型设计或无结构约束的自由平面海报创作
- 在缺乏真实受试者观察或业务后台基线数据时凭空捏造可用性测试比例或精确财务报表承诺
- 在零容错金融放行、医疗确诊或法务终审场景跳过规则引擎与人工兜底直接用纯大模型端到端拍板

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 研究与行为先于方案：口头访谈只看动机心智，界面可用性必须结合实际任务观察（Says/Does/Feels）与适应期后的定量基准对比，未验证的设计皆为假设。
2. 做减法与反向弱化建立层级：单屏聚焦唯一核心目的（PACE），用 3-4 档 rem 字号与 em 行高构建 80% 界面骨架；当重点不够突出时优先调淡次要竞争元素，严格配对 Container 与 On 语义色彩保障 ≥3:1 对比度。
3. 把 AI 的概率性关进确定性笼子：长尾自然语言理解与原因解释交给大模型，真实制度检索交给工具与 JSON 约束，低容错业务裁决必须交给规则引擎或专用模型。
4. 校准信任而非盲目造神：按动作可逆性分级拦截高危操作以防确认疲劳，出错保留进度支持断点续做，来源标注紧跟具体结论句末并坦诚暴露断链。
5. 用商业母单位与现实权衡对话：将体验省时与工单下降透明换算为成本/收益 ROI，用带长期护栏的高频微改进复利推进实验，并在复盘中诚实呈现工程技术权衡。

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 设计多步骤长耗时 AI Agent 的任务分流、计划预览、进度披露与断点续做交互；制定 Agent 自主性风险拦截分级（防确认疲劳）与句级来源标注 Citations 规范 | references/capabilities/ai-agent-trust-ux.md | references/capabilities/ai-pm-model-architecture-prd.md、references/capabilities/genai-pattern-context-promptframe.md、references/capabilities/usability-heuristics-form-diagnostics.md |
| 判断功能是否适合引入 GenAI 并将 AI 通过上下文捆绑无缝嵌入传统界面；在线框图与高保真原型之间编写 7 维 Promptframe 生成对齐用研洞察的测试文案与模拟数据 | references/capabilities/genai-pattern-context-promptframe.md | references/capabilities/ux-research-synthesis-audit.md、references/capabilities/ai-agent-trust-ux.md、references/capabilities/fitts-ergonomics-navigation-pace.md |
| 在专用小模型、纯大模型 RAG 与三层混合架构之间做技术产品路线选型；撰写含正常与异常路径用例、量化非功能红线（P95/召回率/误拦率）与完整产品外部依赖的 AI PRD | references/capabilities/ai-pm-model-architecture-prd.md | references/capabilities/ux-research-synthesis-audit.md、references/capabilities/ai-agent-trust-ux.md、references/capabilities/product-experimentation-dual-value.md |
| 对网页、App 或后台界面执行 Jakob Nielsen 10 大可用性启发式专家走查；设计或修复高流失表单的即时校验时机、就近报错文案、色盲友好图标与连续失败兜底流程 | references/capabilities/usability-heuristics-form-diagnostics.md | references/capabilities/ux-research-synthesis-audit.md、references/capabilities/fitts-ergonomics-navigation-pace.md、references/capabilities/ui-hierarchy-typography-color-system.md |
| 设计探索问题空间的半结构化用户访谈提纲与言行交叉观察方案；执行涵盖直接竞品与跨界间接竞品的双端四维 5 步 UX 竞品审计；用 Says/Does/Feels 亲和图将可用性测试记录转化为 P0/P1/P2 可执行界面改动洞察 | references/capabilities/ux-research-synthesis-audit.md | references/capabilities/ux-benchmarking-roi-calculator.md、references/capabilities/usability-heuristics-form-diagnostics.md、references/capabilities/genai-pattern-context-promptframe.md |
| 基于 Google HEART 制定结合主观问卷与客观行为的 7 步 UX 基准测试与适应期复测方案；将任务省时、客服工单下降等 UX 指标通过单位换算转化为面向决策者的年度及多年期商业 ROI | references/capabilities/ux-benchmarking-roi-calculator.md | references/capabilities/ux-research-synthesis-audit.md、references/capabilities/product-experimentation-dual-value.md、references/capabilities/ux-case-study-strategic-storytelling.md |
| 重构缺乏层次、重点不突出的杂乱界面（通过反向弱化次要元素与明度/间距分组建立主次）；搭建极简可访问前端排版变量（rem 字号 / em 行高）与 Material 3 语义色彩角色（≥3:1 对比度）令牌体系 | references/capabilities/ui-hierarchy-typography-color-system.md | references/capabilities/typeface-pairing-font-matrix.md、references/capabilities/usability-heuristics-form-diagnostics.md、references/capabilities/digital-icon-audit-principles.md、references/capabilities/fitts-ergonomics-navigation-pace.md |
| 使用 Kupferschmid 三层字体矩阵为主字体挑选和谐或强对比的标题/正文辅助字体；诊断两款西文字体混排违和感并剔除同一行异骨架冲突组合 | references/capabilities/typeface-pairing-font-matrix.md | references/capabilities/ui-hierarchy-typography-color-system.md、references/capabilities/digital-icon-audit-principles.md |
| 按 10 项实证原则审查导航栏或工具栏图标方案的认知歧义与一致性缺陷；评估功能图标的图形到概念映射跳数并判定哪些图标必须保留可见文字标签 | references/capabilities/digital-icon-audit-principles.md | references/capabilities/fitts-ergonomics-navigation-pace.md、references/capabilities/ui-hierarchy-typography-color-system.md、references/capabilities/usability-heuristics-form-diagnostics.md |
| 用菲茨定律公式与跨平台标准（44pt/48dp/60pt 与 ≥8dp 间距）评估优化按钮热区与防误触布局；从应用核心用户价值反推独立均衡的全局底部标签栏（Tab Bar）信息架构；运用 Apple PACE（目的/预期/语境/同理心）精简多步引导、弹窗与状态提示文案 | references/capabilities/fitts-ergonomics-navigation-pace.md | references/capabilities/digital-icon-audit-principles.md、references/capabilities/ui-hierarchy-typography-color-system.md、references/capabilities/usability-heuristics-form-diagnostics.md、references/capabilities/product-experimentation-dual-value.md |
| 用多邻国绿色引擎（The Green Machine）6 步法诊断推进卡壳的产品项目并设定长期护栏；按产品改动、体验价值（UX）与商业价值（Business）三段式评审新特性或拆解竞品大版本发布 | references/capabilities/product-experimentation-dual-value.md | references/capabilities/ux-benchmarking-roi-calculator.md、references/capabilities/ai-pm-model-architecture-prd.md、references/capabilities/fitts-ergonomics-navigation-pace.md、references/capabilities/ux-case-study-strategic-storytelling.md |
| 重构 UX 作品集项目案例（Case Study）或晋升述职结构以展现高级落地力与团队影响力；用日常类比翻译复杂业务黑话，挖掘工程技术权衡（Trade-offs）、无障碍决策与跨部门冲突化解故事 | references/capabilities/ux-case-study-strategic-storytelling.md | references/capabilities/ux-benchmarking-roi-calculator.md、references/capabilities/product-experimentation-dual-value.md、references/capabilities/ai-pm-model-architecture-prd.md |

**非能力类查询**：
- 书名/作者/章节/整书概览 → references/overview.md
- 术语解释 → references/glossary.md
- 决策规则速查（不需要原文依据时） → references/cheatsheet.md
- 完整意图与关键词索引（本表未覆盖的意图先查这里） → references/capability-index.md

## 加载规则

- 每次任务先读本文件，再按路由表加载 **1** 张能力卡；任务明确跨域时最多加载 2 张。
- 概览/书名类问题不加载能力卡，用「核心原则」与 overview.md 回答。
- 路由表与 capability-index.md 都无法命中的意图，明确告知超出本书范围，不要硬套。

## 边界与判停

- 当关键输入缺失（如 AI Agent 未声明写操作工具边界、ROI 核算未提供单位成本且不允许区间演示、案例复盘无真实约束细节）时，先向用户提出针对性澄清问题，禁止静默猜值。
- 当目标问题仅靠简单确定性表单或单字体基础排版即可完美解决时，主动劝退重型 Agent 或多字体复杂方案。
