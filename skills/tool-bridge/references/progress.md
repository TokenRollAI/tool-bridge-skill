# Review progress and manage follow-up

Start with the decision the user needs. Distinguish local observations, account tasks, private decisions and repository evidence. Use the smallest authorized set. A progress check does not authorize installing hooks, sending a message, claiming work or starting a model.

## Read the current state

| Question | Entry point |
|---|---|
| What needs attention here? | `tb workspace brief --json` in a declared workspace. Use `--counts-only` for a compact, less identifying view. |
| What did each source actually report? | `tb workspace facts --json` returns snapshots with observation times and coverage. The default source is local hook activity for the manifest label. |
| Which windows are waiting or quiet? | Use the history queries below when authorized. For a snapshot without history use `tb activity report <label> --json`. |
| What did I delegate or mark for follow-up? | Add `--tasks` for both boxes or `--work` for personal tracking to facts or brief. Both span the current login across workspaces. |
| What happened in this checkout? | Add `--journal` for previously confirmed local references. For fresh GitHub metadata use the repository flow below. |

`brief` and default `facts` do not upload observations. Check the manifest and actual collector label if a source is empty. A local label can span directories on this machine. It cannot see another machine's sessions automatically. Do not double-count account tasks across machines or boxes. Only the explicit Git sources of `facts` can be used without a manifest.

If the running workspace server advertises `facts`, use its configured sources. The caller can request counts only. A host starting `tb workspace mcp --facts` may preselect `--tasks`, `--work` or `--journal`. Do not widen the host scope to answer a question.

## Look for blockers

Substitute the actual activity label and restrict to the authorized project alias. Omit `--project` only for a label-wide view. When available, MCP `activity_sessions` and `activity_history` use the host's fixed label.

```sh
tb activity history coding --project api --since 24h --counts-only --json
tb activity sessions coding --project api --state waiting --json
tb activity sessions coding --project api --state running --older-than 30m --json
```

For “yesterday”, use the user's timezone from local midnight until the next midnight, excluding the endpoint. `--since 24h` is a rolling window. If authorized to inspect metadata, page through a window covering that date, filter history rows by `updatedAt` and check coverage. Counts-only output lacks the timestamps to do that. If only totals are allowed, report the actual window. Check delivery timestamps separately when attributing outcomes.

Keep the latter two queries independent of the daily window. A session can have been waiting for days. Use the observed waiting span when available. Only a **running** observation older than the threshold is stale. Silence can mean a long tool call, disconnection or missed hook. A tool failure, idle state or Stop event alone proves neither a blocker nor delivery.

Use the full session hash with `tb activity history coding --project api --session '<hash>' --json` to verify relevant events. Keep filters stable across pages and disclose retention or paging gaps. Add `--context` only for explicit permission to inspect existing excerpts for that session. Do not scan private transcripts. Check the original window or task receipt before suggesting a follow-up. Never automatically reassign work based on a timer.

## Check coverage before reporting

- Inspect `observedAt`, each source's `coverage`, errors and truncation. A failed source is unknown. An empty working source covers only its scope. A snapshot with `history: false` cannot reconstruct the interval between observations.
- For `--tasks`, check both boxes and remaining pages. Use `--pages` only with `--tasks`. For `--work`, report unavailable items and use `tb work ls --attention --json` for detail. Verify a report with `tb task get <id> --json` before a decision. See [private follow-up](collaboration.md#track-an-outcome).
- For authorized topic metadata, `tb workspace facts --topic <path> --json` starts at the current tail by default. Continue with `--after <cursor>`. A gap or full page limits coverage. Counts-only output omits cursors.
- Group work by verified deliverable. Correlate by task ID, PR and revision when available. Distinguish delivered, accepted, merged, deployed and verified. State the next decision, useful evidence and missing coverage. Keep private details out of shared briefs.

## Discover repository work

From a trusted checkout, verify the intended github.com origin, account, time window and permitted sources. `tb workspace facts --github owner/repo --days 7 --json` reads PR metadata through `gh`. Only add `--codex` or `--agy` when permitted to inspect that local session index. A nearby timestamp or matching title alone does not establish authorship or task ownership.

`tb work discover --github owner/repo --days 7 --json` previews candidate PR references without saving. Inspect the coverage and evidence. If partial, narrow the window. For a user-confirmed PR, repeat the same source and window choices with `tb work remember 42 --github owner/repo --days 7 --approve '<approval>' --json`. Recheck on change. `tb work journal --json` reads the local checkout's saved references offline. Remembering does not publish, alter the PR or track a gateway task.

## Start a manager

When asked to create a manager, `tb workspace init manager` creates a new directory with a Skill, roles and examples offline. Review generated files and the executable before running them. From the new root `node scripts/brief.mjs --demo` uses fictional data. `node scripts/brief.mjs --tb /absolute/path/to/tb --only-alerts` reads real local counts. Exit 1 means an error, 2 indicates alerts such as stale activity, and waiting alone can print a warning and exit 0. Inspect output as well as exit status.

The template does not enable a scheduler, install [host hooks](harness.md), start workers or grant access. For requested recurring checks, run an inspected private copy outside the monitored checkout with a trusted absolute CLI path. Verify an actual run and the delivery channel separately.
