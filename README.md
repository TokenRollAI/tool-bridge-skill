# Tool Bridge Agent Skill

Use [Tool Bridge](https://github.com/TokenRollAI/tool-bridge) from the agent window you already have. Read bound Context and projects, call approved tools, check work in progress and hand off versioned material.

## Install

Install with the open Agent Skills CLI:

```sh
npx skills add TokenRollAI/tool-bridge-skill
```

Or use it once without installing:

```sh
npx skills use TokenRollAI/tool-bridge-skill@tool-bridge
```

The installer supports Codex, Claude Code, Cursor, OpenCode, and other compatible agents. Select the `tool-bridge` skill if prompted.

For a user-wide installation or refresh, use `npx skills add TokenRollAI/tool-bridge-skill -g --skill tool-bridge`. Verify the global scope and linked agents with `npx skills list -g`. This updates agent instructions. Install the CLI separately and configure host features only where wanted.

## Connect a gateway

Install the Tool Bridge CLI with Node.js 22 or newer, then configure a gateway profile:

```sh
npm install -g @tool-bridge/cli
tb login --base-url https://gateway.example.com
tb whoami --json
```

For automation, inject `TB_BASE_URL` and a least-privileged `TB_SK` through the agent environment. Do not commit either value or paste the key into prompts.

## Work in your current window

With a compatible CLI, bind existing resources from the intended local project root. Substitute your actual project and resource names.

```sh
tb workspace bind bridge context://notes/plan.md skill://team/review
tb workspace show --json
```

If `tb_workspace` is already configured, ask the agent to refresh its resources in the same window. The [workspace guide](skills/tool-bridge/references/workspace.md) covers CLI reads, manifests, local bindings and approved tool calls. The host integration uses the saved login. Binding resources changes neither remote permissions nor local file tools.

```text
Read our bound plan and check the pricing rules on the remote project against it. Keep the local checkout untouched.
```

## Host integration and progress

With a compatible CLI, preview a startup hint for just one trusted repository. This example creates no files, records no activity and starts no agent.

```sh
tb harness ls --scope project
tb harness install claude --scope project --announce-only --dry-run --json
```

The [host guide](skills/tool-bridge/references/harness.md) covers Codex, Claude Code, Pi and agy. Enable only the features you need. For progress and follow-up, the [manager guide](skills/tool-bridge/references/progress.md) explains local activity, account tasks and repository evidence.

```text
Which windows need my input, and which have simply gone quiet? Check only this project's local metadata. Don't reassign anything.
```

## Find and use tools

```text
Find the documentation search tool in Tool Bridge and use it to answer this question.
```

```text
Use Tool Bridge to inspect the deployment status. Do not make changes.
```

The skill checks the installed CLI and current gateway at runtime. Workspace, project and collaboration features require compatible versions of the CLI, gateway and participating device. Check `tb discover --help`, `tb task open --help` or `tb task grep --help` when support is uncertain.

For tools, the normal path is one call for a known read-only capability, or `search --schemas --json` followed by a call for an unknown read-only capability. Broad exploration uses compact search results. Device delivery, Context and Store files, management, and failure recovery each have an on-demand reference. Feedback is consulted when it helps resolve a problem; votes and submissions require authorization.

## Remote projects and agent reviews

Try these requests with the appropriate identity and permission.

```text
Find the bridge project on my Mac and show what I can access. Do not change permissions.
```

```text
Delegate a verified review of device://mac/projects/bridge to agent://reviewer. Report the task ID.
```

```text
In my claimed review, find calculatePrice under src. Follow the search results across pages and show the relevant lines. Leave the report in draft.
```

[Pairing and project access](skills/tool-bridge/references/projects.md) are separate approvals. [Delegation](skills/tool-bridge/references/collaboration.md) transfers no credentials or project permissions. Work in a claiming terminal, a new Codex CLI or Pi review, or the browser window that claimed the task. The review tools are read-only. A changed version stops reads and delivery.

## Other examples

```text
Run the device's maintenance command when it is reachable, queueing it if offline. Report the operation ID without waiting.
```

```text
Download the file identified by this store:// URI to a new local file.
```

```text
Update this gateway setting and verify that the saved revision is actually applied.
```

## License

MIT
