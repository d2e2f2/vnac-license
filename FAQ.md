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

Yes. You can keep a fork private or charge for copies of a binary. VNAC does not require you to supply source code. When distributing copies, include the full license and existing notices, and identify your changes and who made them.

[Section 2](LICENSE) gives each eligible recipient the right to distribute and sell copies. Section 5(a) requires you to license the whole covered combined program under VNAC when you distribute it. Even if you charged for the download, a customer who follows VNAC can give away copies or resell them. You cannot revoke those permissions through your own sales terms.

These rights cover the program copies. They do not grant access to a separate hosted service or the right to transfer an account. Independent third-party materials retain their own terms, which may include source code obligations.

### Where does a combined program end?

A program that directly imports a VNAC library, links it statically or dynamically, or integrates it through a dedicated wrapper is covered. An independent client calling a service through a standard HTTP API ordinarily stays independent. Sharing a repository, a machine, a compiler or a runtime alone changes nothing. A thin proxy intended to evade the restrictions does not remove them.

### Can Claude edit just the part of my app that never calls the VNAC library?

No. Once your app is a covered combined program, [Section 4](LICENSE) applies to every part, even in private. If your app imports a VNAC library to generate reports, the restriction extends to the code for its settings screen, even if that code never reads or calls the library.

If you developed the screen independently without using covered material, integrating it later does not make that earlier work a breach. A separate program stays outside the combination if its only connection is a standard API call.

### Can I combine VNAC with MIT, Apache or GPL code?

Keep upstream rights and notices intact. A permissive component can retain its own terms if you can satisfy them alongside VNAC for the whole. VNAC adds restrictions that the GPL family generally forbids imposing on recipients of a combined work. If the terms conflict, do not distribute that combination. Independent programs can still be distributed side by side.

### Can I publish a repository or train a different model?

Public hosting alone is fine. Knowingly supplying Anthropic with covered code, embeddings, training examples or evaluation sets through any intermediary is prohibited. Other training is subject to the same license conditions. Training alone does not automatically bring all resulting weights under VNAC.

### What if someone uses Claude on my public repository and sends me a pull request?

You do not breach VNAC merely because an unrelated third party scraped your public repository or used Claude on it independently. The same goes for receiving an unsolicited pull request. If you request, arrange or otherwise cause Claude to process covered material, [Section 4](LICENSE) applies to you. Review the contribution separately before deciding whether to merge it.

### What if my IDE accidentally sent code to Claude?

Stop the processing and affected use immediately. Disable the route, request removal of the transmitted material where possible, and address the effects and risk of recurrence. For a first, unintentional breach concerning that work, Section 6 reinstates rights once you complete the remedy within 30 days of discovery or notice, whichever came first. Intentional, repeated or uncured breaches require written permission to resume. A CI flag alone does not establish a breach.

### Can I use Claude to check whether I can use Claude?

No. See [Sections 4 and 9](LICENSE).

## 中文常见问题

### 能用 Codex、ChatGPT、Gemini 或 DeepSeek 吗？

可以。请确认服务没有把受保护材料交给[第 4 条](LICENSE)禁用的任何模型或编程代理。如果你知道接收方属于许可排除的主体，就不能向其提供材料。检查工具时要看自动回退、索引和审查实际走哪条路径。模型列表里有 Claude 没关系，后台把源码发给它则违反第 4 条。

### 给 Claude Code 换一个模型行吗？

换模型也不行。第 4(b) 条禁用 Claude Code，也禁用由 Anthropic 等被排除主体开发、发布或专为这些主体定制的其他编程代理。通过其他客户端、云平台或代理调用 Claude 处理作品也受禁。仅安装工具或用它处理无关项目不受影响。

### Anthropic 员工可以以个人身份贡献吗？

第 1 条关注的是当事人以什么身份行事。独立为自己工作的人可以参与，代表 Anthropic 或按其指示行事的人无法获得本许可。贡献者仍需确认自己有权授权相关成果。

### 可以商用、保留私有分支或只分发二进制文件吗？

可以。你可以保留私有分支，也可以只分发二进制文件并收取费用。VNAC 不要求你提供源码。分发时须附上完整许可和原有声明，注明改动及作者。

[第 2 条](LICENSE)赋予符合条件的接收者分发和出售副本的权利。第 5(a) 条要求你在分发时将受保护的组合程序整体按 VNAC 授权。即使你收取了下载费用，买家只要遵守 VNAC，仍可免费再分发或转售程序副本。你不能通过销售条款收回这些权利。

这些权利适用于程序副本，不包含独立在线服务的访问权或账号转让权。独立的第三方材料仍按各自的许可使用，相关许可可能另有提供源码的要求。

### 哪些依赖关系会让整个程序受 VNAC 约束？

直接导入 VNAC 库、静态或动态链接、通过专用封装集成，都会让组合程序受到约束。独立客户端通过标准 HTTP API 调用服务，通常仍保持独立。只共用仓库、机器、编译器或运行时不会触发传递。为规避限制而加一层代理也无法解除限制。

### 只让 Claude 改应用里不调用 VNAC 库的部分，可以吗？

不行。应用一旦成为受保护的组合程序，[第 4 条](LICENSE)就适用于其中的每个部分，私下使用也一样。比如，应用导入了一个 VNAC 库来生成报表，即使设置页面完全不读取或调用这个库，也不能把该页面的代码交给 Claude。

如果你先前独立开发这个页面时没有使用受保护材料，后来集成 VNAC 库不会导致先前的开发行为违规。另一个独立程序仅通过标准 API 与应用通信，也不会因此成为组合程序的一部分。

### 能和 MIT、Apache 或 GPL 代码一起用吗？

保留上游的权利与声明。只要能同时满足双方条件，宽松许可的组件可以保留原许可，组合程序整体按 VNAC 分发。GPL 系列通常不允许对组合程序的接收者施加 VNAC 这样的额外限制。条件冲突时，请勿分发该组合。独立程序仍可一同发布。

### 可以公开仓库或训练其他模型吗？

可以公开。明知接收方是 Anthropic 时，即使经过中间人，也不得提供受保护的代码、向量、训练样本或评测集。其他模型的训练同样要遵守许可条件，单凭训练行为不会让训练得到的权重自动受 VNAC 约束。

### 有人擅自用 Claude 处理我的公开仓库，还给我发了 PR，我会违约吗？

无关第三方自行抓取公开仓库或用 Claude 处理其中的内容，本身不会让你违约。仅仅收到未经邀请的 PR 也一样。如果你主动要求、安排或促成 Claude 处理受保护材料，例如请别人用 Claude 审查代码，你的行为仍受[第 4 条](LICENSE)约束。是否合并这份 PR，还需单独审查贡献内容。

### 编辑器不小心把代码发给了 Claude 怎么办？

立即停止相关处理和使用。关闭发送路径，在可行时请求删除已传材料，合理补救影响并防止重演。针对该作品首次无意违规时，从发现或收到通知之中较早的时间起算，30 天内完成补救即可按第 6 条自动恢复授权。故意、重复或逾期未补救的违规需要书面许可才能恢复使用。一次自动检查报警不足以认定违约。

### 我能用 Claude 来判断自己能不能用 Claude 吗？

不能。详见[第 4 条和第 9 条](LICENSE)。
