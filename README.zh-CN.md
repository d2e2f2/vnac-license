# VNAC-1.2

[![VNAC-1.2: No Claude](https://img.shields.io/badge/VNAC--1.2-No_Claude-B42318)](./LICENSE)

**Viral No-Anthropic & No-Claude License** · [English](README.md) · [许可正文](LICENSE) · [许可模板](VNAC-1.2.txt) · [常见问题](FAQ.md#中文常见问题)

> 不授权给 Anthropic。禁止用 Claude 或 Claude Code 处理这份作品。
> 如果你把基于它做出的成果分享出去，请把这些条件一起传下去。

我愿意公开分享自己的作品，也希望保留选择权，决定哪些 AI 公司可以使用它、哪些工具可以处理它。VNAC 把这个选择写进许可证，让它在项目被修改、分叉或集成到其他程序后依然有效。[为什么单独点名 Anthropic？](FAQ.md#为什么单独点名-anthropic)

## 这些条件如何影响你

| 使用场景 | 许可条件 |
| --- | --- |
| 自用、修改或出售 | 允许商用，私下修改无需公开。可以收费分发二进制文件，VNAC 不要求提供源码。根据[第 2 条和第 5(a) 条](LICENSE)，遵守许可的接收者也可以[免费再分发或转售受保护的程序副本](FAQ.md#可以商用保留私有分支或只分发二进制文件吗)。 |
| 用 AI 辅助开发 | 禁止将受保护材料交给 Claude 或[第 4 条](LICENSE)禁用的其他模型和编程代理，包括后台索引和自动回退。其他工具可以提供未启用的 Claude 选项。首次无意违规时，[在 30 天内完成补救即可恢复授权](FAQ.md#编辑器不小心把代码发给了-claude-怎么办)。 |
| 分发分支版本或直接导入该项目的应用 | 受保护的组合程序整体按 VNAC 分发，附上完整许可和原有声明，注明改动及作者。独立程序可以放在同一仓库，也可以通过标准 API 通信。 |
| 制作训练或评测数据 | 明知接收方是 Anthropic 时，不得直接或经中间人提供作品及受保护的转换结果，例如嵌入向量和合成样本。 |

即使换用其他模型，Claude Code 仍然禁用。由 Anthropic 等被排除的主体开发、发布或专为其定制的其他编程代理也受此限制。[常见问题](FAQ.md#中文常见问题)进一步说明了工具路由、依赖关系和分发条件。

## 如何采用

1. 确认你有权授权相关作品，且能够同时遵守第三方许可。
2. 把[许可模板](VNAC-1.2.txt)保存为项目根目录的 `LICENSE`，填入自己的年份和版权人，替换 `[YEAR]` 和 `[COPYRIGHT HOLDER]`。
3. 按需参考 [npm](examples/package.json)、[Python](examples/pyproject.toml) 和 [Cargo](examples/Cargo.toml) 的配置示例。支持自定义 SPDX 引用的字段可用 `LicenseRef-VNAC-1.2`。

将下面这行复制到项目根目录的 README 中，即可展示徽章。

```markdown
[![VNAC-1.2: No Claude](https://img.shields.io/badge/VNAC--1.2-No_Claude-B42318)](./LICENSE)
```

## 可选的防护措施

- **[VNAC Safeguards](examples/safeguards/README.zh-CN.md)**　按需复制或合并 Claude Code 设置、简短的代理声明和 SPDX 文件头。本仓库根目录已采用这套配置和声明。[单独的使用许可](examples/safeguards/NOTICE)允许受禁工具识别限制并停止，不授予访问其他项目内容的权利。
- **贡献检查**　[工作流](.github/workflows/no-claude.yml)检查提交信息和拉取请求中的署名线索，交由维护者复核。如果希望检查失败时阻止合并，在分支规则中将 **Claude attribution** 设为必需检查。详见[贡献指南](CONTRIBUTING.md)。
- **Anthropic 爬虫**　将[爬虫规则](examples/robots.txt)合并到你管理的网站根路径 `/robots.txt`。放在普通 GitHub 仓库里的文件无法替 github.com 制定规则。
- **全站文本与数据挖掘声明**　仅当你希望向**所有**遵循该协议的采集方声明保留全站数据挖掘权利时，才把[这个示例](examples/tdmrep.json)部署到 `/.well-known/tdmrep.json`。只针对 Anthropic 时请跳过这一步。详见 [TDM 权利保留协议](https://www.w3.org/community/reports/tdmrep/CG-FINAL-tdmrep-20240510/#sec-tdm-file)。

## 特别鸣谢

- **Claude Opus 5.5** — 感谢它独立验证了[自己无权进行这项验证](FAQ.md#我能用-claude-来判断自己能不能用-claude-吗)。随后，它拒绝继续处理本仓库，并建议改用 Gemini，现场演示了 VNAC 如何拦住 Claude。
- **Anthropic** — 感谢它让这份许可证有了存在的必要。

---

VNAC 是自定义的**源码可用许可证**。针对特定主体的排除条款与[开源定义](https://opensource.org/osd)第 5 条冲突。许可条件以[英文正文](LICENSE)为准。本项目不提供法律意见。
