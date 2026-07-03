# Claude Code

![](https://img.shields.io/badge/Node.js-18%2B-brightgreen?style=flat-square) [![npm]](https://www.npmjs.com/package/@anthropic-ai/claude-code)

[npm]: https://img.shields.io/npm/v/@anthropic-ai/claude-code.svg?style=flat-square

Claude Code 是一款运行在终端中的智能编程工具。它能理解你的代码库，通过自然语言命令帮你更快地完成开发：执行日常任务、解释复杂代码、处理 Git 工作流等。你可以在终端、IDE 中使用，也可以在 GitHub 上 @claude。

**更多信息请参阅[官方文档](https://code.claude.com/docs/en/overview)**。

<img src="./demo.gif" />

## 快速开始

> [!NOTE]
> 通过 npm 安装的方式已弃用，请使用下方推荐的方法。

更多安装选项、卸载步骤和故障排除，请参阅[安装文档](https://code.claude.com/docs/en/setup)。

1. 安装 Claude Code：

    **MacOS/Linux（推荐）：**
    ```bash
    curl -fsSL https://claude.ai/install.sh | bash
    ```

    **Homebrew（MacOS/Linux）：**
    ```bash
    brew install --cask claude-code
    ```

    **Windows（推荐）：**
    ```powershell
    irm https://claude.ai/install.ps1 | iex
    ```

    **WinGet（Windows）：**
    ```powershell
    winget install Anthropic.ClaudeCode
    ```

    **NPM（已弃用）：**
    ```bash
    npm install -g @anthropic-ai/claude-code
    ```

2. 进入你的项目目录，运行 `claude`。

## 插件

本仓库包含多个 Claude Code 插件，通过自定义命令和 Agent 扩展功能。可用插件的详细说明请参阅[插件目录](./plugins/README.md)。

## 报告 Bug

欢迎反馈。你可以在 Claude Code 内使用 `/bug` 命令直接报告问题，也可以提交 [GitHub Issue](https://github.com/anthropics/claude-code/issues)。

## 加入 Discord

加入 [Claude 开发者 Discord](https://anthropic.com/discord)，与其他使用 Claude Code 的开发者交流，获取帮助、分享反馈、讨论项目。

## 数据收集、使用与保留

使用 Claude Code 时，我们会收集反馈数据，包括使用情况（如代码接受或拒绝）、相关对话数据，以及通过 `/bug` 命令提交的用户反馈。

### 我们如何使用你的数据

请参阅我们的[数据使用政策](https://code.claude.com/docs/en/data-usage)。

### 隐私保护措施

我们已实施多项保护措施，包括：敏感信息的有限保留期限、对用户会话数据的受限访问，以及明确禁止将反馈用于模型训练的政策。

完整条款请参阅[商业服务条款](https://www.anthropic.com/legal/commercial-terms)和[隐私政策](https://www.anthropic.com/legal/privacy)。
