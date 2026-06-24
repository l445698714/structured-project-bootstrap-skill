# Structured Project Bootstrap Skill

一个用于启动、重构或规范化软件项目的 Codex skill。

它的目标不是直接写代码，而是先通过结构化问题澄清项目意图，再生成项目确认稿、项目文档、Agent 约束、架构确认稿，最后进入实现、验证和文档同步。

## 适合什么时候用

- 新建软件项目
- 重构已有项目
- 启动自动化工具、App、后台服务、AI agent、内部系统
- 希望先明确目标、边界、风险、架构，再写代码
- 希望为项目生成 `docs/`、`AGENTS.md`、`CLAUDE.md`

## 主要流程

1. 8 轮项目澄清问题
2. 每轮总结和用户确认
3. 生成 `Project Confirmation Draft`
4. 用户确认后生成三文档：
   - `docs/00-project-brief.md`
   - `docs/01-architecture.md`
   - `docs/02-delivery-plan.md`
5. 生成 `AGENTS.md` / `CLAUDE.md`
6. 生成并确认 `Architecture Gate Summary`
7. 分步实现
8. 验证、文档同步、交付总结

## 安装

把本仓库克隆到你的 Codex skills 目录，例如：

```bash
git clone https://github.com/l445698714/structured-project-bootstrap-skill.git ~/.codex/skills/structured-project-bootstrap
```

如果你的 Codex 使用 `.codex-cli/skills` 作为入口，可以创建软链接：

```bash
ln -s ~/.codex/skills/structured-project-bootstrap ~/.codex-cli/skills/structured-project-bootstrap
```

重启 Codex 或新开会话后，skill 列表中应出现：

```text
structured-project-bootstrap
```

## 使用方式

推荐这样触发：

```text
$structured-project-bootstrap 在当前文件夹中启动一个新项目：学习 App。确认项目总稿前不要创建代码文件。先按流程提问，之后生成 docs/、AGENTS.md、CLAUDE.md，再确认架构。
```

也可以更简短：

```text
$structured-project-bootstrap 我要在这个文件夹中做一个学习 App。
```

## 文件结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   ├── 00-project-brief.template.md
│   ├── 01-architecture.template.md
│   ├── 02-delivery-plan.template.md
│   ├── AGENTS.template.md
│   ├── CLAUDE.template.md
│   └── project-confirmation-draft.template.md
└── references/
    ├── architecture-checklist.md
    ├── clarification-questions.md
    ├── risk-checklist.md
    └── testing-checklist.md
```

## 设计原则

- 先澄清，再写代码
- 用户确认前不生成正式项目文档
- 文档确认前不生成 Agent 约束
- 架构确认前不进入实现
- AI 推断必须和用户明确说明区分开
- 没有确认的信息不编造，写为 `Not specified yet`
- 修改实现后必须同步相关文档

## License

MIT
