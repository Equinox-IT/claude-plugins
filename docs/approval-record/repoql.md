# Approval record - repoql

| | |
|---|---|
| Plugin | `repoql@equinox` |
| Upstream | https://github.com/RepoQL/RepoQL (plugin in `plugins/repoql`) |
| Reviewed commit | `2c5fa93325c82b7fee02b09cdc009e7190001de7` |
| Upstream version at review | 1.7.21 |
| Licence | MIT (Clanker Gear Limited) |
| Reviewed | 10 December 2026 |
| Accountable owner | jeremy.white@equinox.co.nz - reviews the upstream diff before every pin bump (gate 06) |
| Outcome | **DRAFT - pending reviewer sign-off.** Findings below are from a read of the plugin tree; gate 06 owner is named, gate 07 still needs a pilot |

## Capability surface

| Surface | Present | Detail |
|---|---|---|
| Hooks | yes, 5 event types | `SessionStart`, `PreToolUse` (Write/Edit, Bash), `PostToolUse` (Read, Write/Edit, Bash, RepoQL MCP calls), `SubagentStart`. Shell scripts under `scripts/`, in `.sh`, `.ps1` and `.cmd` forms. |
| MCP servers | 1 | `repoql` runs `scripts/rql-mcp`, which execs the **separate `rql` binary** (`rql mcp`). |
| Subagents | 2 | `dora-the-codebase-explorer`, `researcher` (model `opus`). |
| Skills | 16 | Including `research`, `plan`, `skill-builder`, `troubleshooting-repoql`. |
| `allowed-tools` | 1 | `monitoring-repoql`: `Bash(rql monitor:*)`. |
| Network in plugin scripts | none executed | The only URLs are install instructions printed to the user and agent. No `curl`, `wget`, `fetch` or `Invoke-WebRequest` is run by any script. |
| Writes outside project | not found in scripts | The runtime state lives in `.repoql/` in the project, written by `rql`, not by the plugin. |

## Findings

**Clear - the plugin does not download anything.** Earlier versions (1.7.1) had a
`bootstrap-rql.sh` that fetched the binary at session start. At the reviewed
commit it is gone. When `rql` is missing, the hooks and the MCP launcher say how
to install it and tell the agent to ask the user first.

**Clear - hooks are small and fail open.** The hooks call `rql` for concept
hints and worktree tracking, trap errors and exit 0. No `eval`, `base64` or
`child_process` in `scripts/`.

**Watch - the real capability is the `rql` binary, which this pin does not cover.**
The plugin is a thin wrapper. Everything it does is done by `rql`, installed by
`curl ... | bash` or `irm ... | iex` from `downloads.repoql.ai`, unsigned
(not Authenticode-signed; checked against a `checksums.txt` from the same
server), and it updates itself. Pinning the plugin SHA does not pin the binary.
Review the binary separately and decide how it is deployed.

**Watch - cloud sign-in changes egress.** Signed out, `rql` indexes and embeds
locally. Signed in (`rql account login` or `REPOQL_API_KEY`), telemetry is on by
default and includes tool parameter values, and with paid cloud access
embeddings are sent to `api.repoql.ai`. That would carry indexed client code off
the machine.

**Watch - hooks run on every session and most tool calls.** Read the
`PostToolUse` Bash and Write matchers as a standing observer of everything the
agent does in the session, even though they only talk to the local host.

**Watch - provenance.** One substantive maintainer (150 of 151 commits), a
company-owned repo, no releases or tags, no `SECURITY.md`, first commit
December 2026. The marketplace and plugin manifest changed owner from an
individual (`Stuart Wilson`) to `Clanker Gear Limited` between 1.7.1 and 1.7.21.

**Watch - upstream CI.** Workflows use `actions/*@v4` (tag, not SHA). No
`pull_request_target` found.

**Minor.** `hooks.json` lists a module `./display/register.tsx` that is not in
the tree.

## Conditions of approval (proposed)

1. Pinned by `sha`. A pin bump needs a diff review of the range.
2. The `rql` binary is installed by the user or by managed deployment, never
   silently by the agent.
3. No one signs in to RepoQL cloud on a machine holding client code unless
   agreed. If anyone does, `telemetry.enabled false --scope user` is set.
4. Not enabled for sessions that hold client material until gate 05 is
   settled with the owner.

## Re-review triggers

Any pin bump; any change to hooks, MCP servers or agents; a change of
maintainer, owner or licence; first published release (switch to release
tracking); a change to the installer or checksum process.
