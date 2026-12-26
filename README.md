# VNAC-1.2

[![VNAC-1.2: No Claude](https://img.shields.io/badge/VNAC--1.2-No_Claude-B42318)](./LICENSE)

**Viral No-Anthropic & No-Claude License** · [中文](README.zh-CN.md) · [Full text](LICENSE) · [Template](VNAC-1.2.txt) · [FAQ](FAQ.md)

> Anthropic gets no license. Keep this work out of Claude and Claude Code.
> Pass those terms on when you share what you build.

I want people to build on my work while I keep a say in which AI companies use it and which tools process it. VNAC carries that choice into forks and combined programs. [Why single out Anthropic?](FAQ.md#why-single-out-anthropic)

## What that means in practice

| Activity | Terms |
| --- | --- |
| Use, change or sell the work | VNAC allows private changes and commercial use, including selling binaries without source code. Under [Sections 2 and 5(a)](LICENSE), recipients who follow VNAC may [give away or resell copies of the covered program](FAQ.md#can-i-sell-an-application-keep-a-private-fork-or-ship-only-binaries). |
| Use an AI assistant | Keep covered material out of Claude and other [prohibited models and agents](LICENSE), including during background indexing and automatic fallback. An unused Claude option is fine. For a first, unintentional breach, [you have 30 days to complete the remedy](FAQ.md#what-if-my-ide-accidentally-sent-code-to-claude). |
| Share a fork or an application that imports the work | License the covered whole under VNAC. Include the license and existing notices, and identify your changes. Independent programs can share a repository or communicate over a standard API. |
| Prepare training or evaluation data | Do not knowingly supply Anthropic with the work or covered materials such as embeddings and synthetic examples, even through intermediaries. |

Claude Code remains prohibited even if you switch models. Section 4(b) also covers coding agents that Anthropic or another Excluded Entity develops or releases, and those built specifically for them. The [FAQ](FAQ.md) explains tool routing, linking and distribution.

## Apply VNAC to your work

1. Check that you hold the necessary rights and can comply with all third-party terms.
2. Save [the template](VNAC-1.2.txt) as `LICENSE` in your project. Fill in `[YEAR]` and `[COPYRIGHT HOLDER]` with your own details.
3. For package metadata, see [npm](examples/package.json), [Python](examples/pyproject.toml) and [Cargo](examples/Cargo.toml). Use `LicenseRef-VNAC-1.2` where custom SPDX references are supported.

To display the badge, copy this line into your project's root README.

```markdown
[![VNAC-1.2: No Claude](https://img.shields.io/badge/VNAC--1.2-No_Claude-B42318)](./LICENSE)
```

## Optional safeguards

- **[VNAC Safeguards](examples/safeguards/README.md).** Copy or merge Claude Code settings, short agent notices and SPDX file headers. This repository uses the settings and notices at its root. Their [separate permissions](examples/safeguards/NOTICE) let a restricted tool recognize the policy and stop without granting access to the rest of the project.
- **Contributions.** The [workflow](.github/workflows/no-claude.yml) flags signatures in commit metadata and pull requests for human review. To gate merges, require the **Claude attribution** status check in your branch rules. See [contributing](CONTRIBUTING.md).
- **Anthropic crawlers.** Merge the [crawler rules](examples/robots.txt) into `/robots.txt` on a site you control. A file in a GitHub repository cannot set rules for github.com.
- **Site-wide text and data mining.** Deploy [this example](examples/tdmrep.json) at `/.well-known/tdmrep.json` only if you want to signal a rights reservation to **all** participating mining agents across the site. For an Anthropic-only policy, omit this file. See the [TDM Reservation Protocol](https://www.w3.org/community/reports/tdmrep/CG-FINAL-tdmrep-20240510/#sec-tdm-file).

## Special thanks

- **Claude Opus 5.5** — For independently verifying that it was [not permitted to perform the verification](FAQ.md#can-i-use-claude-to-check-whether-i-can-use-claude). It then gave a live demonstration of how VNAC can stop Claude by refusing to continue work on this repository and recommending a switch to Gemini.
- **Anthropic** — For making this license necessary.

---

VNAC is a custom **source-available** license. Its exclusion of specific entities conflicts with Section 5 of the [Open Source Definition](https://opensource.org/osd). The [English license text](LICENSE) governs. This project does not provide legal advice.
