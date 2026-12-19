# VNAC-1.2

**Viral No-Anthropic & No-Claude License** · [中文](README.zh-CN.md) · [Full text](LICENSE) · [Template](VNAC-1.2.txt) · [FAQ](FAQ.md)

> Anthropic gets no license. Keep this work out of Claude and Claude Code.
> Pass those terms on when you share what you build.

I want people to build on my work while I keep a say in which AI companies use it and which tools process it. VNAC carries that choice into forks and combined programs.

## What that means in practice

| Activity | Terms |
| --- | --- |
| Use, change or sell the work | Commercial use is allowed. You can keep changes private. The restrictions still apply. |
| Use an AI assistant | Keep covered material out of Claude and Claude Code, including background indexing and automatic fallback. A tool offering Claude as an option is fine if it never sends the material there. |
| Share a fork or an application that imports the work | License the covered whole under VNAC. Include the license and existing notices, and identify your changes. Independent programs can share a repository or communicate over a standard API. |
| Prepare training or evaluation data | Do not knowingly supply Anthropic with the work or covered materials such as embeddings and synthetic examples, even through intermediaries. |

Claude Code, and any other coding agent developed or released by or specifically for Anthropic, remain prohibited even with another model. The [FAQ](FAQ.md) explains tool routing, linking, distribution and the one-time remedy for an accidental breach.

## Apply VNAC to your work

1. Check that you hold the necessary rights and can comply with all third-party terms.
2. Save [the template](VNAC-1.2.txt) as `LICENSE` in your project. Fill in `[YEAR]` and `[COPYRIGHT HOLDER]` with your own details.
3. For package metadata, see [npm](examples/package.json), [Python](examples/pyproject.toml) and [Cargo](examples/Cargo.toml). Use `LicenseRef-VNAC-1.2` where custom SPDX references are supported.

## Optional checks and site settings

- **Contributions.** The [workflow](.github/workflows/no-claude.yml) flags signatures in commit metadata and pull requests for human review. To gate merges, require the **Claude attribution** status check in your branch rules. See [contributing](CONTRIBUTING.md).
- **Anthropic crawlers.** Merge the [crawler rules](examples/robots.txt) into `/robots.txt` on a site you control. A file in a GitHub repository cannot set rules for github.com.
- **Site-wide text and data mining.** Deploy [this example](examples/tdmrep.json) at `/.well-known/tdmrep.json` only if you want to signal a rights reservation to **all** participating mining agents across the site. For an Anthropic-only policy, omit this file. See the [TDM Reservation Protocol](https://www.w3.org/community/reports/tdmrep/CG-FINAL-tdmrep-20240510/#sec-tdm-file).

VNAC is a custom **source-available** license. Its exclusions conflict with the [Open Source Definition](https://opensource.org/osd), particularly sections 5 and 6. The [English license text](LICENSE) sets the terms. This project publishes the license text and supporting guidance, and does not provide legal advice.
