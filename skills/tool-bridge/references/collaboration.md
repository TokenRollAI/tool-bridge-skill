# Agent tasks and verified project reviews

Use this flow for explicit Tool Bridge tasks. For an agent already running under Herdr that needs shared resources, use the [current workspace](workspace.md). Watching, sending, claiming, starting a host and submitting a report are separate actions. Never infer permission for a model turn or an external message from a task's contents.

## Send or track a task

Use `tb agent ls --name reviewer --json` to check the registered recipient. Only a registered agent can receive tasks. A legacy key alias alone may work for sharing. Use `agent://reviewer` for an inbox that can receive work offline, or a listed `session://reviewer/<uuid>` for one active window. Sending requires `read,call` on `system/agent/reviewer`.

```sh
tb delegate agent://reviewer 'Check the pricing logic' --project device://mac/projects/bridge --json
tb task ls --box sent --json
tb task get '<task-id>' --json
```

- For verified work, prefer the exact device URI when known. A unique project name also works. The device must be online. Sender and recipient each need `read,call` on the project path and their own [directory grant](projects.md#share-one-directory). Delegation transfers no access.
- For a plain instruction omit `--project`. A manually described `--reference <uri>` requires `--revision <value>` and excludes both `--project` and `--inputs`. Keep credentials and sensitive files out of tasks and reports.
- Save the task ID and `requestId`. If the receipt is lost, check sent tasks by request ID. Recovery uses the original login, exact target, instruction, project or reference choice, identical ordered inputs and `--request-id <original-uuid>`. Do not generate a new ID to recover the same request. A sender can cancel a pending task with `tb task cancel <id>`.

## Hand off versioned material

For an authorized handoff, use [versioned Context references](data-and-files.md#update-a-bound-context-entry). Pass one reference or an ordered array of 1–8 to `tb delegate` via `--inputs <file>` or `--inputs -` on stdin. Inputs can accompany `--project`. Each URI and source must be unique within the group. Share only intended metadata. Each participant needs their own binding and access to open the same version.

The recipient verifies each original reference with `tb workspace open - --json`. If it fails, disclose which evidence is unavailable. Do not substitute the latest text. The claiming session can attach references to its report with `tb task complete <id> --report-file <file> --artifacts -`. Only completion supports artifacts. Verify the receipt and evidence separately.

## Track an outcome

Use `tb work ls --json` for the sender's private goals, unavailable items and current revision. After the user requests a change, group sent tasks with `tb work track 'Release check' <task-id> --if-revision <n>`. Add `--follow-at <iso-time>` only when requested. Read the task report and verify its evidence before recording a user decision with `tb work review <task-id> accepted --if-revision <n>`.

Use `changes` for a completed report needing work, `checked` for another terminal state and `open` to clear a decision. Use the current revision even when zero. Refresh before each mutation and on conflicts. Untracking does not cancel tasks. Do not erase inaccessible references to make a report look complete. See [progress checks](progress.md) for combining sources.

## Watch or claim

Register once if requested with `tb agent register reviewer` under the receiving login. This needs `register` on `system/agent/reviewer`. Inspect pending IDs without starting a host or a model turn using `tb agent watch reviewer --once --json`. For ongoing notifications, choose one mode.

| Mode | Behavior |
|---|---|
| `tb agent watch reviewer --json` | Emits lines with `type`, `ids` and `more`. If `more` is true, page through `tb task ls --json` using its `cursor`. |
| `tb agent watch reviewer --pi` | Opens a local Pi window and leaves a hint for its next turn. Its tools still address the local machine. |
| `tb agent watch reviewer --codex <thread-uuid>` | Queues a fixed hint in the specified existing Codex thread. An active thread may consume model credits. Use only when the user has authorized that delivery. |

Host hints cover one ID per batch and may recur after restart. Check `tb task get <id> --json` for the sender, scope, target and current state. Watching never opens or renews a receiving session and never claims work.

Choose the receiving window before claiming. If one is already open, reuse its private session. For a new terminal window create a fresh proof outside all shared projects.

```sh
window_dir="$(mktemp -d)" &&
  export TB_AGENT_SESSION_FILE="$window_dir/window.json" &&
  tb agent open reviewer
```

Keep the directory private (0700) and proof file private (0600). Use the same shell or explicit `--session-file` for subsequent calls. Never read the file into a prompt, pass its contents in arguments or copy it between windows. Supply the same file to `watch` to include window-specific tasks. Browser claims stay in that browser window.

When authorized, use `tb task claim <id> --json`. Only the claiming session can review, complete or decline. Renew with `tb agent heartbeat` before the one-hour expiry. The task has its own 24-hour deadline. Close with `tb agent close` after all claims have been resolved.

## Review a verified project

Use `tb task check <id> --json` to verify the claimed project if needed. Prefer the current window's tools for an existing review. In a terminal, these commands bind directly to the task.

```sh
tb task ls-files '<id>' src --offset 0 --limit 60 --json
tb task grep '<id>' 'calculatePrice' src --literal --glob '*.ts' --offset 0 --limit 40 --json
tb task read '<id>' src/price.ts --json
```

- Narrow large searches by directory or glob. For paged listings and searches start at offset 0. Follow the returned `nextOffset` with the same task, path, filters and limit. Stop when the evidence suffices. Maximum limits are 500 entries or 200 matches. On `truncated: true` without a continuation, narrow the scope or read the matched file and disclose unresolved gaps. Never assume the first page covers the project.
- Check `tb task ls-files --help` or `tb task grep --help` if pagination support is unknown. Older versions may support only scoped reads. If a newer client reaches an incompatible gateway or device, report the mismatch and stop. Do not apply these flags to the live project or substitute a different binding.
- To open a new interactive review, launch Pi with `tb task open <id>` or Codex CLI with `tb task open <id> --codex`. Neither automatically sends the instruction to the model. Adding `--check` validates Pi startup or the effective Codex configuration without a model turn. The Codex check alone does not prove a file was read.
- In Pi and Codex, use only the bound `ls`, `read` and `grep` with relative paths. Neither review adapter grants edits or shell access.
- For host `ls` and `grep`, start at `offset=0`. If the tool prints `Continue with offset=123`, repeat the same query with `offset=123`. Follow the printed hint exactly. The host may shorten a page, so never compute an offset or guess a JSON `nextOffset`.
- Only host `read` accepts line ranges. Its first line is `offset=1`. The terminal command `tb task read` takes a file path and returns the visible file without `--offset` or `--limit`.
- Codex requires a matching saved `tb login` profile. It starts `tb task mcp <id>` over stdio for this launch. Stay on `tb_review` even if unrelated tools are also present. Sending a reminder to an existing Codex thread does not attach these tools.

## Deliver or stop

The device verifies the visible text revision at creation, claim, read and delivery. Only visible UTF-8 files up to 256 KiB each are covered. Ignored paths, hidden files, protected names, links and binaries are excluded. If verification exceeds a scan budget, propose a narrower shared directory for approval. Changing the page size cannot reduce verification scope. A verified revision neither freezes a Git commit nor proves that tests ran. State the actual coverage and any omitted checks.

On version or grant conflict stop using earlier results. Recheck task state. Never bypass a conflict by opening the live share, moving to another window or reporting an old review as current. Preserve the draft. For temporary disconnection retry a read after reconnection. If a new revision is needed, the sender can cancel pending work or the claimant can decline with a reason before a new assignment. Obtain authorization before declining or sending a new task.

Return to the original terminal after exiting Pi or Codex. Submit an authorized report with `tb task complete <id> --report-file <file>` or decline with `tb task decline <id> '<reason>'`. Check the returned state and report. On an unknown outcome inspect the task before any repeat. For `needs_review`, reconcile work already performed before considering reassignment.
