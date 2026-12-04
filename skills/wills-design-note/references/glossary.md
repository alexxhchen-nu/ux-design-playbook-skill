# Will's S Design Note — 全书共享关键术语词典 (GLOSSARY)

> 本词典汇总自 18 个产品设计、UX 研究、视觉系统与 AI 体验知识中心（共 16 个高频核心概念），统一全套能力卡的概念口径与常见误用边界。

| # | 术语 (中英双语) | 原书精确定义 | 与日常常识/误用的关键区别 | 关联能力卡 |
|---|---|---|---|---|
| 1 | **信任校准 (Trust Calibration)** | 通过可解释性（看得懂）、可控性（管得住）、可预期性（猜得到）、可恢复性（救得回）四大目标，让用户对 AI 的信任程度精确对齐 AI 的真实能力边界。 | 常识误以为“让用户越无条件信任 AI 越好”；信任校准追求“AI 做对时敢用、做错时能一眼发现并兜底”。 | `ai-agent-trust-ux` |
| 2 | **确认疲劳 (Confirmation Fatigue) & 自主性分级** | 当系统对无风险只读步骤也频繁弹窗求确认时，用户会麻木连点同意而丧失把关能力；应按操作可逆性分为全自动、有风险才问（默认推荐）、步步确认三档。 | 安全感不等于多弹窗；只拦截花钱、外发、删改数据等高危不可逆操作才能真正守住安全底线。 | `ai-agent-trust-ux` |
| 3 | **断点续做 (Checkpoint Resume)** | 多步骤长耗时任务在中途因外部接口超时、权限受限或局部偏差中断时，完整保留此前已完成步骤成果，支持从出错步重试、换源或跳过继续。 | 彻底告别传统聊天机器人报错后“清空重来、前功尽弃”的粗暴回退。 | `ai-agent-trust-ux` |
| 4 | **来源标注 (Citations / Inline Highlights)** | 将 AI 生成的事实判断就近连接回 PDF 具体段落、转写原句或内部库记录（行内高亮、直接引语、多源卡片或轻量链接），并显式声明失效或缺失来源。 | 绝非堆在文末充当权威感装饰的一串宽泛网址，必须“来源跟着它支持的那句话走”，严禁掩盖断链。 | `ai-agent-trust-ux` |
| 5 | **Promptframe（提示词线框图）** | 位于 `Wireframe（线框） → Promptframe → Prototype（原型）` 之间的结构化文档，按线框区块定义目的、限制与 7 维可复用 AI 指令，生成真实可测的内容假设。 | 既不是让 AI 代替设计师画布局定架构，也不是生产上线终稿，而是取代失真的 `Lorem Ipsum` 假文。 | `genai-pattern-context-promptframe` |
| 6 | **上下文捆绑 (Context Bundling)** | 将预设 Prompt 与当前选中文本、图层或页面状态绑定进熟悉的原生按钮、模板菜单或 2D 视觉控件中，点击即触发流内（In-flow）AI 辅助。 | 与生硬强塞空白侧边栏对话框相反，属于用户零手写提示词即可启动的 `AI in old UI` 融合模式。 | `genai-pattern-context-promptframe` |
| 7 | **三层混合 AI 架构 (LLM + 工具 + 专用模块)** | 大模型负责自然语言理解与人话解释，约束/工具层拉取真实制度与 OCR 并强制 JSON 输出，专用模型与规则引擎执行确定性超标/风控裁决。 | 打破“纯小模型 vs 纯大模型”二元对立，锁死高风险业务可审计、可复现底线。 | `ai-pm-model-architecture-prd` |
| 8 | **完整产品定义 (Whole Product Definition)** | 除代码功能外，把内容版权年龄分级、第三方 SDK 限制、账号鉴权体系、法务合规与人工客服申诉兜底一并纳入上线验收边界。 | 区分“功能代码能跑通”与“产品在真实商业生态中能安全合规交付”。 | `ai-pm-model-architecture-prd` |
| 9 | **即时验证 (Inline Validation)** | 用户完成单个表单字段输入（失焦后）立即在该字段紧邻下方或右侧展示明确报错与建设性修正指引，辅以颜色+警告图标。 | 严禁在用户尚未输完字段中途（按键未停）抢跑弹红字打断输入，也严禁把错误藏进需点击的 Tooltip。 | `usability-heuristics-form-diagnostics` |
| 10 | **亲和图 (Affinity Mapping — Says / Does / Feels)** | 将可用性测试观察写成带参与者占比（`x/N`）的便签，围绕说的、做的、感受到的三区聚类，剥离主观臆断提炼单核主题并转为 `P0/P1/P2` 行动洞察。 | 主题只陈述客观观察共性；洞察必须落到具体可衡量的控件级修改动作（如加 `X` 删除图标）。 | `ux-research-synthesis-audit` |
| 11 | **HEART 框架与改变适应期** | Google 五维量化体验体系（Happiness / Engagement / Adoption / Retention / Task efficiency），配合改版上线后预留 2–3 周（低频 ≥1 个月）适应期再复测。 | 测量主观满意度只能靠问卷（绝不能靠点击流猜测），且上线首日立刻复测会把改变排斥误判为改版失败。 | `ux-benchmarking-roi-calculator` |
| 12 | **UX ROI 单位换算 (Unit Conversion)** | 按报告听众角色选准商业 KPI，将任务省时或工单减少量像“加仑换升”一样乘以单位人力/工单成本，对比研发投入并按 2–5 年累积期做透明方向性评估。 | 是辅助优先级决策的透明战略估算而非精确财务报表对赌，隐瞒假设玩数字游戏会彻底摧毁公信力。 | `ux-benchmarking-roi-calculator` |
| 13 | **语义色彩角色 (Material 3 Color Roles)** | 将颜色映射为五级 `Surface Container` 背景、`Primary/Secondary/Tertiary/Error`、`Container` 填充色、`On <Role>` 配对前景色与 `Outline / Outline Variant`。 | `Container` 严禁直接涂在文字或图标上；必须成对使用对应 `On` 前景色确保至少 `3:1` 无障碍对比度。 | `ui-hierarchy-typography-color-system` |
| 14 | **Kupferschmid 三层字体矩阵 (Font Matrix)** | 以第一层 `Skeleton` 骨架（灵动/理性/几何）为列、第二层 `Flesh` 笔画（对比度与衬线）为行、第三层 `Skin` 为表面装饰构建的二维配对矩阵。 | 颠覆笼统的“衬线配无衬线”，明确“同列安全和谐、对角张力对比、严禁同行异骨架混排”。 | `typeface-pairing-font-matrix` |
| 15 | **最小认知映射 (Minimal Mapping)** | 压缩用户从“看见小尺寸图标几何图形”到“理解对应产品功能”之间所需的脑力联想跳数，坚持单一概念与双向全站一致。 | 反对用品牌梗或双关隐喻炫技（如高尔夫球车代购物车需三跳推理），非标准图标必须配文字标签。 | `digital-icon-audit-principles` |
| 16 | **菲茨难度指数 (`ID = log₂(2D/W)`)、PACE 与绿色引擎** | 菲茨公式量化目标距离 `D` 与可见宽度 `W` 对点击耗时的影响（边缘具无限目标）；`PACE` 为目的/预期/语境/同理心文案四步法；`绿色引擎`为多邻国 6 步实验飞轮。 | 只加不可见透明 Padding 不放大可见图形无法缩短减速瞄准时间；绿色引擎替代僵化多年排期表但不废除季度 OKR。 | `fitts-ergonomics-navigation-pace`, `product-experimentation-dual-value` |
