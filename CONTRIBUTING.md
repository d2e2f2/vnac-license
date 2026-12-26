# Contributing

For wording changes, describe the situation a reader would face and how the proposed text resolves it. Keep [the template](VNAC-1.2.txt) and [the repository license](LICENSE) identical except for the copyright line. Update both language editions of the guidance when the meaning changes.

When editing either file in a pair, update its counterpart in the same change. The two files must remain byte-for-byte identical.

| Project file | Template |
| --- | --- |
| [`.claude/settings.json`](.claude/settings.json) | [`settings.example.json`](examples/safeguards/settings.example.json) |
| [`CLAUDE.md`](CLAUDE.md) | [`CLAUDE.md.example`](examples/safeguards/CLAUDE.md.example) |
| [`AGENTS.md`](AGENTS.md) | [`AGENTS.md.example`](examples/safeguards/AGENTS.md.example) |

## Before submitting

- Submit on your own behalf or for an eligible organization. You must have the right to license your contribution under VNAC-1.2.
- Keep project material and your submission out of the models and coding agents prohibited by [Section 4](LICENSE), including Claude and Claude Code. This applies to automated indexing, routing, reviews and drafting commit messages or pull requests. Other tools are welcome under Sections 3 and 4.
- Preserve existing notices and identify the changes you made. By submitting a contribution, you offer the rights you control under VNAC-1.2.

## How attribution review works

The [Claude attribution check](.github/workflows/no-claude.yml) looks at commit author and committer email addresses, commit messages, and pull request titles and descriptions. It does not inspect file contents. On a new branch or when the previous tip is unavailable, it checks the commits listed in the push event and the branch tip.

A recognized tool signature or bot address fails the check and calls for human review. A possible disclosure of assistance produces a warning. If flagged in error, explain the context in the pull request so a maintainer can review it. Do not remove truthful attribution.

The check cannot verify which tools were used or reliably detect omitted, altered or fabricated attribution. A pass does not prove compliance, and a flag does not prove a breach.

A failed check cannot undo a push. Maintainers can require **Claude attribution** in branch rules to block merging while the check fails.
