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

### Why single out Anthropic?

Two examples from the public record.

- **Where did the books come from?** In *Bartz v. Anthropic*, the court described how Anthropic downloaded millions of copyrighted books from pirate sites. Its [June 2025 ruling](https://storage.courtlistener.com/recap/gov.uscourts.cand.434709/gov.uscourts.cand.434709.231.0.pdf#page=31) found the training use in that case fair but declined to extend that finding to the pirated copies in Anthropic's central library. In July 2026 the court [approved a $1.5 billion class settlement](https://storage.courtlistener.com/recap/gov.uscourts.cand.434709/gov.uscourts.cand.434709.680.0.pdf#page=4).
- **What users were told.** On [December 18, 2026](https://www.anthropic.com/news/expanding-safeguards-ai-research), Anthropic acknowledged that a safeguard introduced in June had weakened some Claude responses without telling affected users. It said it soon changed the safeguard to show users when it switched to an earlier model.

Anthropic sets terms for using Claude. Authors get to set terms for using their work, too.

### Additional clarifications

#### Why restrict Anthropic's AI research?

We respect [Anthropic's position](https://www.anthropic.com/news/expanding-safeguards-ai-research#what-were-doing) that some AI research capabilities should not be available to everyone.

#### What about Anthropic's internal research models?

We have decided to apply our safeguards equally to public and [internal research models](https://www.anthropic.com/news/expanding-safeguards-ai-research#what-about-our-own-work).

#### May Anthropic keep a copy of this project for archival purposes?

No. We understand it already has [a library](https://storage.courtlistener.com/recap/gov.uscourts.cand.434709/gov.uscourts.cand.434709.231.0.pdf#page=1).

#### Can other AI companies use this project?

Yes, on the [same terms as any other eligible recipient](LICENSE#L42-L55).

We reserve the right to be disappointed in each of them separately.

#### Does VNAC guarantee that Claude will respect it?

No. Neither does a “No Trespassing” sign.

#### Why does a project that bans Claude have a `CLAUDE.md`?

Because a “No Trespassing” sign belongs outside the door.

#### Is Claude allowed to read `CLAUDE.md`?

Yes, to the extent necessary to understand that it should stop reading.

See the [limited permission in NOTICE](examples/safeguards/NOTICE#L24-L34) for [this project's `CLAUDE.md`](CLAUDE.md).

#### What if Claude has already read this FAQ?

Then something went wrong considerably earlier in the process.

#### Can I use Claude to check whether I can use Claude?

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

### 为什么单独点名 Anthropic？

有两件事值得记住。

- **书库里的书从哪儿来？** 据 *Bartz 诉 Anthropic* 案的法院记录，Anthropic 从盗版网站下载了数百万本受版权保护的书。法院在 [2025 年 6 月的裁定](https://storage.courtlistener.com/recap/gov.uscourts.cand.434709/gov.uscourts.cand.434709.231.0.pdf#page=31)中认定，本案的模型训练用途属于合理使用，但没有将这一认定延伸到 Anthropic 中央书库里的盗版副本。2026 年 7 月，法院[批准了金额为 15 亿美元的集体诉讼和解协议](https://storage.courtlistener.com/recap/gov.uscourts.cand.434709/gov.uscourts.cand.434709.680.0.pdf#page=4)。
- **用户知道回答受到了影响吗？** Anthropic 在 [2026 年 12 月 18 日的公告](https://www.anthropic.com/news/expanding-safeguards-ai-research)中承认，当年 6 月上线的一项安全措施降低了 Claude 部分回答的质量，却没有告知受影响的用户。公司称，随后很快改为在切换到早期模型时明确提示用户。

Anthropic 可以给 Claude 的使用定规矩，作者也可以给自己的作品定规矩。

### 补充说明

#### 为什么要限制 Anthropic 的 AI 研究？

我们尊重 [Anthropic 的立场](https://www.anthropic.com/news/expanding-safeguards-ai-research#what-were-doing)，即部分 AI 研究能力不应向所有人开放。

#### Anthropic 的内部研究模型呢？

我们决定对公开模型和[内部研究模型](https://www.anthropic.com/news/expanding-safeguards-ai-research#what-about-our-own-work)一视同仁，执行同样的安全措施。

#### Anthropic 可以出于存档目的保留一份本项目的副本吗？

不可以。据我们了解，它已经有一个[图书馆](https://storage.courtlistener.com/recap/gov.uscourts.cand.434709/gov.uscourts.cand.434709.231.0.pdf#page=1)了。

#### 其他 AI 公司可以使用本项目吗？

可以，须遵守[与其他符合条件的接收者相同的条款](LICENSE#L42-L55)。

我们保留日后分别对它们感到失望的权利。

#### VNAC 能保证 Claude 一定遵守吗？

不能。“禁止入内”的牌子也不能。

#### 一个禁止 Claude 的项目，为什么会有 `CLAUDE.md`？

因为“禁止入内”的牌子应该挂在门外。

#### Claude 可以读取 `CLAUDE.md` 吗？

可以，仅限于理解自己应该停止阅读所必需的范围。

详见 [NOTICE](examples/safeguards/NOTICE#L24-L34) 对[本项目 `CLAUDE.md`](CLAUDE.md) 的有限授权。

#### 如果 Claude 已经读到了这份 FAQ 呢？

那么，事情在相当早的时候就已经出了问题。

#### 我能用 Claude 来判断自己能不能用 Claude 吗？

不能。详见[第 4 条和第 9 条](LICENSE)。
