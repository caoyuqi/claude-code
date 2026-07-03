# 设置示例

Claude Code 设置文件示例，主要用于组织级部署。可将这些文件作为起点，按需调整。

这些设置可应用于[设置层级](https://code.claude.com/docs/en/settings#settings-files)的任意级别，但部分属性仅在企业级设置中生效（如 `strictKnownMarketplaces`、`allowManagedHooksOnly`、`allowManagedPermissionRulesOnly`）。

## 配置示例

> [!WARNING]
> 这些示例由社区维护，可能不受支持或存在错误。你需要自行确保设置配置的正确性。

| 设置项 | [`settings-lax.json`](./settings-lax.json) | [`settings-strict.json`](./settings-strict.json) | [`settings-bash-sandbox.json`](./settings-bash-sandbox.json) |
|---------|:---:|:---:|:---:|
| 禁用 `--dangerously-skip-permissions` | ✅ | ✅ | |
| 阻止插件市场 | ✅ | ✅ | |
| 阻止用户和项目定义的权限 `allow` / `ask` / `deny` | | ✅ | ✅ |
| 阻止用户和项目定义的 Hook | | ✅ | |
| 拒绝 Web 抓取和搜索工具 | | ✅ | |
| Bash 工具需要审批 | | ✅ | |
| Bash 工具必须在沙箱内运行 | | | ✅ |

## 提示

- 可合并以上示例中的片段，以达到你期望的配置
- 设置文件必须是有效的 JSON
- 在向组织部署配置文件之前，先在本地测试：应用到 `managed-settings.json`、`settings.json` 或 `settings.local.json`
- `sandbox` 属性仅适用于 `Bash` 工具；不适用于其他工具（如 Read、Write、WebSearch、WebFetch、MCP）、Hook 或内部命令

## 完整文档

所有可用托管设置的完整说明请参阅 https://code.claude.com/docs/en/settings。
