# 生成式 AI 场景准入、上下文捆绑与 Promptframe 原型法

## R — 原文 (Reading)

> Promptframe 并不是"让 AI 自己设计"，而是让我把我作为 UX 设计师的思考显性化，交给 AI 执行内容生成。在设计流程中，它位于：Wireframe（线框） → Promptframe → Prototype（原型）
>
> — NNGroup Topics，《Promptframes: Evolving the Wireframe for the Age of AI 为 AI 时代进化的线框图》（`promptframes-evolving-the-wireframe-for-the-age-of-ai-为-ai-时代进化的线框图--315886bc60ff8036ba46d2e9451ae199.md`，https://app.notion.com/p/315886bc60ff8036ba46d2e9451ae199）

> 核心设计：将提示词（Prompt）预设在按钮中。点击后即可生成带上下文的问题或指令
>
> — AI-UX interactions，《Context bundling 上下文捆绑》（`context-bundling-上下文捆绑--1f8886bc60ff81a08226d931b3d64895.md`，https://app.notion.com/p/1f8886bc60ff81a08226d931b3d64895）

## I — 方法论骨架 (Interpretation)

在传统 GUI 产品中引入生成式 AI 时，团队最常犯两个错误：一是在不该用生成式模型的精确规则场景硬塞 AI，或者丢给用户一个空白聊天输入框逼普通人学写 Prompt；二是在设计原型阶段继续用失真的 `Lorem Ipsum` 假文测试，或反过来把信息架构和页面布局直接甩给 AI 瞎编。

本方法论打通“产品侧怎么嵌 AI”与“设计侧怎么用 AI 测原型”两条实战链路：先做 **GenAI 准入与自动化三级定界**（无自动化建议 / 半自动辅助 / 全自动代理）；对准入场景采用 **上下文捆绑（Context Bundling）**，把预设指令与用户当前选中文本或页面状态封装进熟悉的原生按钮、下拉模板或 2D 视觉矩阵中，达成“零手写提示词、不跳出工作流、随时可 Revert”的轻量融合；同时在设计研发期引入 **Promptframe（提示词线框图）**，在画好线框结构后注入真实用研洞察与 7 维约束表，批量生成 3–5 组高拟真测试内容假设以加速可用性验证。

## A1 — 应用示例 (Application Example)

### 示例 1：Blue Apron 促销页 Promptframe 与 Grammarly / Apple Mail 上下文捆绑
- **类型与来源**: 原书转述案例（出自 `promptframes-evolving-the-wireframe-for-the-age-of-ai-为-ai-时代进化的线框图--315886bc60ff8036ba46d2e9451ae199.md` 与 `context-bundling-上下文捆绑--1f8886bc60ff81a08226d931b3d64895.md`）
- **问题/输入**:
  - 场景 A：为餐包订阅网站 Blue Apron 设计面向社区服务工作者（医护、急救人员）的促销落地页原型，需告别空洞营销口号测试真实转化反馈。
  - 场景 B：在邮件与文档编辑器（Grammarly / Apple Mail / Figma）中为不擅长写 Prompt 的用户增加文本润色能力。
- **方法论的使用**:
  - 在场景 A 中，设计师先完成低保真线框布局，随后将定性+定量用研洞察（“20–30 分钟做饭、常吃冷冻餐已严重吃腻、‘变化’是核心情绪价值而非懒惰、排斥复杂计划”）填入 7 维 Promptframe 表（设定 Role 为内容策略师、Organization 使命、Objectives 注册留存目标、Tone 激发厨房信心、Definitions 术语表、Visual 鲜明健康色彩、Variations 每次生成 2–3 组变体），为每个线框区块生成真实可测的套餐文案假设。
  - 在场景 B 中，摒弃独立聊天窗，采用 Context Bundling：用户选中文字后就近浮现 `Rewrite` / `Proofread` 按钮（或 Figma 魔法棒唤起 `Casual↔Professional` 2D 语气矩阵），自动捆绑选中文本与预设风格按钮（`Friendly / Professional / Concise` 或 `Summary / Table / List`），处理中保留原文半透明动画，输出后提供 `Insert / Shorten / Revert` 一键回退闭环。
- **结论**: 结构与策略由设计师牢牢掌控，AI 仅在明确上下文围栏内承担高效率内容生成与流内改写。
- **结果**: 用户无需输入一个字提示词即可流畅调用 AI，原型可用性测试得以在高度真实的语境下评估信息传达效果。

## A2 — 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?
1. 想在现有成熟的 Web/App 界面（编辑器、表单、CRM、画布工具）里自然融入 AI 辅助功能，不想生硬加一个侧边栏对话框。
2. 正在画低/中保真线框图（Wireframe），需要把用户研究洞察转化为逼真的多版本文案、示例表格或模拟数据来做设计评审与可用性测试。
3. 评审一个新立项的“+AI”功能，判断该场景到底该不该用 GenAI，以及应该做成建议增强（Augment）还是全自动（Automate）。

### 语言信号 (用户的话里出现这些就应激活)
- "怎么把 AI 功能自然嵌进现有的传统界面，别让用户面对空白输入框写提示词？"
- "帮我给这个线框图写一份 Promptframe，生成几版真实可测的原型文案和示例数据"
- "Context bundling, AI in old UI, GenAI or no GenAI, or building a Promptframe between wireframe and prototype"

### 与相邻 skill 的区分
- 与 `ai-agent-trust-ux` 的区别：本卡处理**单点/流内轻量增强（AI in old UI）与原型期内容假设生成**；若任务需要跨多系统自主规划、长耗时后台运行与多步工具编排，请切换到 `ai-agent-trust-ux`。
- 与 `fitts-ergonomics-navigation-pace` 的区别：当需要对生产环境最终上线微文案做单屏单目的精雕细琢时，使用 `fitts-ergonomics-navigation-pace` 的 PACE 框架；Promptframe 产出的是供早中期测试与对比的**内容假设（Hypotheses）**而非最终生产定稿。

## E — 可执行步骤 (Execution)

**必需输入**:
1. 待评估或待改造的目标界面结构/线框区块说明，以及用户的核心痛点或已有的用户研究结论；
2. 任务目标类型（A：在产品 UI 中设计流内 AI 交互；B：为线框原型编写 Promptframe 生成测试素材；或 A+B 联合执行）。
*缺输入处理*：若执行 Promptframe 但缺少目标用户痛点/场景约束，必须先向用户追问受众特征与业务约束，或将任何必要假设显式列在文档顶部，严禁静默编造业务战略。

**交付物与完成标准**:
输出 **GenAI 准入与自动化分级判定 + Context Bundling 五环交互规约 + 7 维 Promptframe 规范表及 3–5 组差异化内容变体**。

1. **执行 GenAI 准入筛查与自动化定级**
   - 核对准入红线：创意起草、笔记总结、草图转代码、自然语言意图映射 → **准入**；报税核算、严谨法律定稿、固定软件说明等要求 100% 静态零误差的结果 → **拒绝纯 GenAI**。
   - 定级：高控制欲/创意辅助选 **无自动化（仅提建议）** 或 **部分自动化（草稿+人工微调）**；仅低风险、高重复琐事选自动执行。
   - *完成标准*：给出明确的准入/劝退结论及自动化等级（1–3 级）。
   - *判停条件*：若目标场景要求零容错固定输出且无任何长尾表达转换需求，立即判停并改用确定性表单/规则界面。
2. **设计流内上下文捆绑（Context Bundling）交互五步闭环（针对产品 UI 嵌入）**
   - **入口触点**：绑定在选中文本浮动条、输入框旁快捷胶囊或属性栏图标旁（Just-in-time 触发）。
   - **自动上下文注入**：点击即隐式携带当前选中段落、字段元数据或页面状态，免除手动复制粘贴。
   - **预设动作与调节器**：提供明确可预期的风格/结构按钮（如精简、专业化、转要点列表、2D 语气滑块），保留底部可选自由输入但绝不强制手写 Prompt。
   - **非侵入加载态**：原地保留旧内容并展示轻量进度反馈，不弹窗打断阅读心流。
   - **可逆微调出口**：输出紧跟 `Insert（采纳） / Retry（重试） / Shorten（缩短） / Revert（一键还原原文）`，将输出作为微调起点而非不可逆覆盖。
   - *完成标准*：五环齐全，用户全程零手写提示词即可触发并安全一键撤回。
3. **构建 7 维 Promptframe 并生成多变体测试内容（针对原型设计与评审）**
   - 固定线框图的 UI 布局、交互流与信息架构（严禁让 AI 篡改布局结构）。
   - 注入提炼后的用研洞察（用户处境、时间限制、情绪痛点、原声引语），逐项填写 **7 维 Promptframe 表**：
     1. `Role`（AI 扮演的内容策略师/视觉概念助手/示例分析师角色）
     2. `Organization`（组织使命与服务方式）
     3. `Objectives`（跨职能体验目标与成功标准）
     4. `Tone of voice`（品牌语气维度规范）
     5. `Definitions`（业务专属术语与竞品词表）
     6. `Visual principles`（插画/配图色彩线条风格指引）
     7. `Variations`（强制要求每个区块输出 `3–5` 组发散变体）
   - 遵循“清晰度优先于抖机灵、真实感优先于营销吹嘘、用户理解优先于品牌说教”原则生成各区块测试素材，并标注“仅供原型测试讨论，非生产上线终稿”。
   - *完成标准*：7 维表完整无缺项，每个核心线框区块至少产出 2–5 组贴合用研约束的可对比内容变体。

## B — 边界 (Boundary) ★

### 不要在以下情况使用此 skill
- **试图用 Promptframe 代替 UX 设计师做信息架构、交互流程或页面布局决策**：布局与流程必须先由设计师基于用研定义，Promptframe 只负责填充结构内的真实感内容。
- **直接把 Promptframe 生成的合成数据或文案未经法务/业务审核推上生产环境**：其定位是早期与中期设计验证假设（Hypotheses），而非生产定稿。

### 作者在书中警告的失败模式
- **空白输入框冷启动陷阱**：在传统工具里生硬塞入空白对话框，导致绝大多数不会写提示词的普通用户无从下手（`ce02`）。
- **无洞察裸奔生成**：不喂真实用户研究结论，只敲一句“帮我写吸引人的营销文案”，产出的全是千篇一律、无法检验真实痛点的廉价吹嘘废话（`ce02`）。
- **覆盖原文无退路**：AI 改写直接替换掉用户辛辛苦苦写的原稿且无 `Revert` 对照按钮，一旦改坏立刻引发用户愤怒弃用。

### 作者的盲点 / 时代局限
- 多变体生成（每次 3–5 组）在原型测试期极具探索价值，但在生产环境高频调用时会成倍推高 Token 成本与首字延迟，上线产品端需收敛为单次最优默认输出加按需重试。

### 容易混淆的邻近方法论
- **Promptframe vs AI 生成 UI 工具（如 Text-to-UI）**：前者是用结构化提示词保护设计师的信息架构并提升测试内容真实度；后者是直接生成界面代码或画板草图。

---

## 相关 skills (阶段 3 填充)
- depends-on: `ux-research-synthesis-audit`
- contrasts-with: `ai-agent-trust-ux`
- composes-with: `fitts-ergonomics-navigation-pace`

---

## 审计信息
- **验证通过**: V1 ✓ / V2 ✓ / V3 ✓ (`task-first-v2`)
- **测试通过率**: 100%（见 Stage 4 触发与机械断言评测记录）
- **蒸馏时间**: 2026-12-03
