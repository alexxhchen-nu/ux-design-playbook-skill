# Will's S Design Note — 整书概览与参考全景 (Overview)

## 1. 一句话主旨与核心问题

- **核心问题**：当数字产品从确定性图形界面（GUI）全面迈向生成式 AI 与智能体（Agent）时代，产品设计师与 AI 产品经理如何告别“凭主观直觉画图、凭拍脑袋堆功能、把高风险决策盲目甩给大模型”的粗放模式，建立一套贯穿用户洞察、认知人因、视觉工程、AI 信任校准与商业 ROI 换算的可核验方法论？
- **一句话主旨**：以实证用户研究与人类认知心理规律为底座，用极简排版变量、语义色彩角色与平台规范构建清晰界面，通过上下文捆绑、三层混合架构与信任校准驯服生成式 AI 的不确定性，并用留足适应期的基准测试、快速实验飞轮与单位换算 ROI 持续闭环产品商业价值。

---

## 2. 六大方法论支柱与十二张能力卡映射

1. **支柱一：认知心理与界面可用性地基（`NNGroup Topics` + `Laws of UX 2.0`）**
   - `usability-heuristics-form-diagnostics`：Jakob Nielsen 10 大可用性启发式走查与表单报错恢复 10 准则（失焦即时验证、就近提示、红/橙/绿+图标双通道、连续出错 ≥3 次人工兜底）。
   - `fitts-ergonomics-navigation-pace`（触控物理层）：菲茨法则 `ID = log₂(2D/W)`、屏幕边缘无限目标、跨端最小可见热区（Apple 44pt / 空间 60pt / Material 48dp / WCAG 44px）与 `≥8dp` 防误触间距。
2. **支柱二：实证用户研究与洞察综合体系（`Google UX Certificate` + `NNGroup UX Research`）**
   - `ux-research-synthesis-audit`：问题空间半结构化访谈（配操作观察纠偏言行不一）+ 直接/间接双圈双端 5 步竞品审计 + `Says / Does / Feels` 亲和图与 `P0 / P1 / P2` 可执行洞察。
3. **支柱三：跨平台设计系统、全局导航与内容设计（`Apple Design` + `Google Material Design`）**
   - `fitts-ergonomics-navigation-pace`（导航与文案层）：从产品核心价值反推独立均衡的全局底部 `Tab Bar`，以及 Apple `PACE`（目的、预期、语境、同理心）单屏单目的文案精炼法。
   - `ui-hierarchy-typography-color-system`（系统色彩层）：Material Design 3 五级 `Surface Container` 背景分层与 `Container / On <Role>` 强制成对映射（保障 `≥3:1` 对比度）。
4. **支柱四：战术级视觉重构、字体排印与数字图标（`Refactoring UI` + `Sajid Code UI` + `Google Fonts` + `Digital Icons That Work`）**
   - `ui-hierarchy-typography-color-system`（排版与层级层）：基准字号 `±2px` 的 3–4 档 `rem` 字阶 + `em` 行高，以及“通过调淡次要竞争元素来突出重点”的反向弱化法。
   - `typeface-pairing-font-matrix`：Indra Kupferschmid 三层字体矩阵（`Skeleton` 灵动/理性/几何三列 × `Flesh` 四行），坚持同列安全配对或对角张力配对，严禁同行冲突混排。
   - `digital-icon-audit-principles`：数字图标 10 项有效原则（遵循共识、去品牌化变形、单一概念、最小认知映射、双向持久一致、非标准功能强制配文字标签）。
5. **支柱五：生成式 AI 交互、Agent 信任校准与 AI 产品管理（`AI Product Manager` + `Medium AIUX` + `Shape of AI 1.0/2.0` + `AI-UX interactions`）**
   - `ai-agent-trust-ux`：AI Agent 四阶段 12 环节 × 6 横向议题、风险分级拦截（防确认疲劳）、断点续做与句末就近来源标注（Citations）。
   - `genai-pattern-context-promptframe`：GenAI 准入与自动化三级定界、流内 `Context Bundling` 免提示词融合、以及 `Wireframe → Promptframe → Prototype` 7 维测试内容假设生成。
   - `ai-pm-model-architecture-prd`：专用模型 vs 大模型 vs 三层混合架构 6 维选型表，以及含异常路径 Use Cases、量化非功能 SLA（P95/召回率/误拦率）、完整产品依赖与 MoSCoW 的工程 PRD。
6. **支柱六：实验增长飞轮、商业 ROI 度量与高阶战略叙事（`UX Metrics and ROI` + `THE DUOLINGO HANDBOOK` + `Airbnb Design` + `Guide to a successful UX portfolio`）**
   - `ux-benchmarking-roi-calculator`：Google `HEART` 五维指标、留足改变适应期的 7 步基准测试循环，以及透明披露假设的工单/省时商业 ROI 单位换算。
   - `product-experimentation-dual-value`：多邻国“绿色引擎”6 步实验推进与排障飞轮，以及 Airbnb“产品改动 → 体验价值 UX → 商业价值 Business”双轨评审卡。
   - `ux-case-study-strategic-storytelling`：高级作品集案例复盘——砍掉空想方案与黑话，用生活类比、工程技术权衡（Trade-offs）、冲突化解证据及直答“无声问题”的标题降低评审认知负荷。

---

## 3. 十九大知识中心全景映射

| # | 顶层知识中心 | 条目数 | 核心内容性质 | 主要承载能力卡 / 去向 |
|---|---:|---:|---|---|
| 1 | `NNGroup Topics` | 659 | 可用性启发式、表单与设计模式、用研方法、Promptframes | `usability-heuristics-form-diagnostics`, `genai-pattern-context-promptframe`, `ux-research-synthesis-audit` |
| 2 | `Google UX Design Professional Certificate` | 486 | 同理心访谈、5 步竞品审计、可用性测试与亲和图 P0-P2 | `ux-research-synthesis-audit` |
| 3 | `Apple Design` | 410 | Apple HIG 组件、iOS 全局标签栏导航、PACE 文案框架 | `fitts-ergonomics-navigation-pace` |
| 4 | `AI Product Manager` | 320 | 专用 vs 大模型 6 维选型、三层混合架构、量化异常路径 PRD | `ai-pm-model-architecture-prd` |
| 5 | `Google Material Design` | 124 | Material 3 组件规范、响应式布局、Color Roles 语义色彩令牌 | `ui-hierarchy-typography-color-system` |
| 6 | `Medium AIUX` | 112 | AI Agent 12 环节 × 6 议题、21 种 GenAI UX 模式与一线实战 | `ai-agent-trust-ux`, `genai-pattern-context-promptframe` |
| 7 | `Google Fonts` | 94 | 字体排印体系、Kupferschmid 三层字体矩阵配对、可变字体 | `typeface-pairing-font-matrix` |
| 8 | `Digital Icons That Work` | 73 | 图标 10 项有效原则、25 类常用图标联想度定量实证 | `digital-icon-audit-principles` |
| 9 | `Refactoring UI` | 66 | 战术级视觉层级（反向弱化法）、三类调色板、阴影与留白 | `ui-hierarchy-typography-color-system` |
| 10 | `UX Metrics and ROI` | 65 | HEART 框架、7 步基准测试、UX 指标转商业 KPI 单位换算 | `ux-benchmarking-roi-calculator` |
| 11 | `Shape of AI 2.0` | 64 | AI 交互分类学 2.0：Governors 来源标注 Citations、Tuners、Trust | `ai-agent-trust-ux` |
| 12 | `Shape of AI` | 50 | AI 交互模式 1.0：标识符、输入控件、冷启动引导 | `ai-agent-trust-ux`, `genai-pattern-context-promptframe` |
| 13 | `Laws of UX 2.0` | 32 | 菲茨法则（ID 公式与跨端最小热区）、席克、雅各布、特斯勒定律 | `fitts-ergonomics-navigation-pace` |
| 14 | `AI-UX interactions` | 31 | Context Bundling 上下文捆绑（Grammarly / Apple / Figma） | `genai-pattern-context-promptframe` |
| 15 | `Global Product Reference` | 27 | 全球标杆数字产品、设计灵感库与 AI/工程工具目录书签 | 本概览第 5 节参考索引（`reference`） |
| 16 | `Airbnb Design` | 12 | Airbnb 2022–2026 历次发布“改动 → UX → Business”双轨复盘 | `product-experimentation-dual-value` |
| 17 | `THE DUOLINGO HANDBOOK` | 10 | 多邻国长期主义五大原则与绿色引擎 6 步实验工作法 | `product-experimentation-dual-value` |
| 18 | `Sajid Code UI` | 9 | UI 设计的 80% 排版工程（3-4 档 rem 字阶 + em 行高 + 灰阶） | `ui-hierarchy-typography-color-system` |
| 19 | `Guide to a successful UX portfolio` | 6 | 高级设计师案例复盘、技术权衡记录、类比沟通与无障碍证据 | `ux-case-study-strategic-storytelling` |

---

## 4. 跨源规范张力消解与使用边界（Critical Boundaries）

1. **传统确定性 GUI vs 概率性 AI Agent**：传统表单与静态页面强调即时确定响应，而多步工具 Agent 必须引入计划预览、风险分级拦截、后台通知、断点续做与句级来源核查。
2. **跨平台参数口径对齐**：最小触控尺寸按交付端严格区分（Apple 触控 `44×44 pt`、Apple 空间计算 `60×60 pt`、Android Material `48×48 dp`、Web WCAG `44×44 CSS px`），相邻按钮安全间距统一 `≥8dp`。
3. **项目规模与产品阶段权衡**：小型独立应用采用 `Sajid Code UI` 极简 3–4 档字号与 3 级灰阶最快；中大型组件库应升级为 `Material 3` 五级 `Surface Container` 色彩角色。垂直工具应用遵循 `Apple HIG` 拆分纯粹单功能 Tab；成熟多品类交易生态在主链路稳固后方可借鉴 `Airbnb` 探索流交叉整合。
4. **外置二进制媒介边界**：原 Notion 导出页面中的部分内嵌二进制截图、录屏及空白办公文档仅保留占位引用而无本地像素原件；本技能库严格依据原文完整写出的文字规则、公式与实证数据构建，绝不臆造未写明的图像局部数值。

---

## 5. 全球标杆产品与工具参考索引 (Global Product Reference)

> 沉淀自原知识库 `Global Product Reference`（共 27 页静态分类书签，分流类别 `reference`），供竞品审计（`ux-research-synthesis-audit`）与产品选型时快速检索对标样本：

- **设计灵感与界面模式库**：Mobbin（移动与 Web 真实产品全流程截图库，https://mobbin.com）、Godly、Page Flows、Screenlane、UI Garage。
- **AI 智能体与生成式交互标杆（AI Agents & GenAI）**：Perplexity（多来源行内引用标杆）、Claude、ChatGPT、Cursor、v0、Granola（会议转写直接引用）、Adobe Acrobat AI Assistant、Intercom Fin、Glean、Sana。
- **设计与创意生产力工具（Design & Creative）**：Figma、Framer、Linear（极简高密键盘效率标杆）、Raycast、Notion、Spline、Rive、LottieFiles。
- **工程开发、数据分析与 A/B 实验基建（Engineering & Growth）**：Vercel、Supabase、Stripe（开发者文档与结账表单体验标杆）、PostHog、Amplitude、Mixpanel、Statsig、Optimizely、LaunchDarkly。
- **垂直行业用户体验标杆（Consumer / E-commerce / FinTech / Operations）**：Airbnb、Duolingo、Shopify、Wise、Revolut、Rippling、Deel、Ramp、Loom、Calendly。
