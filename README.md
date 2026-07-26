# start-engineered-project

中文友好的 Codex Skill，用来在新项目开工前建立轻量工程化基础。

English summary: a Codex Skill for turning a rough product idea into a maintainable project kickoff, documentation baseline, and implementation boundary before code is written.

## 它解决什么问题

很多新项目一开始只有一句想法，例如“帮我做一个网站”或“做个内部工具”。如果马上写代码，后面很容易出现需求边界不清、数据规则反复、密钥混入代码、没有测试、没有交接文档等问题。

这个 Skill 的目标是让 Codex 先做工程化启动：

- 先收集产品信息，而不是直接开工。
- 把需求、范围、权限、数据、发布、测试和回退写成 Markdown 文档。
- 明确哪些是已确认事实，哪些只是建议或待决定。
- 在用户确认技术路线后，才进入工程骨架搭建。

这不是完整项目生成器，也不会自动替你开发完整产品。它是一套工程化启动与上下文治理方法，帮助后续开发更稳、更容易交接。

## 适用场景

- 你准备做一个全新的网页、App、内部工具或小型软件产品。
- 你不懂或不熟悉编程，但希望掌控需求、风险和交付边界。
- 你希望 Codex 后续新任务能快速知道该读哪些文档。
- 你想先确认技术路线，再决定是否搭建代码项目。

不适合的场景：

- 已经有成熟代码库并需要普通维护。
- 只想一次性生成一个可运行玩具 Demo。
- 已经明确要求直接部署生产环境。

## 目录结构

```text
start-engineered-project/
├── README.md
├── LICENSE
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── 产品信息填写表.md
└── references/
    └── 项目文档蓝图.md
```

## 安装方法

把本目录复制到 Codex 的 skills 目录中，并保持文件夹名为 `start-engineered-project`。

常见位置：

```text
~/.codex/skills/start-engineered-project
```

如果你使用了自定义 `CODEX_HOME`，放到：

```text
$CODEX_HOME/skills/start-engineered-project
```

安装后，新开一个 Codex 任务并输入类似：

```text
使用 $start-engineered-project，帮我启动一个新项目。
```

## 使用方法

1. 先填写 [产品信息填写表](assets/产品信息填写表.md)。不确定的地方可以写“待讨论，请给我 2 个方案”。
2. 让 Codex 使用 `$start-engineered-project` 整理需求和工程化文档。
3. 审查 Codex 生成的 Markdown 文档，确认技术路线、数据规则和发布边界。
4. 只有在你明确确认后，才让 Codex 进入工程骨架搭建阶段。

## 示例

```text
使用 $start-engineered-project。

我想做一个小型客户回访记录工具，给 3 个同事在电脑和手机浏览器里使用。
第一版需要记录客户、回访时间、回访内容和下次跟进日期。
需要登录，不需要支付，不确定数据库和部署方式。
请先只做工程化启动文档，不要写业务代码，不要部署。
```

可能的交付结果包括：

- `AGENTS.md`
- `docs/00-项目导航.md`
- `docs/01-产品目标与范围.md`
- `docs/02-业务规则与权限.md`
- `docs/03-架构与数据流.md`
- `docs/04-数据模型.md`
- `docs/05-开发与发布策略.md`
- `docs/06-任务拆分与里程碑.md`
- `docs/07-基础知识说明.md`
- `docs/decisions/README.md`
- `docs/handoffs/TEMPLATE.md`

## 已知限制

- 它不会代替产品负责人做最终决定；成本、权限、数据安全和上线方式仍需用户确认。
- 它不会自动核实所有第三方平台的最新价格和功能；涉及会变化的信息时，应让 Codex 查阅官方资料。
- 它默认面向小型项目和个人/小团队工作流，不追求大型团队的复杂治理流程。
- 它只提供方法和文档蓝图，不包含任何真实密钥、Webhook、Token、Cookie 或业务数据。

## 开源许可证

本候选稿建议使用 MIT License。理由是：

- 便于他人复制、修改、再分发和集成到自己的 Codex Skills 中。
- 对个人工具和模板类项目足够简洁。
- 保留基本的版权声明和免责声明。

版权署名已按发布确认写为 `Ke Zhang`。

## 当前状态

这是一个轻量公开版。建议在实际项目中使用前，先根据自己的工作流审查 `SKILL.md`、产品信息表和文档蓝图。
