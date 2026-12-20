# VNAC in practice

[English](#english) · [中文](#中文常见问题) · [License](LICENSE)

## English

### Can I use Codex, ChatGPT, Gemini or DeepSeek?

Yes, provided the service keeps covered material out of all models and coding agents prohibited by [Section 4](LICENSE) and you do not knowingly supply it to an Excluded Entity. Check how the tool routes data during automatic fallback, indexing and review. A model picker that lists Claude is fine. A background call that sends your source to Claude is prohibited.

### What if Claude Code uses a different model?

Changing the model does not lift the restriction. Section 4(b) covers Claude Code and any other coding agent developed or released by or specifically for an Excluded Entity, including Anthropic. Claude also remains prohibited behind another client, a cloud provider or a proxy. Installing a tool or using it on unrelated work is fine.

### Can an Anthropic employee contribute privately?

Section 1 looks at the capacity in which a person acts. Someone working independently on their own behalf may contribute. Someone acting for Anthropic or at its direction cannot rely on VNAC. Employer rights in a contribution must still be respected.

### Can I sell an application, keep a private fork or ship only binaries?

Yes. Private changes can stay private. When distributing a covered application, include the full license and existing notices, identify your changes and their authorship, and grant VNAC rights in the covered whole. You can charge for binaries without supplying source under VNAC. You cannot impose proprietary terms that take those permissions away. Other licenses may impose additional obligations.

### Where does a combined program end?

A program that directly imports a VNAC library, links it statically or dynamically, or integrates it through a dedicated wrapper is covered. An independent client calling a service through a standard HTTP API ordinarily stays independent. Sharing a repository, a machine, a compiler or a runtime alone changes nothing. A thin proxy intended to evade the restrictions does not remove them.

### Can I combine VNAC with MIT, Apache or GPL code?

Keep upstream rights and notices intact. A permissive component can retain its own terms if you can satisfy them alongside VNAC for the whole. VNAC adds restrictions that the GPL family generally forbids imposing on recipients of a combined work. If the terms conflict, do not distribute that combination. Independent programs can still be distributed side by side.

### Can I publish a repository or train a different model?

Public hosting alone is fine. Independent scraping by someone else does not make you responsible. Knowingly supplying Anthropic with covered code, embeddings, training examples or evaluation sets through any intermediary is prohibited. Other training is subject to the same license conditions. Training alone does not automatically bring all resulting weights under VNAC.

### What if my IDE accidentally sent code to Claude?

Stop the processing and affected use immediately. Disable the route, request removal of the transmitted material where possible, and address the effects and risk of recurrence. For a first, unintentional breach concerning that work, section 6 reinstates rights once you complete the remedy within 30 days of discovery or notice, whichever came first. Intentional, repeated or uncured breaches require written permission to resume. A CI flag alone does not establish a breach.

## 中文常见问题

### 能用 Codex、ChatGPT、Gemini 或 DeepSeek 吗？

可以。请确认服务没有把受保护材料交给[第 4 条](LICENSE)禁用的任何模型或编程代理。如果你知道接收方属于许可排除的主体，就不能向其提供材料。检查工具时要看自动回退、索引和审查实际走哪条路径。模型列表里有 Claude 没关系，后台把源码发给它则违反第 4 条。

### 给 Claude Code 换一个模型行吗？

换模型也不行。第 4(b) 条禁用 Claude Code，也禁用由 Anthropic 等被排除主体开发、发布或专为这些主体定制的其他编程代理。通过其他客户端、云平台或代理调用 Claude 处理作品也受禁。仅安装工具或用它处理无关项目不受影响。

### Anthropic 员工可以以个人身份贡献吗？

第 1 条关注的是当事人以什么身份行事。独立为自己工作的人可以参与，代表 Anthropic 或按其指示行事的人无法获得本许可。贡献者仍需确认自己有权授权相关成果。

### 可以商用、保留私有分支或只分发二进制文件吗？

可以。私下修改无需公开。分发受保护的程序时，应附上完整许可和原有声明，注明改动及作者，按 VNAC 授权整个受保护的组合程序。VNAC 允许收费，也没有强制交付源码的要求，但不能用专有条款收回接收者已经获得的许可。其他适用许可证还可能有额外要求。

### 哪些依赖关系会让整个程序受 VNAC 约束？

直接导入 VNAC 库、静态或动态链接、通过专用封装集成，都会让组合程序受到约束。独立客户端通过标准 HTTP API 调用服务，通常仍保持独立。只共用仓库、机器、编译器或运行时不会触发传递。为规避限制而加一层代理也无法解除限制。

### 能和 MIT、Apache 或 GPL 代码一起用吗？

保留上游的权利与声明。只要能同时满足双方条件，宽松许可的组件可以保留原许可，组合程序整体按 VNAC 分发。GPL 系列通常不允许对组合程序的接收者施加 VNAC 这样的额外限制。条件冲突时，请勿分发该组合。独立程序仍可一同发布。

### 可以公开仓库或训练其他模型吗？

可以公开。第三方自行抓取不会自动让发布者承担违约责任。明知接收方是 Anthropic 时，即使经过中间人，也不得提供受保护的代码、向量、训练样本或评测集。其他模型的训练同样要遵守许可条件，单凭训练行为不会让训练得到的权重自动受 VNAC 约束。

### 编辑器不小心把代码发给了 Claude 怎么办？

立即停止相关处理和使用。关闭发送路径，在可行时请求删除已传材料，合理补救影响并防止重演。针对该作品首次无意违规时，从发现或收到通知之中较早的时间起算，30 天内完成补救即可按第 6 条自动恢复授权。故意、重复或逾期未补救的违规需要书面许可才能恢复使用。一次自动检查报警不足以认定违约。
