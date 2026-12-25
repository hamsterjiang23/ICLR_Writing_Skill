# ICLR Writing Skill

面向英文 ICLR 风格论文的通用写作技能，覆盖语言、叙事、数学、实验、科研图和 LaTeX 投稿检查。它不是单独的绘图技能，也不是 ICLR 官方规范。

项目提炼了论文协作中的通用要求，不包含原论文、实验数据、私人路径、作者联系方式或项目专属技术结论。语言风格是本技能采用的约定，具体任务要求和目标会议模板优先。

## 核心约定

- 正文不用分号、括号插话和破折号。保留数学、引用、LaTeX、代码和原始 prompt 的必要语法。
- 避免 `is is`、模糊限定词和无依据的绝对结论。不以删掉条件的方式让结论更强。
- 摘要不放引用，包括引用命令、作者年份和文献编号。正文、附录、图注和表格说明中的外部方法名称后仍立即跟对应引用，保留参考文献来源。
- 一篇论文只有一个核心动机。段落交代局部目的、具体动作及结果。
- 文字是主体，公式是支撑。关键公式前后说明假设、含义和用途。
- 重新核算均值与差值，保留缺失结果。区分观察、机制解释和因果证据。
- 正文与附录散文不硬编码表格或图中的具体实验数值与逐数据集样例条数，改为定性、趋势或排名结论，将精确数字留给图表与附录数据表。正文与附录中的 `\subsection` 可按独立主题拆分为不同的 `\paragraph`，但每个单主题 `\subsection` 或每个 `\paragraph` 内只允许有一段，Conclusion 保持极简的单段收束。
- 科研图交付 PDF。按最终插入尺寸设计，在编译后的论文 PDF 以 **100% 缩放**查看时，图中文字应清晰可读。
- NewTX 原尺寸基准为标题 13 pt，轴标签 11.5 pt，刻度和图例 11 pt，默认文字与科学计数法 12 pt。短子图标题与 caption 默认句首大写、普通字重，短 caption 末尾不加句号，插图缩放后仍需检查可读性。
- 保护既有模板、匿名设置、标签及附录结构。编译和目视检查未做，不能声称通过。
- 正文与附录禁止泄露内部阶段标签（如 `Stage 4`、`Phase 2`、`Exp 1`）与主文底层精度/硬件细节；执行信息分层（1–2 个北极星指标、就地定义符号、独立稳健性段落、主表一格一数）；采用对称对齐的多子表、前导零统一、单行附录文献/符号表、2–3 行饱满矩形 caption、全宽无网格顶部对齐图例（稀疏 `1×2` 柱图可升格为全宽 `1×3` 三联图）及图文混排的均衡页级浮动体节奏；ACL/ARR 双栏模板下采用单栏（`\columnwidth`）附录目录与 2–4 词 `RQ` 锚定单行附录小标题。
- 投稿前执行公平性与透明性核验：外部大教师/特权资源基线匹配、同视图 `1→2→3` 缩放解耦算法与视图来源、OOD 零泄漏选步（同域选步或免选步 `Last`）、强基线次级指标一致标注、事后固定参数与难易域反例消融诚实披露并重算加粗、新增模型后同步附录配置表（宽映射移入表注保 `0pt` 溢出）及行预算中性修订与跨页连锁复核。

## 可复用的排版精修要点

1. 避免单词、两个词或短公式片段独占末行，以实际行宽和页面观感检查。
2. 简短定义可改行内公式，核心公式保留独立展示，编号变化后同步修正引用。
3. 局部调整 `itemize` 缩进、列表及小标题间距，并适当压缩标题到 Abstract 的冗余空白。
4. 节省空间后补充必要的条件、作用和解释，不为填页堆字。
5. 优先矢量 PDF，检查最终图中文字、子图间距、轴线、标注和裁切。
6. 指标名称全文一致，覆盖图内文字。编译后逐页验收，并检查明确的页码目标。

## 使用

将仓库中的 `skills/iclr-paper-writing` 和/或 `skills/bestpaper-writing` 文件夹复制到你的技能目录（如 `~/.agents/skills/` 或 `~/.codex/skills/`）。两个技能均自包含各自的参考文档与脚本，不依赖本仓库外的私人文件。

- **`skills/iclr-paper-writing`**：面向英文 ICLR 风格论文的精修、推导核验、图表可读性与投稿检查。
- **`skills/bestpaper-writing`**：基于 60 篇顶会获奖论文（CVPR/ICCV/NeurIPS）语料与信息分层/排版规范的完整写作与制图技能，含 `SKILL.md`、`references/`、`assets/figures/`、`evals/` 及 `scripts/check_draft.py`、`scripts/check_figures.py`、`scripts/find_exemplars.py` 等自动化检查脚本。

调用示例：

```text
使用 $iclr-paper-writing 润色当前 Method，保留公式与标签。
使用 $iclr-paper-writing 检查 Results 的数值、引用位置和结论边界。
使用 $iclr-paper-writing 检查最终 PDF 图的字体及 arXiv 源码包。
使用 $bestpaper-writing 起草或重构 Abstract、Introduction、Method、Experiments 与图表方案，并运行 check_draft.py / check_figures.py。
```

技能不会自行授权上传、推送、提交论文或改动实验。只审核时不直接改稿，只有用户要求修改才实施。缺少来源或验证环境时，应报告缺口。

## 文件导航

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](skills/iclr-paper-writing/SKILL.md) | 英文入口及按需阅读路由 |
| [语言与叙事](skills/iclr-paper-writing/references/language-and-narrative.md) | 语言风格与各章节职责 |
| [数学与实验](skills/iclr-paper-writing/references/mathematics-and-experiments.md) | 推导、符号、证据和复现 |
| [图表规范](skills/iclr-paper-writing/references/figures-and-tables.md) | PDF、100% 可读性、图注和算法 |
| [LaTeX 与投稿](skills/iclr-paper-writing/references/latex-and-submission.md) | 编译、排版、目录与源码包 |
| [Best-Paper Writing Skill](skills/bestpaper-writing/SKILL.md) | 顶会获奖论文风格写作、信息分层、图表与排版自动化检查技能 |
| [ACL/ARR 双栏排版约定](skills/bestpaper-writing/references/acl-conventions.md) | 8 页正文 + 第 9 页 Limitations、单栏 `\columnwidth` 附录目录、2–4 词 `RQ` 锚定小标题与全宽多面板图规范 |
| [Best-Paper 署名与许可说明](skills/bestpaper-writing/NOTICE.md) | `bestpaper-writing` 的上游归属与许可声明 |
| [通用 AGENTS 片段](templates/AGENTS.paper-writing.md) | 可按项目调整后合并，不要覆盖既有 AGENTS.md |
| [逐条规则映射](docs/rule-mapping.md) | 原规则的通用落点和未移植范围 |
| [测试场景](tests/scenarios.md) | 合成输入及人工验收标准 |
| [验证记录](docs/validation.md) | 实际检查结果与未检查事项 |

## 验证与限制

风格检查必须区分自然语言与受保护语法，不能用全局替换删除括号和分号。词法搜索只能找候选问题，不能证明论断成立、引用正确或字体可读。100% 可读性必须在最终论文页面确认，独立图在 200% 缩放下清晰不构成验收。

本仓库的合成测试不等于任何论文已通过编译、审稿或投稿检查。规则的覆盖情况见映射表，已执行的测试见验证记录。

## 许可

本仓库原创文档使用 [MIT License](LICENSE)。`skills/bestpaper-writing` 保留其上游署名与许可声明，详见 [NOTICE.md](skills/bestpaper-writing/NOTICE.md) 与 [LICENSE-base-skill](skills/bestpaper-writing/LICENSE-base-skill)。不分发会议模板、第三方论文、字体或插图。引用和使用其他资源时，仍需遵守它们各自的许可。
