# Keep with Docker

Run one Keep service and connect all clients to its HTTP endpoint.
The [Docker Hub image](https://hub.docker.com/r/sacrorum/keep) contains the verified Linux release executable.
Use `sacrorum/keep:0.1.0-ubuntu26.04` for this guide.
This image supports `linux/amd64`. It includes its Ubuntu 26.04 runtime; the host needs no Node.js installation.
Use Docker Engine with Compose, or Docker Desktop in Linux container mode on an x64 computer.

## Get the configuration

For an existing store, complete [the backup steps](#update-and-back-up) before you start the new image.

Download and extract the [public repository archive](https://github.com/glidermcp/keep/archive/refs/heads/main.zip).
Open a terminal in its `docker` directory. Keep this directory for updates and backups.
Alternatively, clone the public repository:

```sh
git clone https://github.com/glidermcp/keep.git
cd keep/docker
```

The [site guide](https://glidermcp.com/docs/keep/installation) explains the setup and client connection.
The steps below use the supplied `compose.yaml`.

## Create a token

Create the token once. Reuse it after a restart or update.
Keep grants full access to the store to every client with this token.
Store it outside chat, source control, and shared logs.
After the first start, [give each agent its own access](#give-each-agent-its-own-access) and keep the owner token for yourself.

On Linux or macOS, run:

```sh
mkdir -p secrets
chmod 700 secrets
test ! -e secrets/keep_http_token || exit 1
docker run --rm sacrorum/keep:0.1.0-ubuntu26.04 --generate-token > secrets/keep_http_token
chmod 444 secrets/keep_http_token
```

In Windows PowerShell, run:

```powershell
New-Item -ItemType Directory -Force secrets | Out-Null
if (Test-Path secrets/keep_http_token) { throw 'The token file already exists.' }
docker run --rm sacrorum/keep:0.1.0-ubuntu26.04 --generate-token |
    Set-Content -Encoding ascii secrets/keep_http_token
```

Restrict the Windows directory to your account through its Security properties.
The container runs as UID and GID `10001`. Its secret mount must remain readable by that user.
The Linux directory restriction protects the file on the host; the mounted file permits the container to read it.
The image accepts `KEEP_HTTP_TOKEN_FILE` or `KEEP_HTTP_TOKEN`, but rejects both together.
The supplied Compose file uses the token file.


## Start and connect

```sh
docker compose up -d
docker compose ps
```

Wait for the Keep service to become healthy.
Docker restarts the service after a failure or daemon restart, unless you stop it explicitly.
On Docker Desktop, enable Docker startup at sign-in if you need this behavior after a computer restart.

Configure clients with `http://127.0.0.1:7340/mcp` and `Authorization: Bearer <token>`.
Replace `<token>` with the saved value through your client's secret storage when available.
For clients that accept this JSON format:

```json
{
  "mcpServers": {
    "keep": {
      "url": "http://127.0.0.1:7340/mcp",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

Keep one registration per client. Remove a previous stdio registration that opens the same store.
Ask your agent: “Show the spaces and collections in Keep. Do not change any documents.”
Keep 0.2.0 and later deliver the `keep-knowledge` skill to clients that load skills from MCP servers. You install nothing.
The [Keep plugin](https://github.com/glidermcp/glidermcp/tree/main/plugins/keep) is for clients that cannot load skills from a server.
In Claude Code, remove the `keep@glidermcp` plugin when your client loads the skill from the server.
If the plugin and the server have the same name, Claude Code shows only the plugin copy.

The Compose port is available only on this computer.
For another local port, change both sides of the port mapping and the Keep `--port` argument to the same value.
Set the service environment variable `KEEP_HTTP_HEALTH_PORT` to that port so the health check uses the same address.
Keep validates the HTTP Host authority. Changing only the host port can produce a rejected request.
See the [HTTP reference](https://github.com/glidermcp/keep/blob/main/tools.md#http-address-port-and-proxy) for custom listeners and proxies.

## Give each agent its own access

With its own credential, each agent has its own name in the audit, and you can end its access alone. Your own agents need no license.
Do the two steps below once. Then follow [steps 3 to 6 of the access guide](https://github.com/glidermcp/keep/blob/main/tools.md#give-each-agent-its-own-access) for each agent.

**1. Create the administrator credential.** Ask an agent that uses the owner token: “Show the ID of each Keep workspace and the ID of the Local owner identity. Change nothing.”
Put the two IDs into these commands. Repeat `--space-id` for each workspace that you want to share.
The commands stop Keep for some seconds and save the secret in `secrets/keep_admin_token`.

On Linux, run:

```sh
owner='<Local owner ID>'
space='<workspace ID>'
expires=$(date -u -d '+6 months' +%Y-%m-%dT%H:%M:%SZ)
uuid() { cat /proc/sys/kernel/random/uuid; }
new=$(docker compose run --rm --no-deps -T keep --generate-credential)
(umask 077; echo "$new" | sed 's/.*"secret":"\([0-9a-f]*\)".*/\1/' > secrets/keep_admin_token)
digest=$(echo "$new" | sed 's/.*"tokenSha256":"\([0-9a-f]*\)".*/\1/')
docker compose stop keep
docker compose run --rm -T keep credential issue --id "$(uuid)" --principal-id "$owner" --token-sha256 "$digest" --space-id "$space" --operation admin --operation manage --expires-at "$expires" --request-id "$(uuid)" --data-dir /data/documents
docker compose start keep
```

On macOS, use `uuidgen` for each ID and `date -u -v+6m` for the expiry.

In Windows PowerShell, run:

```powershell
$owner = '<Local owner ID>'
$space = '<workspace ID>'
$expires = (Get-Date).ToUniversalTime().AddMonths(6).ToString('yyyy-MM-ddTHH:mm:ssZ')
$new = docker compose run --rm --no-deps -T keep --generate-credential | ConvertFrom-Json
Set-Content -Encoding ascii secrets/keep_admin_token $new.secret
docker compose stop keep
docker compose run --rm -T keep credential issue --id (New-Guid) --principal-id $owner --token-sha256 $new.tokenSha256 --space-id $space --operation admin --operation manage --expires-at $expires --request-id (New-Guid) --data-dir /data/documents
docker compose start keep
```

The receipt contains `"disposition":"created"`. Each `keep` command needs `--data-dir /data/documents`; without it, the command reports `store_not_found`.
While the service runs, a `keep credential` command reports `startup_locked`.

**2. Open the admin endpoint on this computer.** Save this file as `compose.override.yaml` beside `compose.yaml`:

```yaml
services:
  keep:
    command: [--transport, http, --bind-address, 0.0.0.0, --port, '7340', --admin-port, '7341', --data-dir, /data/documents]
    ports:
      - 127.0.0.1:7341:7341
```

Then run `docker compose up -d`. Compose reads the override file automatically.
Keep the `127.0.0.1:` prefix and the same port number on both sides. The admin endpoint must not be available on a network.
The `command` in this file replaces the one in `compose.yaml`. If you use semantic search, add `--semantic, --model-dir, /models/snowflake-arctic-embed-xs` to the command in this file too.

For the [remote configuration](#private-access-through-your-domain), save the same file as `remote/admin.yaml` and add `--public-url` and `https://${KEEP_DOMAIN}/mcp` to its command.
Then add `-f remote/admin.yaml` after `-f remote/compose.yaml` in each command. The admin endpoint stays local to the server; it is not available through your domain.

In step 4 of the access guide, read the administrator secret from `secrets/keep_admin_token`.
This secret can give access to the documents of every workspace, also one that you did not list. An agent that can run commands under your account can read the file.
Between uses, keep the secret in a password manager and delete the file. Before step 4, save the secret in the file again. Repeat step 1 after the expiry, or to add a new workspace. Name all workspaces again, and then ask the administrator to revoke the old credential.

## Storage and optional semantic search

The named volume `keep_data` mounts at `/data`; the document store is `/data/documents`.
Compose adds its project name to volume names. Preserve that project name when you update the service.
Only one Keep process can open a store at a time.
Use a Docker named volume unless you need a host directory.
For a host directory, give UID and GID `10001` write access before startup.

The separate `keep_models` volume mounts at `/models`.
Full-text search needs no model. To enable optional semantic search, add this service command to `compose.yaml`:

```yaml
    command: [--transport, http, --bind-address, 0.0.0.0, --port, '7340', --data-dir, /data/documents, --semantic, --model-dir, /models/snowflake-arctic-embed-xs]
```

If you have a `compose.override.yaml` with its own `command`, add the two options there, because that command replaces this one.
Then run `docker compose up -d` again.
The first enabled start can download about 86 MiB. The model volume retains those files after container replacement.
The nested model directory keeps temporary download files inside the writable model volume.
For the remote configuration, append `--semantic` and `--model-dir /models/snowflake-arctic-embed-xs` to its existing command instead.
Retain its `--public-url` argument. If you use `remote/admin.yaml`, add them to its command too.

## Install a multi-user license

This section applies to Keep 0.2.0 and later. Earlier versions check no license.
One person and that person's agents need no license. More people need one after a 30-day evaluation.

The container cannot read files from your computer, so pass the license through standard input. The service can stay active.
On Linux or macOS, run:

```sh
docker compose exec -T keep keep license install --file - --data-dir /data/documents < license.jws
docker compose exec -T keep keep license status --data-dir /data/documents
```

In Windows PowerShell, run:

```powershell
cmd /c 'docker compose exec -T keep keep license install --file - --data-dir /data/documents < license.jws'
docker compose exec -T keep keep license status --data-dir /data/documents
```

Keep stores the license in the data volume, so it remains after an image update, and a backup includes it.
See [multi-user license](https://github.com/glidermcp/keep/blob/main/tools.md#multi-user-license) for the states and errors.

## Update and back up

Use an exact image version for controlled updates. Set `KEEP_IMAGE` in a local `.env` file to select another published version.
For example, select the published 0.1.0 image:

```dotenv
KEEP_IMAGE=sacrorum/keep:0.1.0-ubuntu26.04
```

Exact image tags remain unchanged. The `next` tag can move to a newer verified image.
The `latest` tag moves only to a stable image, together with `next`.
The container revision follows the native version; an Ubuntu update does not change the Keep executable version.

Before an update, stop Keep.
Back up the complete store directory before you proceed.
Keep 0.2.0 atomically upgrades schema 5, 6, or 7 to schema 8 and preserves content, IDs, history, and retry records.
A schema 5 upgrade creates Default with the previous space ID. A schema 6 upgrade preserves workspace IDs and collection assignments.
The upgrade is one way. Keep 0.1.0 and earlier cannot open schema 8.

To roll back, stop Keep.
Restore the backup that you created before the upgrade.
Then use the previous executable. That executable alone cannot reverse the upgrade.
Preserve the data volume, token file, and Compose configuration during the update.
The complete store includes history, principals, grants, credential digests, revocations, and audit.
A restart reopens that state; it does not grant new access or restore revoked credentials.
Restoring a backup restores its historical access state and loses later writes.

Back up the store before an update. The optional `backup.py` helper requires Python 3 and Docker Compose.
It stops Keep, copies `/data`, and restarts the service only if it was active before the backup.
A schema 8 store keeps stored files in `blobs/` beside `documents.db`. A complete backup includes `blobs/`; `documents.db` alone is not complete. The helper copies all of `/data`, so it includes `blobs/`.
It refuses an existing output filename. A failed copy receives a `.partial-...` suffix.

```sh
python backup.py backup keep-backup.tar.gz
```

Then set `KEEP_IMAGE` in the `.env` file to the new version. Without this step, the commands below start the same version again.

```sh
docker compose pull keep
docker compose up -d keep
docker compose ps
```

Keep the backup in a private location. Copy it off this computer when you need recovery after a disk failure.
The archive includes the document store, but excludes tokens, Compose configuration, and the separate model cache.
Preserve those secrets and configuration separately. Models can be downloaded again.
Without Python, stop Keep before copying its complete data volume with your backup tool.
Never copy a live store. Do not use `docker compose down -v` to update; that command deletes named volumes.

### Restore into a new volume

Stop the original service before a transfer. Use a different Compose project name to create empty destination volumes:

```sh
docker compose stop keep
python backup.py restore keep-backup.tar.gz --project-name keep-restored
docker compose -p keep-restored up -d
```

The helper checks archive paths and refuses a nonempty destination store.
Verify documents, revision history, and access permissions through the restored service before removing the original volume.
Retain `-p keep-restored` for later commands against this service.
Do not run both projects on the same host port.

## Private access through your domain

The [private-domain guide](https://glidermcp.com/docs/keep/setup) explains the supplied `remote/compose.yaml`.
It uses Tailscale for network access and Caddy for your domain's HTTPS certificate.
Cloudflare supplies DNS and certificate validation. The Compose file publishes no host ports and enables no Tailscale Funnel.

Use `docker compose -f remote/compose.yaml` for this deployment instead of the local Compose commands.
The remote project has separate data volumes. To move an existing store, back it up and restore into that project's empty volume.
For example, run `python backup.py restore keep-backup.tar.gz --compose-file remote/compose.yaml` before its first startup.
For remote backups, run `python backup.py backup keep-backup.tar.gz --compose-file remote/compose.yaml`.
Set the values in `remote/.env` before these commands, as described in the guide.
For remote image updates, set `KEEP_IMAGE` in that file instead of the local `.env` file.

## Troubleshooting

- **Unhealthy service:** inspect `docker compose logs keep`. Check the token file and volume permissions.
- **Unauthorized client:** check the configured credential, its expiry or revocation, and the principal's enabled state.
  Remove accidental spaces from the client header. Owner clients use the configured service token.
  Do not replace a scoped credential with the owner token.
- **Access denied:** check the intended space grants and credential operations.
- **Rejected Host:** use `127.0.0.1` and the configured port locally, or the configured HTTPS domain remotely.
- **Store lock:** stop the other Keep process that owns this store. Do not delete store files to bypass the lock.
- **Remote connection:** confirm Tailscale connectivity, DNS, the certificate, and access rules before changing Keep's token.

Keep rejects browser Origin headers. Connect with an MCP client rather than browser JavaScript.
See the [technical reference](https://github.com/glidermcp/keep/blob/main/tools.md) for offline transfers, limits, and recovery.

## Publish an image (maintainers)

The public repository runs [Publish Keep Docker](https://github.com/glidermcp/keep/actions/workflows/keep-docker-publish.yml) through a manual workflow dispatch.
A merge does not publish an image.
The workflow uses the approved public release executable and verifies its checksum before assembly.

Set the repository variable `DOCKERHUB_USERNAME` to `sacrorum`.
Store a Docker Hub personal access token with Read and Write permissions in the repository secret `DOCKERHUB_TOKEN`.
Delete permission is unnecessary. Replace the secret before the token expires, then revoke the previous token after verification.

Run the workflow from `main` with these inputs:

- `version`: the approved native release, such as `0.1.0`.
- `image_tag`: the native version plus a container revision, such as `0.1.0-ubuntu26.04`.
- `mode`: `verify` for an existing image, or `publish` for a new image tag. The workflow defaults to `verify`.
- `tag_next`: select this option to move `next` after the image passes verification.
- `tag_latest`: for a stable version only, also move `latest` to the same image. It needs `tag_next` and both expected channel digests.

Publish mode refuses an existing tag. Choose a new container revision when the base image or configuration changes.
Verify mode downloads the existing image without registry credentials and checks the executable and HTTP service.
The workflow retains its results in the `keep-docker-evidence` artifact.
