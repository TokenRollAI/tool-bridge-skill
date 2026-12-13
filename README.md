# Tool Bridge Agent Skill

Give a coding agent access to the tools, context, files, devices and agent tasks exposed by a [Tool Bridge](https://github.com/TokenRollAI/tool-bridge) gateway. The skill uses live contracts and the `tb` CLI to complete everyday calls, offline device work, and requested administration. Its short entrypoint loads detailed guidance only for the task at hand.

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

## Connect a gateway

Install the Tool Bridge CLI with Node.js 22 or newer, then configure a gateway profile:

```sh
npm install -g @tool-bridge/cli
tb login --base-url https://gateway.example.com
tb whoami --json
```

For automation, inject `TB_BASE_URL` and a least-privileged `TB_SK` through the agent environment. Do not commit either value or paste the key into prompts.

Once installed and connected, ask the agent naturally, for example:

```text
Find the documentation search tool in Tool Bridge and use it to answer this question.
```

```text
Use Tool Bridge to inspect the deployment status. Do not make changes.
```

The skill checks the installed CLI and current gateway at runtime. Project and collaboration features require compatible versions of the CLI, gateway and participating device. Check `tb discover --help`, `tb task open --help` or `tb task grep --help` when support is uncertain.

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
