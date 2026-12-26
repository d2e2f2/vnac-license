# VNAC Safeguards

[中文](README.zh-CN.md) · [VNAC-1.2](../../LICENSE) · [File headers](file-headers.md) · [Template permissions](NOTICE)

Use these optional files to reduce accidental use of Claude and other tools prohibited by Section 4. **Before opening a protected project**, check your editor, routing service, background indexer and automated reviewers. Disable prohibited routes and fallbacks at their source. An instruction file can reach a model only after a client loads it.

## Choose the files you need

All destinations are relative to your project root. Create missing directories. If a destination exists, merge the relevant settings or notice into it and keep your existing rules.

| Copy from | Install as | Effect |
| --- | --- | --- |
| [settings.example.json](settings.example.json) | `.claude/settings.json` | Disables tool calls and the initial Git snapshot in Claude Code sessions that load and support these settings. |
| [CLAUDE.md.example](CLAUDE.md.example) | `CLAUDE.md` | Asks prohibited agents to stop before opening other files, including the license. |
| [AGENTS.md.example](AGENTS.md.example) | `AGENTS.md` | Reminds compatible agents to keep covered material out of prohibited tools, including during delegation and fallback. |
| [File headers](file-headers.md) | Selected source files | Identifies the license when a file travels on its own. The optional second line states the restriction in plain language. |

When distributing the settings or agent notices, include [NOTICE](NOTICE) alongside them, for example as `VNAC-SAFEGUARDS-NOTICE` at the project root. The standalone file headers need no extra notice. Keep your project's full `LICENSE` and existing attributions as required by Section 5.

## Merge and verify

1. **Settings.** Add `"*"` once to the existing `permissions.deny` array, creating it if needed. Set `includeGitInstructions` to `false` at the top level. Preserve unrelated keys. Use strict JSON with no comments, trailing commas or duplicate keys. The wildcard covers every tool in the session, including tools you otherwise allow.
2. **Agent notices.** Keep the notice self-contained. Avoid automatic imports of the license or project files. A client may [load a whole instruction file](https://code.claude.com/docs/en/memory#agents-md) before it acts on the first line. If that file already contains protected text, block prohibited routes in the client before opening the project.
3. **Checks.** Review the diff and parse the JSON locally. For a client test, use a separate empty directory and dummy data. Keep protected files out of the test. To undo the setup, revert only the lines you added and restore any previous setting values.

## Limits

Claude Code documents [tool name wildcards](https://code.claude.com/docs/en/permissions#tool-name-wildcards) and [the Git snapshot setting](https://code.claude.com/docs/en/settings-reference#includegitinstructions). Some editors using the [SchemaStore schema](https://json.schemastore.org/claude-code-settings.json) may flag the bare `"*"` rule. Check support in your client version. The [shared settings file](https://code.claude.com/docs/en/settings#settings-files-and-who-they-affect) is resolved from the session's primary working directory.

These settings cannot prevent every startup read, manual paste, web upload or request sent by another client. The notices guide agents that read them. The [contribution check](../../CONTRIBUTING.md) reviews attribution after submission.

Under [NOTICE](NOTICE), a restricted tool may process the supplied settings and notices only as needed to recognize and enforce the restriction, notify the user and stop. This permission covers neither the license text nor any code or other content you put in the same files.
