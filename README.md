# engineering-paper-writing

一个面向中文工科论文写作与审校的 Agent Skill。它把一套完整的写作规则装进 Qoder / Claude Code 等支持 [Agent Skills](https://agentskills.io) 格式的客户端：起草、修改、精简或凝练、核查章节时，该skills助手使AI按本套标准工作，而不是每次靠你粘贴提示词。

规则核心：以你指定的最新源稿为唯一事实依据，全文围绕「研究问题—研究设计—证据—结论」组织，禁防御性写作，关键数字必须可回查。

## Install

Skill 就是一个文件夹，clone 或下载后放进 skills 目录即可。

**Qoder (Windows, path verified on a real install)**

```bash
git clone https://github.com/YJLLLLLL/engineering-paper-writing "%USERPROFILE%\.qoder-cn\skills\engineering-paper-writing"
```

**Qoder (macOS / Linux)**

```bash
git clone https://github.com/YJLLLLLL/engineering-paper-writing ~/.qoder-cn/skills/engineering-paper-writing
```

**Claude Code**

```bash
git clone https://github.com/YJLLLLLL/engineering-paper-writing ~/.claude/skills/engineering-paper-writing
```

不方便用 git 时，在 GitHub 页面点 Code → Download ZIP，解压后把 `engineering-paper-writing` 文件夹整个放进上述 skills 目录，重启会话生效。

安装后在对话里直接说「按论文写作规范帮我改方法章」，或用 `/engineering-paper-writing` 显式调用。

## What it does

| 你说 | 它做 |
| --- | --- |
| 帮我把这段结果改凝练 | 按结果章规则改写，先给完整候选文本 |
| 检查这份稿子的图文一致性 | 逐条核对数字、图表引用、术语、符号，列出问题与位置 |
| 方法章该写哪些内容 | 按论文类型给结构建议，不套用不存在的实验 |
| 摘要里的缩写合规吗 | 核对首现展开、正文可查、数字与表格一致 |
| 通读一遍像不像 AI 写的 | 按禁防御性写作与元话语规则清理 |

## Structure

```
engineering-paper-writing/
├── SKILL.md                          # 角色、五要素定位、工作流程、通用原则、输出要求
└── references/
    ├── title-abstract.md             # 题目与摘要
    ├── introduction.md               # 引言与相关工作
    ├── method.md                     # 研究设计与方法
    ├── results.md                    # 结果
    ├── conclusion.md                 # 结论
    └── figures-references.md         # 图表、文献与格式
```

`SKILL.md` 常驻上下文；`references/` 里的分章指南只在处理对应章节时按需加载，避免一次性占满上下文窗口。

## What to prepare

每次任务最好交代清楚五件事，缺了助手会问或直接按默认处理并在回复里说明：

1. 当前任务（起草 / 改写 / 精简 / 核查）
2. 目标章节
3. 最新源稿路径
4. 参考范文（可选）
5. 目标期刊与格式

## Contributing

规则来自实际写作与审稿踩坑，欢迎提 PR，但请按以下方式提，否则会破坏按需加载的结构：

- 改某章的具体要求 → 只改 `references/` 里对应的那一份。
- 加一条每次都适用的原则 → 改 `SKILL.md` 的「通用原则」，并确认它不与既有 9 条重复。
- 调触发条件 → 改 `SKILL.md` frontmatter 的 `description`。这是唯一的触发依据，正文里写「何时使用」不会生效。
- 加核查项 → 写成本科能直接判定「是/否」的句子，不要写「注意……」「确保……」这类无法验证的祈使句。

不确定该不该改时，先开 Issue 描述场景和出处（哪次写作或哪条审稿意见暴露了问题），维护者会判断是否属于通用规则。只对你自己课题组适用的定制，建议 fork 后自用。

PR 会走 squash merge 合并进 `main`，一个 PR 只做一件事。

## Customizing

改 `SKILL.md` 的通用原则，或往 `references/` 增加分章文件并在 SKILL.md 的「分章指南」表里登记路径。写某一章时才需要加载的内容放 `references/`，每次都需要的原则留在 `SKILL.md`。

## Buy me a coffee

如果这套规则帮你少返工了一次，欢迎扫码打赏。金额随意，纯自愿，不打赏不影响任何功能。

<p align="center">
  <img src="assets/donate/wechat-pay.jpg" width="240" alt="微信收款码">
</p>

## License

MIT
