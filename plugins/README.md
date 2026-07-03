# Claude Code 插件

本目录包含部分官方 Claude Code 插件，通过自定义命令、Agent 和工作流扩展功能。这些插件展示了 Claude Code 插件系统的能力——社区市场中还有更多插件可供选择。

## 什么是 Claude Code 插件？

Claude Code 插件是扩展 Claude Code 功能的组件，可提供自定义斜杠命令、专用 Agent、Hook 和 MCP 服务器。插件可在项目和团队间共享，提供一致的工具和工作流。

更多信息请参阅[官方插件文档](https://docs.claude.com/en/docs/claude-code/plugins)。

## 本目录中的插件

| 名称 | 说明 | 内容 |
|------|------|------|
| [agent-sdk-dev](./agent-sdk-dev/) | 用于开发 Claude Agent SDK 的工具包 | **命令：** `/new-sdk-app` — 交互式创建新的 Agent SDK 项目<br>**Agent：** `agent-sdk-verifier-py`、`agent-sdk-verifier-ts` — 按最佳实践验证 SDK 应用 |
| [claude-opus-4-5-migration](./claude-opus-4-5-migration/) | 将代码和提示词从 Sonnet 4.x 和 Opus 4.1 迁移到 Opus 4.5 | **Skill：** `claude-opus-4-5-migration` — 自动迁移模型字符串、beta 请求头和提示词调整 |
| [code-review](./code-review/) | 使用多个专用 Agent 进行自动化 PR 代码审查，基于置信度评分过滤误报 | **命令：** `/code-review` — 自动化 PR 审查工作流<br>**Agent：** 5 个并行 Sonnet Agent，分别负责 CLAUDE.md 合规、Bug 检测、历史上下文、PR 历史和代码注释 |
| [commit-commands](./commit-commands/) | Git 工作流自动化：提交、推送和创建 Pull Request | **命令：** `/commit`、`/commit-push-pr`、`/clean_gone` — 简化的 Git 操作 |
| [explanatory-output-style](./explanatory-output-style/) | 为实现选择和代码库模式提供教学性见解（模拟已弃用的 Explanatory 输出风格） | **Hook：** SessionStart — 在每个会话开始时注入教学性上下文 |
| [feature-dev](./feature-dev/) | 结构化的 7 阶段功能开发工作流 | **命令：** `/feature-dev` — 引导式功能开发工作流<br>**Agent：** `code-explorer`、`code-architect`、`code-reviewer` — 用于代码库分析、架构设计和质量审查 |
| [frontend-design](./frontend-design/) | 创建独特、可用于生产的前端界面，避免千篇一律的 AI 审美 | **Skill：** `frontend-design` — 前端工作时自动调用，提供大胆的设计选择、排版、动画和视觉细节指导 |
| [hookify](./hookify/) | 通过分析对话模式或明确指令，轻松创建自定义 Hook 以防止不良行为 | **命令：** `/hookify`、`/hookify:list`、`/hookify:configure`、`/hookify:help`<br>**Agent：** `conversation-analyzer` — 分析对话中的问题行为<br>**Skill：** `writing-rules` — Hookify 规则语法指导 |
| [learning-output-style](./learning-output-style/) | 交互式学习模式，在决策点要求用户编写有意义的代码（模拟未发布的 Learning 输出风格） | **Hook：** SessionStart — 在决策点鼓励用户编写有意义的代码（5–10 行），同时提供教学性见解 |
| [plugin-dev](./plugin-dev/) | 开发 Claude Code 插件的综合工具包，包含 7 个专家 Skill 和 AI 辅助创建 | **命令：** `/plugin-dev:create-plugin` — 8 阶段引导式插件构建工作流<br>**Agent：** `agent-creator`、`plugin-validator`、`skill-reviewer`<br>**Skill：** Hook 开发、MCP 集成、插件结构、设置、命令、Agent 和 Skill 开发 |
| [pr-review-toolkit](./pr-review-toolkit/) | 综合 PR 审查 Agent，专注于注释、测试、错误处理、类型设计、代码质量和代码简化 | **命令：** `/pr-review-toolkit:review-pr` — 可选审查维度（comments、tests、errors、types、code、simplify、all）<br>**Agent：** `comment-analyzer`、`pr-test-analyzer`、`silent-failure-hunter`、`type-design-analyzer`、`code-reviewer`、`code-simplifier` |
| [ralph-wiggum](./ralph-wiggum/) | 交互式自引用 AI 循环，用于迭代开发。Claude 反复处理同一任务直至完成 | **命令：** `/ralph-loop`、`/cancel-ralph` — 启动/停止自主迭代循环<br>**Hook：** Stop — 拦截退出尝试以继续迭代 |
| [security-guidance](./security-guidance/) | 安全提醒 Hook，在编辑文件时警告潜在安全问题 | **Hook：** PreToolUse — 监控 9 种安全模式，包括命令注入、XSS、eval 使用、危险 HTML、pickle 反序列化和 os.system 调用 |

## 安装

这些插件已包含在 Claude Code 仓库中。要在自己的项目中使用：

1. 全局安装 Claude Code：
```bash
npm install -g @anthropic-ai/claude-code
```

2. 进入项目目录并运行 Claude Code：
```bash
claude
```

3. 使用 `/plugin` 命令从市场安装插件，或在项目的 `.claude/settings.json` 中配置。

插件安装和配置的详细说明请参阅[官方文档](https://docs.claude.com/en/docs/claude-code/plugins)。

## 插件结构

每个插件遵循标准的 Claude Code 插件结构：

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # 插件元数据
├── commands/                # 斜杠命令（可选）
├── agents/                  # 专用 Agent（可选）
├── skills/                  # Agent Skills（可选）
├── hooks/                   # 事件处理器（可选）
├── .mcp.json                # 外部工具配置（可选）
└── README.md                # 插件文档
```

## 贡献

向本目录添加新插件时：

1. 遵循标准插件结构
2. 包含完整的 README.md
3. 在 `.claude-plugin/plugin.json` 中添加插件元数据
4. 记录所有命令和 Agent
5. 提供使用示例

## 了解更多

- [Claude Code 文档](https://docs.claude.com/en/docs/claude-code/overview)
- [插件系统文档](https://docs.claude.com/en/docs/claude-code/plugins)
- [Agent SDK 文档](https://docs.claude.com/en/api/agent-sdk/overview)
