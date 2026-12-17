# Connect a host or check its setup

Installing this Agent Skill supplies instructions. The CLI, saved gateway profile, local workspace bindings and host settings have separate lifecycles. A request to update the Skill does not authorize changing hooks. For a normal read, use the [current workspace](workspace.md).

## Check before changing anything

Use `tb harness --help` to check installed support. Work from the intended trusted root and inspect both scopes. The default is **global**. Check the host program, root, files, roles and launcher paths. A detected executable only proves discovery.

```sh
tb harness ls --scope global --json
tb harness ls --scope project --json
tb harness doctor codex --scope project --json
```

The persistent host names are `codex`, `claude`, `pi` and `agy`. Codex and Claude Code receive hook replies in `additionalContext`. agy uses `injectSteps` and reports work through `PreInvocation`. Pi uses an extension that queues a hidden hint for the same session's next turn without starting a turn.

## Choose only the requested features

| Intent | Install options |
|---|---|
| Declare the nearest valid manifest on SessionStart, without collecting events | `--announce-only` |
| Record activity metadata locally, including session history and startup hints | `--activity` (default if no feature is selected). Add `--no-announce` to omit hints. |
| Identify observations by project | `--project api` adds a public alias and enables activity. Select the installation scope separately. |
| Read existing bindings over stdio | `--mcp` alone supplies resources, get, ls, read and grep. |
| Enable additional workspace capabilities | `--tools` for approved calls, `--materials` for versioned reads, `--history` for project-only session metadata matching the manifest label. Each enables MCP. |

Use public labels. The activity `--workspace` label is fixed at setup, defaulting to the project manifest's name when available or `coding`. The startup hint resolves the **session directory** independently. Changing a manifest does not relabel existing collectors. A hint reveals selected names and counts, never evidence of approval or a live connection.

Global activity can observe other projects. Keep collection as narrow as requested. `--herdr` opts into a local terminal hint. `--context` records private excerpts in local plaintext. `--history-context` separately allows MCP to read recorded excerpts for one session and requires `--history`. Neither is needed for status checks. Use either only with explicit authorization for that data and scope.

## Preview, apply and verify

These are alternative previews. Select just the host and features needed.

```sh
tb harness install claude --scope project --announce-only --dry-run --json
tb harness install codex --scope project --activity --project api --mcp --dry-run --json
tb harness install pi --scope project --mcp --dry-run --json
tb harness install agy --scope project --activity --dry-run --json
```

For an authorized change check `blocked`, the proposed changes and the actual files. Replace `--dry-run` with `--approve '<approval>'` on the same command. Review a fresh preview on drift. Use one host to change existing choices. `--all` can preserve existing choices rather than apply the new options to every host.

- Activity and MCP are independent roles. An announcement-only hook occupies the activity role. The same managed role across scopes can conflict. Do not remove other projects' settings to resolve a conflict without authorization.
- An unmanaged entry can belong to a manually configured host or plugin. Inspect it before adding a second integration. Do not overwrite or adopt it automatically.
- Run `doctor` again in the same scope. Confirm actual delivery in a trusted session when available. For MCP, refresh `resources` and try the authorized read. For activity, check retained events for the expected host, label and project. Announcement-only mode leaves no activity event. Distinguish installed files, a working launcher, host trust and observed delivery.
- If files or a launcher are missing after an upgrade, preview `tb harness repair codex --scope project --dry-run --json`. To remove just the managed activity role, preview `tb harness uninstall codex --scope project --activity --dry-run --json`. Apply only reviewed changes. Uninstall leaves activity data intact. Do not use `tb activity clear` as a repair step.

## One launch or another adapter

Only when a new launch is requested, preview `tb harness run codex --mcp --dry-run --json` or `tb harness run pi --activity --dry-run --json`. Drop the preview flags to launch. Pass native arguments after `--`. Temporary mode supports Codex and Claude Code, plus Pi activity only. Avoid duplicate integrations. Use `tb harness export --activity --mcp --json` for a custom host's command, argument array and input contract. Export neither changes settings nor starts the host.
