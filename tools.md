# Keep tool reference

This technical reference is for MCP agents and client integrators.

Keep 0.2.0 uses contract `1.1`, admin contract `admin/v2`, schema 8, and twenty-nine tools.
Contract `1.1` adds [`edit_document`](#change-part-of-a-document) with its `edit_failed` error, the `license` object of `describe`, and two audit options.
Keep 0.2.0 also delivers an [agent skill](#agent-skill) and accepts the protocol version `2026-07-28` over HTTP.
Keep 0.1.0 uses contract `1.0`, schema 7, and twenty-eight tools. Contract `1.0` is the first stable contract; see [contract stability](#contract-stability).
Keep 0.1.0-alpha.8 uses contract `1.0-draft.k5.6`. Contract `1.0` changes no tool and no argument from it.
It includes [scoped access](#access-administration), [record links](#record-links), [arrays of objects in collection schemas](#arrays-of-objects-in-collection-schemas), and [element queries and totals](#element-queries-and-totals).
Alpha.7 uses `1.0-draft.k5.5`, schema 7, and twenty-eight tools; it declares arrays of objects but cannot select or total single elements.
Principal and credential provisioning runs through the offline CLI or the [dedicated admin endpoint](#dedicated-admin-endpoint), not the document tool surface.
Alpha.6 uses `1.0-draft.k5.4`, schema 7, and thirty-one tools, with provisioning as MCP tools.
Alpha.5 uses `1.0-draft.k5.3`, schema 7, and twenty-nine tools.

## Setup

Before an update, stop Keep.
Back up its complete store directory before you proceed.
Keep 0.2.0 atomically upgrades schema 5, 6, or 7 to schema 8 and preserves content, IDs, history, and retry records.
A schema 5 upgrade creates Default with the previous space ID. A schema 6 upgrade preserves workspace IDs and collection assignments.
The upgrade is one way. Keep 0.1.0 and earlier cannot open schema 8.

To roll back, stop Keep.
Restore the backup that you created before the upgrade.
Then use the previous executable. That executable alone cannot reverse the upgrade.

Run one Keep server on your computer.
Connect all agents and sessions to it over HTTP.
They share the same document store.

For a persistent Docker service, use the [installation guide](https://glidermcp.com/docs/keep/installation).
The steps below install the executable through npm or a native archive.

Requires Node.js 24 or later for npm.
Supported systems are Linux x64 with glibc, macOS Apple Silicon, and Windows x64.
Linux 0.1.0-alpha.3 and later require glibc 2.39 or later, such as Ubuntu 24.04.
Enable npm optional dependencies.
Windows 0.1.0-alpha.2 and later include the required Microsoft Visual C++ runtime.

Installation and token commands:

```sh
npm install --global @glidermcp/keep
keep --generate-token
```

The default `latest` tag selects the stable release.
Save the generated owner token securely. Use it for the server and clients that need full access, including after a restart.
For restricted clients, [give each agent its own access](#give-each-agent-its-own-access).
Replace `<token>` below with that value.

Start the server on macOS or Linux:

```sh
KEEP_HTTP_TOKEN="<token>" keep --transport http
```

Or in Windows PowerShell:

```powershell
$env:KEEP_HTTP_TOKEN = "<token>"
keep --transport http
```

Leave this process active while clients use it.
Each client connects to `http://127.0.0.1:7340/mcp` with the header `Authorization: Bearer <token>`.
The token grants full access to the shared store.

For clients that accept `mcpServers` JSON with `url` and `headers`:

```json
{
  "mcpServers": {
    "keep": {
      "url": "http://127.0.0.1:7340/mcp",
      "headers": {
        "Authorization": "Bearer <token>"
      }
    }
  }
}
```

Use the client's secret storage for the token when available.
The address is local to this computer.
Stdio is also available: configure a client to start `keep` without arguments.

### HTTP address, port, and proxy

Select another local port with `keep --transport http --port 8080`.
Connect clients to `http://127.0.0.1:8080/mcp`. The default port is 7340; `--port 0` selects an available port.
Keep reports the actual port on stderr after startup.

An HTTPS proxy uses `--public-url https://keep.example.com/mcp` and forwards the client's Bearer header.
The URL must use HTTPS and the exact `/mcp` path, without credentials, queries, fragments, or wildcard hosts.
Keep accepts that public Host authority or the exact local authority. It rejects every browser Origin header.
Keep has local principals and credentials. It provides no hosted account service.

`--bind-address` requires Keep 0.1.0-alpha.3 or later.
Keep defaults to `127.0.0.1`. Select another listener address and port with:

```sh
keep --transport http --bind-address 0.0.0.0 --port 8080
```

Set `KEEP_HTTP_TOKEN` before startup, as shown above.
The address must be a literal IPv4 or IPv6 value, without brackets, a port, or a zone identifier.
The option requires explicit HTTP transport. Stdio, token generation, and offline file commands reject it.

The listener address does not allow arbitrary Host headers.
A concrete address accepts its exact IP and actual bound port as the local authority.
`0.0.0.0` accepts `127.0.0.1:<bound port>`; `::` accepts `[::1]:<bound port>`.
IPv6 authorities use brackets. A local Host can omit its port only when the actual port is 80.
The configured HTTPS public authority remains accepted; its Host can omit port 443.

The [Docker guide](https://github.com/glidermcp/keep/tree/main/docker) supplies the image, Compose files, and backup procedure.
For the custom port above, Docker's `-p 127.0.0.1:8080:8080` mapping preserves the expected Host authority.
The host client uses `http://127.0.0.1:8080/mcp`.
A different host port requires a proxy that preserves the configured HTTPS authority or rewrites Host to the accepted local authority.
A proxy in another container can use the container network with the same Host rules.
Keep serves plain HTTP. Restrict network access and use an external HTTPS proxy for remote clients.
The token remains required for every listener address.

### Protocol versions and request limits

Keep accepts the MCP protocol versions `2025-06-18`, `2025-11-25`, and `2026-07-28` over HTTP. Keep 0.1.0 accepts only the first two.

Keep runs at most 8 requests and 8 tool jobs at one time, and it accepts at most 128 connections.
An authorized request above the limit waits in a queue, in arrival order. At most 64 requests wait, for 5 seconds each.
A waiting request gets 503 with `Retry-After: 1` when its wait expires or when Keep stops. A full queue gives the same answer at once.
Such a request changed nothing. Keep closes a connection above the connection limit without a response.
Credential checks have their own queues with the same limits, and a full or expired one also gives 503.
On stdio, a call above 8 jobs waits under the same limits. It then fails with the retryable error `store_unavailable`.
Keep 0.1.0 has no queue: it refuses a request above the limit at once, and it accepts at most 32 connections.

### Protocol version 2026-07-28

This version has no initialization. A client can call `server/discover` to read the supported versions, the capabilities, and the instructions.
The tools, their results, and the access rules are the same as in the older versions.
Each request repeats its own data in `params._meta` and in HTTP headers:

| Item | Value |
| --- | --- |
| `params._meta["io.modelcontextprotocol/protocolVersion"]` | `2026-07-28` |
| `params._meta["io.modelcontextprotocol/clientCapabilities"]` | An object; it can be empty |
| `MCP-Protocol-Version` header | The same version as in `_meta` |
| `Mcp-Method` header | The JSON-RPC method |
| `Mcp-Name` header | The tool name for `tools/call`, or the URI for `resources/read` |

A proxy in front of Keep must pass these headers without changes. Keep does not compare `Mcp-Method` and `Mcp-Name` with the body in the older versions.
Do not base proxy rules on these two headers unless the version is `2026-07-28`.
Keep refuses a request that breaks these rules before it runs a tool. The answer is a JSON-RPC error with a fixed message:

| HTTP status | Code | Cause |
| --- | --- | --- |
| 400 | -32020 | A header is missing or does not match the body |
| 400 | -32022 | Keep does not support the version; `data` contains `supported` and `requested` |
| 400 | -32602 | `_meta` is missing or incomplete |
| 404 | -32601 | Keep does not have the method |

Keep also uses `-32022` for an unsupported version in a request of an older client.
Other refusals have a plain text body, as in the older versions. This includes a malformed or repeated `MCP-Protocol-Version` header.
A missing resource gives the code `-32602` in this version and `-32002` in the older versions.

### Native executable

Download the archive for your system and `SHA256SUMS` from [GitHub Releases](https://github.com/glidermcp/keep/releases).
Verify its SHA-256 checksum.
Extract the archive.
Put `keep` or `keep.exe` on `PATH`.
Then follow the HTTP setup above.
The native executable runs without Node.js.


## Agent skill

Keep 0.2.0 and later deliver the `keep-knowledge` skill through the MCP skills extension (`io.modelcontextprotocol/skills`).
The skill tells an agent how to find, save, and update knowledge in Keep. It always matches the server version, and the user installs nothing.
`skills/list` and `skills/get` return its address, `skill://keep-knowledge/SKILL.md`, with the size and SHA-256 digest of each file. `resources/read` returns a file.
`resources/list` does not contain these files; it lists the collection templates only.

Every valid credential can read the skill, on stdio and on the document endpoint. The admin endpoint does not deliver it.
A client without this extension ignores the skill. Claude Code reads it over HTTP only with protocol version `2026-07-28`, and does not load skills from servers in `claude -p`.

## Workspaces

Keep 0.1.0-alpha.5 supports workspaces, protected workspace deletion, and scoped access. Version 0.1.0-alpha.3 has one Personal space.
Check `describe` and the installed schemas before using these tools or options.
Workspaces use the existing `spaceId` argument. Scoped credentials expose only workspaces permitted by current authority.

The caller selects the intended workspace through `list_spaces`. Use `isDefault` to identify the default, rather than list position.
`get_space` reads workspace metadata, its revision, and the content snapshotRevision together.
`put_space` creates or replaces metadata through a stable key, definition, ifRevision, and UUID requestId.
The definition requires title and accepts an IANA defaultTimeZone. An omitted defaultTimeZone becomes `UTC`, including on replacement.

Use `ifRevision: "absent"` to create, or the current revision to replace. Repeat the same request and requestId after an ambiguous response.

There is no collection move or default-workspace selection operation.

For authorized deletion, inspect the workspace and read `get_space` for both current revisions.
Call `delete_space` with spaceId, ifRevision, ifSnapshotRevision, and a fresh UUID requestId.
Default remains protected by identity after a title change or import; deletion returns default_space_protected.
Cascade defaults to false. Any collection, including an empty or archived collection, or retained content requires explicit `cascade: true`.
Otherwise, the request returns space_not_empty. Supply cascade only when the task authorizes deletion of all workspace content.

Deletion atomically removes the workspace, collections, documents, history, saved views, deletion records, and associated content receipts.
It removes that workspace's retrieval state and cursors. Other workspaces remain unchanged; catalog cursors require a fresh list request.
Exports and backups remain independent of deletion.
The receipt contains spaceId, a new deletion revision, disposition `deleted`, and replayed.

A metadata or content change returns revision_conflict with currentRevision and currentSnapshotRevision.
Read and inspect the workspace again before a new deletion request. Use a new requestId after reconciliation.
After an ambiguous response, repeat the original payload and requestId, including both original revision preconditions.

Workspace management receipts survive deletion and restart. Creation, replacement, and deletion retries return historical receipts and do not restore data.
A past creation receipt does not prove the workspace still exists. Content operations against the deleted workspace return not_found.
Management requests share one requestId namespace per principal; another operation under an accepted ID returns request_conflict.
A fresh creation with the deleted key and `ifRevision: "absent"` produces a new workspace ID.

`describe` accepts an optional spaceId and returns the selected spaceId and defaultSpaceId. Omission selects an accessible workspace.
Its defaultSpaceId is null when Default is inaccessible. With no accessible workspace, both IDs are null.
Hybrid budgets apply separately to each workspace: 512 documents, 4,096 chunks, and 8 MiB of searchable source text.
At most eight indexes remain resident. After eviction, `describe` or hybrid search for that workspace requests a rebuild.
Readiness can report `index_evicted`. Retry hybrid search after `describe` with the same spaceId reports ready.
Exact reads and lexical search remain available while the index rebuilds.

Follow the [backup and migration steps](#setup) before the first open, including through offline commands.
No manual collection move is required.

Offline export accepts `--space-id <uuid>`; omission exports the default workspace. Each export contains one workspace.
Single-owner exports use `inline-space-v4` (format 4) or `file-space-v4` (format 5). Import also accepts their earlier profiles.
[Organization content transfers](#source-upgrades-and-organization-transfers) omit operational receipts and authority.
Single-owner profiles preserve workspace title, time zone, timestamps, and revision, alongside documents, views, history, and data-write retry receipts.
Workspace keys, permissions, default selection, and workspace management retry receipts do not transfer.

Import adopts the source workspace as the destination default with key `default` and retains the destination owner.
Older profiles supply no workspace title or time zone; import supplies `Default` and `UTC`.
Import requires a pristine whole store. An empty workspace in an existing store is insufficient.
Creating or updating workspace metadata makes a destination ineligible, even without collections or documents.
Deleting a newly created empty workspace does not make the store pristine again.

<a id="access-administration-unreleased"></a>

## Access administration

Since contract `1.0-draft.k5.5` (alpha.7), Keep keeps five administration tools on the MCP surface: `list_principals`, `list_space_grants`, `list_credentials`, `list_audit_events`, and `put_space_grant`.
Principal and credential provisioning is not callable over MCP; it runs through the [offline CLI](#provision-identities-and-credentials-from-the-cli) as the local owner, or online through the [dedicated admin endpoint](#dedicated-admin-endpoint). Alpha.5 and alpha.6 exposed all eight as MCP tools.
Use the installed schemas before attempting this workflow. Personal stdio and the configured `KEEP_HTTP_TOKEN` retain full bootstrap-owner authority.
Scoped credentials intersect enabled identity, current workspace membership, credential workspace IDs, operation scopes, expiry, and revocation.
A credential scope alone grants no membership. A workspace owner is distinct from a store administrator.

| Authority | Required role and credential scope |
| --- | --- |
| Discovery, reads, history, search, exact queries, views, and aggregates | Workspace membership and `read` |
| Document, collection, and view writes; document deletion | `editor` or `owner`, with `write` |
| Document edits with `edit_document` | `editor` or `owner`, with `read` and `write` |
| Workspace metadata replacement, deletion, and grants | `owner`, with `manage` |
| Workspace export | Workspace membership and explicit `export` |
| Credential and audit lists, workspace creation, and import | Administrator identity with `admin` |
| Principal and credential provisioning | Local owner through the offline CLI, or an `admin` credential on the dedicated admin endpoint; not on the document MCP surface |

`reader`, `editor`, and `owner` are membership roles. Credential operations are `read`, `write`, `manage`, `export`, and `admin`.

| Membership role | Eligible operations |
| --- | --- |
| reader | `read`, `export` |
| editor | `read`, `write`, `export` |
| owner | `read`, `write`, `manage`, `export` |

Roles define eligibility. Effective operations also require the credential scope and workspace.
A scoped administrator still needs workspace membership and scope for workspace content operations.
The bootstrap owner stays enabled and administrative, with protected owner grants. Imported actor metadata grants no authority.
Documents remain private. Keep provides no anonymous or public document access.

### Give each agent its own access

Give each client on each computer its own credential. The audit then names the agent that made a change, and you can end the access of one agent alone.
Clients that share the owner token look the same in the audit. Several sessions of one client also look the same.
Your own agents need no license. This procedure works with Keep 0.1.0 and later. The two audit options need Keep 0.2.0 or later.

| Decision | Recommendation |
| --- | --- |
| Name | The client and the computer, such as `claude-code-laptop` or `codex-desktop` |
| Role and operations | `editor` with `read` and `write`. For an agent that only looks up information, `reader` with `read` |
| Workspaces | Only the workspaces that the agent uses. `write` also permits document deletion |
| Expiry | Six months or less. Keep gives no warning before a credential expires; the client then gets 401 |
| Owner token | Only for you. No agent uses it for daily work |

You do steps 1 and 2 once. For each new agent, do steps 3 to 6.
The commands below are for an installed `keep` executable. For a container, use the [Docker guide](https://github.com/glidermcp/keep/blob/main/docker/README.md#give-each-agent-its-own-access) for steps 1 and 2.

**1. Create the administrator credential.** Ask an agent that uses the owner token: “Show the ID of each Keep workspace and the ID of the Local owner identity. Change nothing.”
If no agent uses the owner token yet, connect one as [Setup](#setup) describes.
Then stop Keep: press Ctrl+C in its terminal, or stop its service. Put the two IDs into these commands. Repeat `--space-id` for each workspace that you want to share.
Add the `--data-dir` value of your server if it has one. The secret goes into a file, not to the screen.

Windows PowerShell:

```powershell
$owner = '<Local owner ID>'
$space = '<workspace ID>'
$expires = (Get-Date).ToUniversalTime().AddMonths(6).ToString('yyyy-MM-ddTHH:mm:ssZ')
$new = keep --generate-credential | ConvertFrom-Json
New-Item -ItemType Directory -Force $HOME/.keep-access | Out-Null
Set-Content -Encoding ascii $HOME/.keep-access/admin $new.secret
keep credential issue --id (New-Guid) --principal-id $owner --token-sha256 $new.tokenSha256 --space-id $space --operation admin --operation manage --expires-at $expires --request-id (New-Guid)
```

Linux:

```sh
owner='<Local owner ID>'
space='<workspace ID>'
expires=$(date -u -d '+6 months' +%Y-%m-%dT%H:%M:%SZ)
uuid() { cat /proc/sys/kernel/random/uuid; }
umask 077
mkdir -p ~/.keep-access
new=$(keep --generate-credential)
echo "$new" | sed 's/.*"secret":"\([0-9a-f]*\)".*/\1/' > ~/.keep-access/admin
digest=$(echo "$new" | sed 's/.*"tokenSha256":"\([0-9a-f]*\)".*/\1/')
keep credential issue --id "$(uuid)" --principal-id "$owner" --token-sha256 "$digest" --space-id "$space" --operation admin --operation manage --expires-at "$expires" --request-id "$(uuid)"
```

On macOS, use `uuidgen` for each ID and `date -u -v+6m` for the expiry.
The receipt contains `"disposition":"created"`. This credential cannot read documents directly. But it can create a credential that reads, changes, or deletes the content of every workspace, also one that you did not list. Protect it like the owner token.
An agent that can run commands under your account can read the file. Between uses, keep the secret in a password manager and delete the file. Before step 4, save the secret in the file again. For full separation, use a different account of the operating system.
Repeat this step after the expiry, or to add a new workspace. Name all workspaces again, and start Keep again. Then ask the administrator to revoke the old credential.

**2. Start Keep with the admin endpoint.** Add `--admin-port` to your usual start command. Keep the same `KEEP_HTTP_TOKEN` and your other options, such as `--data-dir`. For example, with the default store:

```sh
keep --transport http --port 7340 --admin-port 7341
```

The admin endpoint listens on the same address as the document endpoint. With the default address, only this computer can reach it.
If your command has `--bind-address` with another address, the network can reach the admin port too. Then block that port in the firewall. If the address is not `0.0.0.0`, use it instead of `127.0.0.1` in the URLs of steps 4 and 5.

**3. Create the secret of the agent.** Do this on the computer of the agent. Use one variable for each client.
These commands save the secret and show only its digest. The digest is not secret.

Windows PowerShell:

```powershell
$new = keep --generate-credential | ConvertFrom-Json
[Environment]::SetEnvironmentVariable('KEEP_TOKEN_CLAUDE_CODE', $new.secret, 'User')
$new.tokenSha256
```

macOS or Linux:

```sh
umask 077
mkdir -p ~/.keep-access
new=$(keep --generate-credential)
echo "$new" | sed 's/.*"secret":"\([0-9a-f]*\)".*/\1/' > ~/.keep-access/claude-code
echo 'export KEEP_TOKEN_CLAUDE_CODE="$(cat ~/.keep-access/claude-code)"' >> ~/.profile
echo "$new" | sed 's/.*"tokenSha256":"\([0-9a-f]*\)".*/\1/'
```

If your shell does not read `~/.profile`, add the `export` line to the file that it reads.
Without an installed `keep`, replace `keep --generate-credential` with `docker run --rm --network none sacrorum/keep:0.1.0-ubuntu26.04 --generate-credential`.

**4. Register the agent in a separate administrator session.** This session has the admin endpoint and no other server, so a stored document cannot influence it.
Save this file as `keep-admin.json` in a new empty directory. It holds the name of the variable, not the secret:

```json
{"mcpServers":{"keep-admin":{"type":"http","url":"http://127.0.0.1:7341/mcp","headers":{"Authorization":"Bearer ${KEEP_ADMIN_TOKEN}"}}}}
```

Start Claude Code from that directory on the computer that runs Keep. Windows PowerShell:

```powershell
$env:KEEP_ADMIN_TOKEN = Get-Content $HOME/.keep-access/admin
claude --mcp-config keep-admin.json --strict-mcp-config
```

macOS or Linux:

```sh
KEEP_ADMIN_TOKEN="$(cat ~/.keep-access/admin)" claude --mcp-config keep-admin.json --strict-mcp-config
```

Give the administrator the digest from step 3, never the secret:
“Create the agent `claude-code-laptop`. Give it the editor role in workspace `<workspace ID>`, and a credential with read and write for that workspace until `<date>`. Its tokenSha256 is `<digest>`.”
Set `KEEP_ADMIN_TOKEN` only in this window. With a permanent variable, every agent that you start later has the administrator secret in its environment.

**5. Connect the client.** Remove an earlier `keep` entry that holds the owner token, with `claude mcp remove keep --scope user` or `codex mcp remove keep`. Then add the new one. The configuration holds only the name of the variable.
Open a new terminal, or restart the client application, so that it reads the variable.

Claude Code; the single quotes are necessary:

```sh
claude mcp add --transport http --scope user keep http://127.0.0.1:7340/mcp --header 'Authorization: Bearer ${KEEP_TOKEN_CLAUDE_CODE}'
claude mcp list
```

Codex, with its own credential in `KEEP_TOKEN_CODEX`:

```sh
codex mcp add keep --url http://127.0.0.1:7340/mcp --bearer-token-env-var KEEP_TOKEN_CODEX
```

An environment variable or a file keeps the secret out of a repository, a chat, and a shared configuration. It does not hide the secret from other programs that run under your account. Thus the audit shows which credential made a change, but it does not prove which program used it.

**6. Check the audit.** Let the new agent save a document. Then ask the administrator: “What did `claude-code-laptop` change last? Name everybody by name.”

| Symptom | Cause |
| --- | --- |
| The client gets 401 | The variable is empty in this client, the digest is not registered, or the credential expired or was revoked |
| The client connects, but finds no workspace | The agent has no role in the workspace, or its credential does not name that workspace |
| `startup_locked` from a `keep credential` command | Keep still runs. Stop it first, or use the admin endpoint |
| `store_not_found` from a `keep credential` command | `--data-dir` is absent or wrong |

**Replace a secret without an interruption.** Repeat step 3 and ask the administrator for a second credential for the same agent. Restart the client, make sure that it works, and then ask the administrator to revoke the old credential.
**After a leak,** ask the administrator to revoke the credential at once and to list the changes that the agent made after the leak. The audit contains no reads.
The revocation applies to the next request without a restart: the old secret gets 401. The identity and its role can stay, because they give no access without a credential. For new access, repeat step 3, ask the administrator for a new credential for the same agent, and restart the client.

**Move from a shared owner token.** Both kinds of access work at the same time, so you can move one client after another.

1. Do steps 1 and 2. This stops Keep once, for a short time.
2. Do steps 3 to 6 for one client. Let its unfinished writes end first, because a retry with the new credential does not replay a write of the owner token.
3. When all clients have their own credential, ask the administrator for the latest changes with `authClass` `legacy_owner`. New ones show a client that still writes with the owner token. The audit contains no reads, so also examine the configuration of each client that only reads.
4. Replace the owner token and restart Keep, because every earlier client knew the old one. Keep the new token in a password manager and in the server configuration only.

### Discover and recover within granted access

`list_spaces` returns only accessible workspaces and effective permissions.
`describe` without spaceId selects an accessible workspace. Its defaultSpaceId is null when Default is inaccessible.
With no accessible workspace, describe returns general capabilities with null workspace IDs.
Tool capability readiness reports product support, not current caller permission.
Retrieval readiness reports the selected workspace state.
Keep returns `not_found` for absent or inaccessible resources. A visible workspace can return `permission_denied` for an unauthorized operation.
Do not infer resource existence from either response or automatically obtain broader credentials.

Every operation rechecks current authority against current state. A revocation through the dedicated admin endpoint applies to the live store. An offline CLI revocation applies once the server restarts, including against calls through a connection opened earlier.
To cut off an agent while the server runs, set its space grant role to null with `put_space_grant`; the agent's next call for that workspace fails. An operation already executing can finish before a change commits.
Restart preserves principals, memberships, credential digests, expiry, and revocation state.
Cursors bind to the principal, credential, authorization revision, and existing query/snapshot state.
After `cursor_expired`, repeat discovery or the original query without a cursor under current authority.
Content retries remain principal-based across credential rotation, but the current credential must still authorize the operation and workspace.
A historical receipt proves the earlier mutation; it does not restore content or prove current access or state.

### Administration arguments

Every `put_space_grant` mutation requires a UUID requestId and ifRevision. Use `absent` for creation and the current revision for replacement.
Read `list_space_grants` for the current revision before a change. CLI provisioning follows the same requestId and ifRevision discipline.

| Tool | Additional required arguments | Optional arguments |
| --- | --- | --- |
| put_space_grant | spaceId, principalId, role | None |
| list_principals | None | limit, cursor |
| list_space_grants | spaceId | limit, cursor |
| list_credentials | None | principalId, limit, cursor |
| list_audit_events | None | principalId, order, limit, cursor |

A grant role is `reader`, `editor`, `owner`, or null. Null revokes membership and retains its revision.
Grant administration requires owner membership and manage scope; `put_space_grant` delegates a workspace share on the owner's behalf, so confirm it with the owner first.
The list tools require store administration. An agent that calls a removed provisioning tool receives an explicit error naming the replacement CLI command.
Lists accept limit 1–50, default 20, and return items, nextCursor, snapshotRevision, and exact coverage.
Credential lists exclude secrets and digests. Audit pages retain the first page's upper bound.
In Keep 0.2.0 and later, `list_audit_events` accepts two options. `principalId` selects the events that one identity made. `order` is `oldest` (default) or `newest`; use `newest` for recent changes.
A cursor continues only the same `principalId` and `order`.
Mutation receipts contain target IDs, revision, disposition, and replayed.

After a revision conflict, read current metadata and reconcile before a new request with a new requestId.
After an ambiguous response, retain the original payload and requestId.
An administration retry can return a historical receipt after later changes; inspect current metadata before relying on its state.
Current authorization still applies. A denied retry does not justify broader credentials or a fresh mutation.

### Provision identities and credentials from the CLI

Principal and credential provisioning is a control-plane action and is not callable over MCP.
Keep stores untrusted documents, and the owner's own trusted agent is prompt-injectable, so a stored document could otherwise coax that agent into minting access.
Run these subcommands offline, as the local owner, with the server stopped. Each prints the same JSON receipt the former tool returned.

```
keep principal add --id <uuid> --name <text> --kind human|agent --administrator true|false [--enabled true|false] --request-id <uuid> [--data-dir <directory>]
keep principal update --id <uuid> --name <text> --kind human|agent --administrator true|false [--enabled true|false] --if-revision <uuid> --request-id <uuid> [--data-dir <directory>]
keep credential issue --id <uuid> --principal-id <uuid> --token-sha256 <64-hex> --expires-at <rfc3339> [--space-id <uuid> ...] [--operation read|write|manage|export|admin ...] [--if-revision absent|<uuid>] [--replaces-credential-id <uuid> --if-replaces-revision <uuid>] --request-id <uuid> [--data-dir <directory>]
keep credential revoke --id <uuid> --if-revision <uuid> --request-id <uuid> [--data-dir <directory>]
```

`principal add` creates with `ifRevision: "absent"`; `principal update` replaces at the current revision, which also enables or disables an identity. `--enabled` defaults to true. The definition requires name, kind (`human` or `agent`), and administrator.

For a credential secret, the operator first runs `keep --generate-credential` locally. It prints JSON with secret and tokenSha256 to operator stdout without opening a store.
Keep this output outside chat, source control, documents, and logs. Store the secret in the client's secret storage.
The digest covers the 64 ASCII lowercase hexadecimal secret characters, without the newline. Generation neither registers a credential nor grants authority.
Pass only tokenSha256 to `keep credential issue`; never pass the raw secret. `credential issue` registers a new credential UUID, principalId, explicit spaceIds and operations, and a future expiresAt.
Space IDs permit at most 128 unique UUIDs. Operations permit at most five unique values; there is no implicit wildcard. A credential without `--space-id` reaches no workspace, and one without `--operation` permits nothing.
The client uses the secret as its Bearer token. The principal also needs current membership in each intended workspace.
A credential ID keeps its original principal and digest. A revoked ID cannot become active again.

Rotation passes `--replaces-credential-id` and the old credential's `--if-replaces-revision` with a new credential ID and `--if-revision absent`.
Insertion and revocation commit atomically. A stale rotation leaves the old credential valid.
Read `list_credentials` over MCP again after a conflict and reconcile before a fresh rotation.
Every mutation requires a UUID `--request-id`; reuse the same `--id` and `--request-id` to replay a lost response. `--generate-token` and the configured owner token keep their existing behavior; scoped rotation does not rotate that owner token.

### Dedicated admin endpoint

Alpha.7 adds an optional access-administration endpoint. Start HTTP Keep with `--admin-port <number>`; the port must differ from `--port`.
This endpoint serves only access administration and never document bodies.
In Keep 0.2.0 and later, it uses the contract `admin/v2`; earlier releases use `admin/v1`.
`admin/v2` adds `get_license_status` and the two audit options, and `put_principal` can return `license_required`.
It accepts only an admin-scoped credential with the `admin` operation. It rejects the legacy `KEEP_HTTP_TOKEN`.
A document-reading agent cannot reach it through the document endpoint.
Provisioning, rotation, and revocation on this endpoint apply to the live store without a restart.
Keep this port private. Expose it only to the operator, not through the document proxy.

### Multi-user license

This section applies to Keep 0.2.0 and later.

One person and that person's agents need no license. More people need one after one 30-day evaluation for each store.
A license for 5 covers any 5 enabled people, whatever their roles. Keep counts enabled principals with kind `human`.
Keep does not count agents, credentials, or disabled principals. The first account of a store always counts as one person.
Keep counts the people of each store separately. The `LICENSE` terms limit the total over all stores of the licensee.

The evaluation starts with the second person, or at the first start of Keep 0.2.0 in a store that already has several people. It starts once.
After it ends, Keep refuses a new person with `license_required` when no valid license covers that person.
A change adds a person when it creates or enables a human principal, or changes an enabled agent to `human`.
Existing people keep their access, and documents work as before.
The `license_required` details are `people`, `covered`, `evaluationEndsAt`, and `licenseFile`.
The refused request changed nothing, so the same requestId works after you install a license.

Install a license file, or read the status, from a terminal. Both commands also work while the server runs:

```sh
keep license install --file license.jws
keep license status
```

Add `--data-dir <directory>` for a store outside the default directory. Use `--file -` to read the license from standard input.

`install` checks the signature, the dates, and the store. Then it copies the file to `license.jws` in the store directory.
Keep uses the new license at the next check, without a restart. A file that Keep does not accept changes nothing, and the error names the reason.
You can install a license for fewer people than the store has; the status then shows `over_limit`.

Both commands print one line of JSON with the fields of `get_license_status`. `install` adds `disposition`: `created` or `replaced`.
`status` exits with 0 in every license state, also over the limit. It exits with 1 only when Keep cannot read the store.
Neither command starts the evaluation or upgrades a store.

| Error | What to do |
| --- | --- |
| invalid_license | Keep does not accept the file. `reason` has a `licenseFile` value, such as `expired` or `absent` |
| license_write_failed | Check the permissions of the store directory and the free space |
| store_not_found | Start Keep once with the selected data directory |
| store_not_ready | Start this Keep version once with the store. An older version wrote it, or Keep stopped during a write |
| store_unavailable | Repeat the command. If it fails again, check the permissions and the Keep version |

| state | Meaning |
| --- | --- |
| free | The store has one person, and no evaluation is active |
| evaluation | The evaluation is active; Keep does not limit the number of people |
| licensed | A valid license covers the people in this store |
| over_limit | A valid license covers fewer people than this store has; Keep adds no more |
| license_required | The evaluation is over, and no valid license covers the people in this store; Keep adds no more |

The status also has `message`, `evaluationEndsAt`, and these fields:

| Field | Value |
| --- | --- |
| people | Number of people in the store |
| covered | Number of people that a valid license covers; otherwise null |
| licenseFile | `absent`, `valid`, `unreadable`, or the reason why Keep does not accept the file: `malformed`, `unsupported_format`, `unknown_key`, `invalid_signature`, `invalid_claims`, `wrong_context`, `clock_error`, or `expired` |
| licenseFileMessage | What to do about the file, or null |
| licensee, licenseId, licenseEndsAt | Content of a valid license; otherwise null |

An administrator can read the same status with `get_license_status` on the [dedicated admin endpoint](#dedicated-admin-endpoint). No MCP tool installs a license.
Keep makes no network request for the license.
`describe` returns a `license` object with `state`, `evaluationEndsAt`, and `message`.

### Audit and recovery

Successful content and administration mutations append audit atomically with their state and retry receipts.
Events retain principal and credential identity or trusted authentication class, operation/resource IDs, revisions, request ID, and server time.
They exclude content, titles, excerpts, secrets, and digests. Reads, denials, and receipt replays create no new event.
`principalId` and `credentialId` name who made the change. Fields that start with `target` name what the change affected.
`list_principals` gives the name of each `principalId`. A disabled identity keeps its name there.
`authClass` is `credential` for a scoped credential, `legacy_owner` for the owner token, and `local_owner` for the CLI and personal stdio.
For one document, `document_history` is shorter: `actor` in each revision is the `principalId` of its author. After a document deletion, only the audit remains.
Audit remains for the store lifetime, including after workspace deletion or principal disable. There is no audit edit or deletion tool.
A stopped-store backup preserves authority, audit, and operational retries. Document exports omit authority and audit.
Protect backups as sensitive data; restored backups contain their historical access state.

### Source upgrades and organization transfers

Before an update, stop Keep.
Back up its complete store directory before you proceed.
Keep 0.2.0 upgrades schema 5, 6, or 7 atomically to schema 8, preserving content, identity, history, and retry records.
Keep 0.1.0 and earlier cannot open schema 8. Rollback requires the previous executable and the pre-upgrade backup.
Offline commands perform the same upgrade. Access metadata alone does not prevent a pristine import.

A workspace with other principals' operational receipts or actors that identify other local principals uses an organization content-transfer profile.
Imported foreign actors remain provenance. Profile selection is automatic for the selected workspace.
Inline format 5 uses `organization-content-v1`; file format 6 uses `organization-file-content-v1`.
They preserve content, IDs, revisions, schemas, views, links, historical actors, and tombstones.
They exclude operational retries, principals, grants, credentials, and audit. Metadata reports operationalReceipts `excluded`, retries zero, and coverage `content`.
Legacy single-owner profiles retain data-write retries and report operationalReceipts `included` and coverage `complete`.
Neither transfer is a complete store backup. Copy the complete stopped store to preserve operational retries, authority, and audit.
For MCP import, spaceId names the pristine destination workspace before import.
After apply, new calls use the adopted source ID. Retries retain the original destination ID and payload.
Import retains local authority and adds its bootstrap owner's grant for the adopted workspace.
Previous local grant rows can remain; they give no access to absent workspaces.
Existing scoped credentials retain their original space ID limits. Imported actor identities grant no authority.

## Record links

These two read tools require Keep 0.1.0-alpha.6 or later, with contract `1.0-draft.k5.4` or later, including `1.0`.
Alpha.5 has no record-link tools. Check `describe` and the installed schemas before use.

| Tool | Required arguments | Optional arguments | Result |
| --- | --- | --- | --- |
| `get_document_link` | `spaceId`, `documentId` | `revision` | `{uri, storeId, spaceId, documentId, revision}` |
| `resolve_document_link` | `uri` | None | The complete current document or specified revision, as returned by `get_document` |

The caller selects the intended document, then requests its link with `get_document_link`.
Omit `revision` for a live link that follows later edits. Supply a revision from `document_history` to pin that historical value.
The request rejects an explicit null revision. The result uses `revision: null` for a live link.
Link creation checks current read access and target existence. It changes no document, revision, retry receipt, or audit event.

The canonical forms are:

```text
keep://<storeId>/s/<spaceId>/d/<documentId>
keep://<storeId>/s/<spaceId>/d/<documentId>/r/<revisionId>
```

Each ID is a lowercase, hyphenated UUID. The URI permits exact ASCII and at most 160 bytes.
Queries, fragments, credentials, ports, percent encoding, whitespace, alternate case, and trailing slashes are invalid.
Malformed URIs return `invalid_arguments`; a URI above 160 bytes returns `limit_exceeded`.
Copy the returned URI without changes.

The recipient uses `resolve_document_link` through an existing, trusted connection to the same Keep store.
The link grants no authority. Both tools check current principal status, workspace membership, credential scopes, expiry, and revocation.
A foreign store, missing target, or inaccessible workspace returns `not_found` without confirming existence.
A caller with workspace membership but insufficient operation scope can receive `permission_denied`.
Do not obtain owner credentials merely to resolve a denied link.

Both forms can read archived documents. Deleted documents and deleted workspaces cannot resolve, including through historical links.
These addresses provide no browser page, public access, automatic connection, or network fetch.
They remain separate from the same-space relation objects in a document's `links` field.

A restart or complete stopped-store backup restoration preserves the store ID and link identity.
A workspace import retains the destination store ID, even when it preserves workspace and document IDs. Generate new links in that destination.
Alpha.5 and alpha.6 both use schema 7. This change requires no schema upgrade for an alpha.5 store.

## Arrays of objects in collection schemas

Alpha.7 lets a collection schema declare a field of type `array`. It holds an array of objects, such as the sets of one exercise.
An array field requires `elementFields`, a list of scalar fields checked in every element. The list may be empty.
An element field path is relative to one element, such as `/kg` or `/segment/kg`. It reads object members only.
Element paths cannot contain decimal tokens, and element fields cannot be arrays. Arrays are one level deep.
The array path plus the element path have at most 17 tokens. All declared fields, including element fields, count toward the 32-field limit.
Strict validation reports element violations with concrete paths, such as `/data/sets/2/kg`. More than 1,000 elements report `element_limit`.

Alpha.7 adds the declaration and validation only. Its filters, aggregates, and views do not select single elements.
On alpha.7, keep per-element records in separate documents when a query must filter or sum individual elements.
A declared aggregate measure path reads object members only; a decimal token never indexes an array.
Alpha.8 adds [element queries and totals](#element-queries-and-totals).

<a id="element-queries-and-totals-unreleased"></a>

## Element queries and totals

Keep 0.1.0-alpha.8 contract `1.0-draft.k5.6` selects and totals single array elements. It adds no tools.
Check `describe` for contract `1.0-draft.k5.6` or later, including `1.0`, and the installed schemas before you use these forms.

A filter predicate with `op: "any"` matches a document when one element of the array satisfies every inner predicate.
Use one `any` for conditions that must hold together, such as a working set at 20 kg:

```json
{"path":"/data/sets","op":"any","all":[
  {"path":"/role","op":"eq","type":"string","value":"work"},
  {"path":"/kg","op":"eq","type":"number","value":20}
]}
```

Inner paths are relative to one element and name object members only. `any` takes 1 to 16 inner predicates.
Nested `any` and `contains` are not allowed inside it. `any` works in `list_documents`, `search`, `aggregate_documents`, and saved views.
A missing, null, empty, or non-array value does not match.

`aggregate_documents` takes `elements` to total one declared array of objects:

```json
{
  "spaceId":"11111111-1111-4111-8111-111111111111",
  "collectionId":"33333333-3333-4333-8333-333333333333",
  "elements":{"path":"/data/sets","filter":{"all":[{"path":"/role","op":"eq","type":"string","value":"work"}]}},
  "measures":[
    {"key":"sets","op":"count"},
    {"key":"reps","op":"sum","elementPath":"/reps"},
    {"key":"volume","op":"sum","elementPath":"/volumeKgReps"}
  ],
  "groupBy":[{"path":"/data/exerciseKey","type":"string"},{"path":"/data/weekStart","type":"date"}]
}
```

`elements.filter` selects elements; the top-level `filter` still selects documents.
Numeric measures take `elementPath`, a declared numeric element field. `count` counts selected elements.
`groupBy` accepts one key or an array of up to three keys. A key reads a document `path` or, with `elements`, an `elementPath`.
An array `groupBy` returns each group key as an array in the same order.
The result and each group report `parentCount` and `elementCount`. `matchedCount` still counts the documents that match the filter.
Missing, null, and empty arrays add no elements. Missing and null element values never become zero.
A non-array value or an element that is not an object fails the request with the document ID and path.
Each array may expand at most 1,000 elements and one request at most 100,000. Larger requests fail without partial totals.

A saved view may store `any` predicates with its order, projection, cursor, and relative date.
Order and relative dates read document paths, not element values.
A view cannot store `elements`, `measures`, or `groupBy`. Run element totals with `aggregate_documents`.
Alpha.7 and earlier cannot import a view that uses `any`.

### Move per-row documents into an array

Keep never rewrites stored workspaces itself. Move data with ordinary conditional writes and check parity before you delete anything.
This synthetic example moves a workout `sets` collection with one document per set into one document per exercise in a session.

Before, each set is a document:

```json
{"key":"s-2026-01-05-row-2","data":{"sessionKey":"2026-01-05-a","exerciseKey":"row","weekStart":"2026-01-05",
  "setIndex":2,"role":"work","kg":20,"reps":10,"volumeKgReps":200}}
```

After, the sets of one exercise are one array:

```json
{"key":"2026-01-05-a-row","data":{"sessionKey":"2026-01-05-a","exerciseKey":"row","weekStart":"2026-01-05",
  "sets":[
    {"id":"s1","role":"warmup","kg":10,"reps":8,"volumeKgReps":80},
    {"id":"s2","role":"work","kg":20,"reps":10,"volumeKgReps":200},
    {"id":"s3","role":"work","kg":20,"reps":10,"volumeKgReps":200}
  ]}}
```

1. Pause agents that write the old collection. Stop Keep, back up its complete store directory, and start it again.
2. Create a new collection. Declare the parent fields and `/data/sets` as `type: "array"` with element fields for `id`, `role`, `kg`, `reps`, and `volumeKgReps`, including units.
   Start in descriptive mode, then switch to strict after the copy validates.
3. Read every old document with `list_documents` and its cursor. Group them by session and exercise, sort by set index, and give each set a stable `id`.
4. Write each new document with `put_document`, `ifRevision: "absent"`, and a new `requestId`. Retain each payload and `requestId` until its receipt arrives.
5. Read back each new document with `get_document` and compare it with its source sets.
6. Check parity with `aggregate_documents` on both collections. Compare old totals, filtered by `role` and grouped by exercise and week,
   with new totals using `elements` and the same grouping. Counts, `valueCount`, and every decimal string must match.
   The new `elementCount` must equal the old `matchedCount`.
7. Rewrite saved views. A set-level filter, such as `role = work AND kg >= 20`, becomes one `any` predicate.
   A view lists exercises, not sets; use `aggregate_documents` with `elements` for set counts and volumes.
8. Archive or delete the old collection only after the parity checks pass and agents use the new collection.

Existing scalar requests, documents, and views continue to work during the move.
Precompute a nested drop-set volume on its set. Element totals do not expand nested arrays, so segments cannot count a set twice.

## Document API

An MCP client starts Keep as a stdio server when it runs `keep` without arguments.
The client uses the absolute path of the installed executable and no arguments for the personal store.
The server uses `~/.glider/keep` on Linux, macOS, and Windows.
One process owns the store at a time.
Keep exposes only document tools. It rejects the removed `--root` option before it creates state.
Use no arguments for the personal store, or `--data-dir <directory>` for another document store.
Keep refuses a selected directory containing `knowledge.db` or its recovery files, including during offline export and import.
It preserves those files and supplies no conversion or automatic import.

The caller uses `describe` to get the current limits and supported tools.
Published 0.1.0-alpha.3 has one persistent Personal space. The caller obtains its ID with `list_spaces`.
For a server with workspace support, follow [workspace selection](#workspaces).
The caller uses `list_collections` and `list_documents` to inspect existing data.
Without explicit fields, `list_documents` returns identity plus title, summary, tags, createdAt, and updatedAt.
The default omits data, body, and status. Omission does not prove that the document lacks a value.
Request explicit fields or use `get_document` when the task needs omitted values.
The first `put_collection` call uses `ifRevision: "absent"` and a UUID `requestId`.
The first `put_document` call uses `ifRevision: "absent"` and a different UUID `requestId`.
After `list_spaces`, the caller creates a collection with the returned space ID:

```json
{"spaceId":"<space ID>","key":"recipes","ifRevision":"absent","requestId":"00000000-0000-4000-8000-000000000001","definition":{"title":"Recipes"}}
```

The caller sends that request to `put_collection` and retains its `collectionId`.
The caller then sends this request to `put_document`:

```json
{"spaceId":"<space ID>","collectionId":"<collection ID>","key":"lentil-soup","ifRevision":"absent","requestId":"00000000-0000-4000-8000-000000000002","document":{"title":"Lentil soup","body":"Simmer lentils. Add lemon."}}
```

The caller generates fresh UUID values for each new request.
For an update, the caller reads the current revision and passes it as `ifRevision`.
Keep rejects a stale revision so another writer's change survives.
To change only a part of a document, the caller uses [`edit_document`](#change-part-of-a-document).

Keep 0.2.0 and later can change part of a document with `edit_document`. The call carries only the changes, and every other field stays the same.
`replace_text` replaces text that occurs exactly once. `set` and `remove` change one field, or one location inside `data`, `tags`, `sources`, or `links`.

```json
{"spaceId":"<space ID>","documentId":"<document ID>","ifRevision":"<current revision>","requestId":"00000000-0000-4000-8000-000000000003","edits":[{"op":"replace_text","path":"/body","old":"Add lemon.","new":"Add cumin."}]}
```

All edits of a call apply together or not at all. The credential needs both `read` and `write`.

If a write response is lost, the caller repeats the same payload with the same `requestId`.

To archive a document, the caller first reads it with `get_document`.
The caller preserves all mutable fields and replaces the document through `put_document` with `status: "archived"`.
The request uses the current revision as `ifRevision` and a fresh UUID `requestId`.
An omitted mutable field becomes its default. Use `status: "active"` to restore ordinary visibility.
In Keep 0.2.0 and later, `edit_document` can set `/status` without the other fields.

For example, the caller creates a `recipes` collection with `title: "Recipes"`.
It creates a document with key `lentil-soup` and title `Lentil soup`.
It puts the recipe text in `body` and uses `search` with query `lentil` to find it.
The caller can create an `exercise` collection and store a workout with a date in `data`.
It uses `get_document` to read an exact document and `document_history` to inspect its revisions.
It uses `export_space` for a small inline transfer.
An operator uses `keep export --output <file>` for a complete export of the default space while the server is stopped.
To back up every workspace and store-level retry record, copy the complete stopped store directory.
An operator runs `keep import --input <file> --validate` before an import into a pristine destination store.
The file command help gives the required digest and revision values for an import.

An operator can instead use [HTTP setup](#setup) to share one server across clients.
The [HTTP address reference](#http-address-port-and-proxy) describes custom ports, proxies, and listener addresses.

An operator enables hybrid retrieval with `--semantic` on stdio or HTTP.
The optional `--model-dir <absolute-directory>` selects the directory containing the pinned model files.
It holds `config.json`, `tokenizer.json`, and `model.safetensors` directly. Keep adds no model-name subdirectory.
It requires `--semantic` in document mode. Relative paths and filesystem roots are rejected.
Keep downloads missing files and verifies their pinned checksums in that directory.
It does not fall back to the default cache when the selected directory fails.
Without this option, Keep retains the shared per-user model cache.
The default Windows model cache uses the operating system profile, independently of the document-store `USERPROFILE` setting.
Lexical search and exact document operations remain available when the model fails.

The operator stops Keep before a copy, export, import, or restore operation.
Keep refuses an unsupported internal layout and leaves its files in place.
Keep never deletes the store when you remove the executable.

### Change part of a document

Keep 0.2.0 and later have the `edit_document` tool. It changes named places of a current document. The call carries only the changes; every other byte and field stays the same.
Read the document first. Pass its id as documentId, its revision as ifRevision, and a new requestId.

```json
{"spaceId":"11111111-1111-4111-8111-111111111111","documentId":"55555555-5555-4555-8555-555555555555","ifRevision":"66666666-6666-4666-8666-666666666666","requestId":"77777777-7777-4777-8777-777777777777",
 "edits":[{"op":"replace_text","path":"/body","old":"Version in work: 0.1.0","new":"Version in work: 0.2.0"},
          {"op":"set","path":"/data/sets/2/kg","value":22.5},
          {"op":"remove","path":"/data/draft"}]}
```

| Operation | Fields | Paths |
| --- | --- | --- |
| `replace_text` | path, old, new | `/title`, `/summary`, `/body`, or a string below `/data`, `/tags`, `/sources`, or `/links` |
| `set` | path, value | `/title`, `/summary`, `/body`, `/status`, `/tags`, `/sources`, `/links`, or a location below `/data`, `/tags`, `/sources`, or `/links` |
| `remove` | path | An existing location below `/data`, `/tags`, `/sources`, or `/links` |

Paths are JSON Pointers with `~0` and `~1` escapes. In an array, a decimal token selects an existing element, and `-` in the last token of a `set` path adds an element at the end.
`set` creates or replaces one member of an existing object. It does not create absent parents.
Keep refuses `set` for the whole `/data` object, because it would discard the members that the call does not name. Use `put_document` for that change.

`old` must match exactly one place in the current text, and overlapping matches count as several. The comparison is exact.
Letter case, line breaks (LF or CRLF), and composed or decomposed Unicode letters are different text. A short fragment of one line avoids most differences.

Keep applies the edits in order, and each edit sees the result of the previous edit. If one edit fails, none applies and the store does not change.
`edit_failed` reports the zero-based position of the edit, its path, and one of these reasons:

| Reason | Meaning |
| --- | --- |
| `text_not_found` | `old` does not occur; `matches` is 0 |
| `text_not_unique` | `old` occurs more than once; `matches` counts up to 10 |
| `not_text` | `replace_text` names a value that is not a string |
| `path_not_found` | The location, or the parent of a `set` location, does not exist |

An invalid edit returns invalid_arguments or limit_exceeded, and `field` names its position, for example `edits.3.path`.
No error contains stored text. An edit still tells the caller whether a text is present, so the tool needs both `read` and `write`.

The result passes the same checks as a full replacement: limits, collection schema, and links. It creates a new revision, and search uses the new content.
A stale ifRevision returns revision_conflict before Keep examines the edits. The sentinel `"absent"` is invalid, because an edit creates no document.
The receipt has the same fields as a `put_document` receipt, with disposition `replaced`. The audit event names `edit_document`.
An edit keeps the current status. It can change an archived document, which stays archived until an edit sets `/status`.

## Contract stability

Contract `1.0` is the first stable contract of Keep. It covers the document tools and the dedicated admin endpoint (`admin/v1`).
Keep 0.1.0-rc.1 is the first release that reports `1.0`.
Keep 0.2.0 reports `1.1`, an additive change, and `admin/v2`.
`admin/v2` is a breaking change of the admin endpoint: after the evaluation, `put_principal` can refuse a change that `admin/v1` accepted.
Earlier releases report `1.0-draft` labels and carry no stability promise.

### What the freeze covers

Contract `1.0` fixes these items:

- the tool names on the document surface and on the admin endpoint;
- the arguments of each tool, with their types, defaults, and limits;
- the result fields that this reference describes;
- the error codes, each with its `retryable` value and `details` keys:
  `invalid_arguments`, `limit_exceeded`, `not_found`, `permission_denied`, `revision_conflict`,
  `default_space_protected`, `space_not_empty`, `schema_version_conflict`, `schema_validation_failed`,
  `schema_incompatible`, `request_conflict`, `cursor_expired`, `store_unavailable`, `unsupported_capability`,
  `retrieval_unavailable`, `invalid_package`, `destination_not_empty`, `authentication_required`,
  `bootstrap_owner_protected`, and `credential_revoked`;
  contract `1.1` adds `edit_failed`, and `admin/v2` adds `license_required`;
  `store_unavailable` and `retrieval_unavailable` are the only retryable codes;
- the capability names that `describe` reports;
- store schema 7 for Keep 0.1.0; Keep 0.2.0 uses schema 8;
- the export formats: inline `formatVersion` 4 and organization content 5, and file `formatVersion` 5 and organization file content 6.

The importers accept an export package with an older draft label, such as `1.0-draft.k5.3`.

### What the freeze does not cover

Do not depend on these items:

- the wording of messages and hints;
- the text of search excerpts;
- ranking scores;
- fields that this reference does not describe.

### Changes that break a client

A change is breaking when a client that worked with `1.0` can fail or read a different meaning. Examples:

- removing or renaming a tool, an argument, a result field, or an error code;
- making an optional argument required, or narrowing an accepted range or limit;
- changing a default, a sort order, or the meaning of an existing field;
- changing `retryable` for an existing error code;
- a binary that cannot open or upgrade a store inside the [upgrade window](#upgrade-window), or an export format that `1.0` importers reject.

These changes do not break a client:

- a new tool, a new optional argument, or a new result field (ignore result fields that you do not know);
- a new error code, only on a path that could not fail before;
- a higher limit;
- a new store schema version that the new binary upgrades in place. An older binary cannot open the upgraded store, so this ships only in a product minor release.

### Version rules

- An additive change raises the contract version after the point, such as to `1.1`. It ships in a product patch or minor release.
- A breaking change raises the contract to `2.0`. It ships in a product minor release or later.

A breaking change never ships in a product patch release. A store schema upgrade never ships in a patch release either.
The admin endpoint has its own label. A breaking change raises it, such as from `admin/v1` to `admin/v2`.
The release notes state a schema upgrade and ask for a stopped-store backup first.
The product version stays `0.x`. The `0.x` number leaves room for a breaking change in a product minor release, and only with contract `2.0`.

### Deprecation

1. Keep marks the item as deprecated in this reference, in the tool description, and in the release notes.
2. The item keeps working for at least one product minor release and at least 60 days.
3. Where possible, the deprecated path returns a structured hint that names the replacement.
4. Keep removes the item only in a contract major version.

A removed tool returns an explicit error that names its replacement. The document surface does this since `1.0-draft.k5.5`.
A call to `put_principal`, `put_credential`, or `revoke_credential` on the document tools returns MCP protocol error -32602.
Its message names the `keep principal` and `keep credential` commands and the dedicated admin endpoint.

### Upgrade window

A stable binary opens and upgrades schema 6 and schema 7 stores. Keep 0.2.0 upgrades them to schema 8.
The upgrade is one way. An older binary cannot open the upgraded store.
Stop Keep and back up the complete store directory before the first start of a new binary.
