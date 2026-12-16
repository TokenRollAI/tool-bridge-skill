# Device projects

For live reads in an existing window use the [current workspace](workspace.md) when bound. Device registration and each recipient's directory grant are separate. For a delegated review, stay inside the [claiming window](collaboration.md#review-a-verified-project).

## Work on an existing project

Use the chosen project's exact address or its unique online name. `tb project info` checks the caller's actual grant without launching a model.

```sh
tb discover bridge --project --exact --json
tb project info device://mac/projects/bridge --json
```

Check the device, project, expiry, `editable` and `commands`. Access requires gateway `read,call` and a device grant for the caller key. Resolve [ambiguous or partial matches](cli-reference.md#resolve-a-resource) before choosing a device.

Only when the user wants a dedicated Pi project session, use `tb project open device://mac/projects/bridge`. When unique, `bridge` and `context://bridge` also work. Add `--check` for an offline Pi startup and binding check without a model turn. Pi needs the npm CLI's bundled extension and a local `pi` executable.

For a single live read in a terminal, inspect the project command with `tb help device/mac/projects/bridge/read --json` and use its advertised contract with the current `binding` from project info. Never use this shortcut for a review task.

Inside Pi, verify the target in the status bar and use project-relative paths with `ls`, `read` and `grep`. Read before editing an existing file. If its version changed, reread and reconcile. Use only an authorized command exactly as listed. On disconnect, denial or binding changes, stop and recheck the remote target. Local files, shell escapes and other grants cannot stand in for this project.

## Pair only when requested

On the device, verify the intended HTTPS gateway origin and device ID. HTTP is limited to loopback. For a new registration, keep this foreground command running while the administrator approves the code.

```sh
tb connect '<gateway-origin>' --device-id mac --pair
```

Pairing lasts until revoked by default. For a temporary connection add `--ttl 7200` at registration, with a range of 60–86400 seconds. Reuse an existing pairing with `tb connect --device-id mac`. When multiple gateways are possible, specify the intended origin. Never copy pairing files between identities.

On the administrator side with `system/sk` admin permission, use the public short code shown on the device. Check the origin, ID, code and duration before approving. The code expires in five minutes.

```sh
tb device inspect '<code>' --json
tb device approve '<code>'
```

If the receipt is lost, inspect the same request. Do not create another registration on an uncertain outcome. Check for `connected mac -> device/mac` on the device. Default pairing exposes no files or shell. For Tailscale, `tb project doctor --json` compares local status and DNS with the gateway address. Verify actual connectivity separately.

## Approve device commands or files

Only request capabilities the user explicitly authorized. Check `tb connect --help` for support on the installed version. With a compatible gateway and CLI, add `--fs /srv/app --fs-readonly` for a read-only directory, or `--allow <command-name>` for a program whose arguments the caller controls. File mounts never restrict shell commands. Avoid sharing the Tool Bridge config directory or filesystem root.

A wildcard shell on a root process gives callers with read and call access full machine control. Never infer that permission from a request to pair or share a project. Verify the device-reported user, every command, all directory paths, write access, lifetime and who can call those nodes. For authorized noninteractive approval, use `--yes --request-id <id>` with the exact ID from the inspected request. Never approve an unexpected or changed grant.

To restore access, repeat the original permission options without `--pair` or `--ttl`. Without permission options the device connects with no shares. Project sharing requires a separate ordinary pairing. Only a non-root Linux user can install the built-in daemon.

## Share one directory

Before serving projects, run `tb share list --device-id mac --json` on the device. **`tb connect --projects` serves all active projects approved for that gateway and device.** Check the origin, device ID, directories, recipients, operations and durations against the intended scope. If another active share would expose unintended files, resolve that scope before connecting. Do not revoke unrelated shares automatically.

Reuse an unchanged active grant without requesting approval again. A first grant, new recipient or broader access needs authorization. A replacement specifies the entire scope, so omitted options can remove existing permissions. Use `--yes` only for the exact authorized grant.

```sh
tb share ./my-repo --device-id mac --name bridge --to agent://reviewer
tb connect --device-id mac --projects
```

- Resolving an agent name requires a personal login on the same gateway. Verify the public recipient key UUID. If needed, specify that UUID directly as `--to`. Never supply the secret, agent ID or session ID. Each recipient also needs gateway access to the project path.
- Default access is read-only until revoked. Reopen the project after changing a grant. A share's `--ttl` is separate from the pairing lifetime. Grant `--edit`, `--git-diff` or `--node-test` only when requested. Git output can expose paths beyond the file filter. The presets are exactly `git diff --stat` and `node --test`. Tests execute project code with the OS user's privileges.
- Stop the initial empty connection before reconnecting. A new project name needs reconnection. Avoid competing connections or exposing general FS and shell on this identity. For separate command profiles or general mounts see [Management](management.md#connect-a-local-device).
- To revoke only this recipient use `tb share revoke bridge --device-id mac --to '<original-key-uuid>'` on the device. Use the recorded key ID even if the alias now resolves differently.
