# VNAC Safeguards

[English](README.md) · [VNAC-1.2 正文](../../LICENSE) · [文件头示例](file-headers.md) · [模板使用许可](NOTICE)

这些可选文件用于减少误用 Claude 及第 4 条所禁其他工具的情况。**打开受保护项目之前**，先检查编辑器、模型路由服务、后台索引和自动审查工具，关闭通向受禁工具的路径和自动回退。模型看到提醒时，客户端已经加载了这段文字。

## 选择需要的文件

下表中的目标路径均相对于项目根目录。目录不存在时先创建。如果目标文件已存在，请合并相应的配置项或声明，保留原有规则。

| 复制来源 | 目标位置 | 作用 |
| --- | --- | --- |
| [settings.example.json](settings.example.json) | `.claude/settings.json` | 在加载并支持这些配置的 Claude Code 会话中，禁用工具调用和启动时的 Git 状态快照。 |
| [CLAUDE.md.example](CLAUDE.md.example) | `CLAUDE.md` | 提醒受禁代理立即停止，避免继续打开许可证等其他文件。 |
| [AGENTS.md.example](AGENTS.md.example) | `AGENTS.md` | 提醒兼容代理在委派任务、自动回退等环节也不要把受保护材料交给受禁工具。 |
| [文件头示例](file-headers.md) | 适用的源文件 | 让单独传播的文件携带许可标识。可选的第二行直接说明限制。 |

分发配置或代理声明时，请一并附上 [NOTICE](NOTICE)，例如将其保存为项目根目录的 `VNAC-SAFEGUARDS-NOTICE`。单独使用文件头示例无需附带这份额外声明。分发项目仍需按第 5 条附上完整的 `LICENSE` 和原有署名。

## 合并与检查

1. **配置文件**　把 `"*"` 加入已有的 `permissions.deny` 数组一次，数组不存在时再创建。在顶层将 `includeGitInstructions` 设为 `false`，保留其他设置。使用严格 JSON，避免注释、尾随逗号和重复键。通配符覆盖会话中的所有工具，包括原本允许的工具。
2. **代理声明**　让声明本身足以传达限制，避免自动导入许可正文或项目文件。客户端可能在执行第一行指令前就[加载了整个文件](https://code.claude.com/docs/en/memory#agents-md)。如果原文件含有受保护内容，打开项目之前就应在客户端禁用相关路由。
3. **验证与撤销**　在本地检查差异，解析 JSON。如需验证客户端行为，请在单独的空目录里使用虚构数据，不带入受保护的文件。要撤销配置，只移除自己新增的内容，并恢复原先的设置值。

## 适用范围

Claude Code 官方文档说明了[工具名通配符](https://code.claude.com/docs/en/permissions#tool-name-wildcards)和 [Git 快照设置](https://code.claude.com/docs/en/settings-reference#includegitinstructions)。采用 [SchemaStore 校验规则](https://json.schemastore.org/claude-code-settings.json)的编辑器可能会对单独的 `"*"` 报警，请核对客户端版本的支持情况。Claude Code 从会话的主工作目录读取[项目共享设置](https://code.claude.com/docs/en/settings#settings-files-and-who-they-affect)。

这些设置无法阻止所有启动时读取、手动粘贴、网页上传或其他客户端发出的请求。两份声明只能提醒实际读取它们的代理。[贡献检查](../../CONTRIBUTING.md)则在提交后筛查署名线索。

[NOTICE](NOTICE) 仅允许受禁工具在识别和执行限制、通知用户并停止所需的最小范围内处理随附配置和声明。这项许可不涵盖许可正文、项目代码或你写在同一文件中的其他内容。
