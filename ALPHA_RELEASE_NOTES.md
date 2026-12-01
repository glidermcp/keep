# Keep 0.1.0-rc.1 release notes

Keep provides shared local memory for AI agents through stdio or protected HTTP.
This release candidate for Keep 0.1.0 provides Linux x64 with glibc, Windows x64, and macOS Apple Silicon archives.
The Linux archive requires glibc 2.39 or later, such as Ubuntu 24.04.
Windows includes the required Microsoft Visual C++ runtime.

This release uses contract `1.0`, schema 7, and twenty-eight tools.
Contract `1.0` changes no tool and no argument from alpha.8 (`1.0-draft.k5.6`).

## Stable contract

Contract `1.0` is the first stable Keep contract. It covers the document tools and the dedicated admin endpoint (`admin/v1`).
`describe` reports `contractVersion` `1.0`. New exports carry the exporter label `1.0`.
Importers still accept export packages with older draft labels, such as `1.0-draft.k5.3`.
The tools reference defines breaking changes, version rules, the deprecation window, and the store upgrade window.
See [contract stability](https://github.com/glidermcp/keep/blob/main/tools.md#contract-stability).

## License

The license changed from alpha.8. This release ships the license planned for Keep 0.1.0.
The free license covers the owner of a store and the owner's agents, for non-commercial use, open-source work, and a 30-day evaluation.
Use of one store by other people beyond that evaluation requires a multi-user license, including non-commercial and open-source use.
Commercial use by the owner and the owner's agents stays free of charge until paid Keep plans are offered at glidermcp.com.
Read the complete terms in `LICENSE`. Third-party terms are in `THIRD-PARTY-NOTICES.txt`.

## Element queries and totals

Alpha.8 added element queries and totals; they are unchanged.
A filter predicate with `op: "any"` matches a document when one element satisfies every inner predicate.
`aggregate_documents` takes `elements` to count and sum the selected elements of one declared array.
See the [element reference](https://github.com/glidermcp/keep/blob/main/tools.md#element-queries-and-totals).

## Arrays of objects in collection schemas

Alpha.7 added fields of type `array` that hold objects. They are unchanged.
The field lists `elementFields`, scalar fields that strict validation checks in every element.
Violations name the concrete element path, such as `/data/sets/2/kg`. More than 1,000 elements report `element_limit`.
See the [schema reference](https://github.com/glidermcp/keep/blob/main/tools.md#arrays-of-objects-in-collection-schemas).

## Dedicated admin endpoint

Alpha.7 added this endpoint; it is unchanged. HTTP Keep can serve access administration on a separate port with `--admin-port`. The port must differ from `--port`.
The endpoint never serves document bodies and accepts only an admin-scoped credential with the `admin` operation.
It rejects the configured `KEEP_HTTP_TOKEN`. Keep this port private and do not route it through the document proxy.
Provisioning, rotation, and revocation through this endpoint apply to the live store without a restart.
See the [admin endpoint reference](https://github.com/glidermcp/keep/blob/main/tools.md#dedicated-admin-endpoint).

## Private record references

Alpha.6 added direct record links for another agent connected to the same Keep store. They are unchanged.
A live link follows later edits. A pinned link identifies one historical revision.
The recipient needs its own authorized connection. Keep checks current access whenever the recipient resolves a link.
A link grants no permissions and provides no browser page or public access.
See the [record-link reference](https://github.com/glidermcp/keep/blob/main/tools.md#record-links) for current and historical references.

## Access and store compatibility

Alpha.5 through rc.1 all use schema 7. A store from alpha.5 or later requires no schema upgrade.
Existing content, IDs, history, workspace assignments, and access state retain their meaning.
Access requires an enabled principal, workspace membership, credential scopes, and an unexpired credential that has not been revoked.
Reader, editor, and owner roles define eligible workspace operations. Store administration requires separate authority.
The configured owner token and personal stdio retain full bootstrap-owner access.
Documents remain private; this release provides no anonymous or public document access.
Default remains protected from deletion. A non-empty workspace requires explicit cascade authorization.

## Provisioning off the tool surface

Since alpha.7, contract `1.0-draft.k5.5` and later remove `put_principal`, `put_credential`, and `revoke_credential` from the MCP tool surface.
Keep stores untrusted documents, and the owner's own trusted agent is prompt-injectable, so provisioning no longer belongs on the agent-callable surface.
These operations move to the offline `keep` command line, authenticated as the local owner, and to the dedicated admin endpoint: `keep principal add`, `keep principal update`, `keep credential issue`, and `keep credential revoke`.
The CLI preserves the former validation, revision preconditions, the `requestId` retry ledger, and the mutation audit; the store still records only `tokenSha256`, never a raw secret.
The retry ledger is keyed to the calling principal, and the CLI acts as the local owner. Scoped identities no longer provision through the document MCP surface, so an alpha.5 or alpha.6 scoped administrator with an in-flight provisioning request that lost its response reconciles by reading current metadata, rather than replaying that principal-scoped receipt.
The MCP surface keeps the read-only `list_principals`, `list_space_grants`, `list_credentials`, and `list_audit_events`, and keeps `put_space_grant` for owner-delegated workspace sharing.
An older client that calls a removed tool receives an explicit error naming the replacement command; it is not a silent failure.
The offline CLI needs exclusive store access, so it runs with the server stopped; an offline revocation applies once the server restarts, including against connections opened earlier.
To provision, rotate, or revoke while the server runs, use the dedicated admin endpoint. Expiry still applies without a restart.
To cut off an agent from one workspace while the server runs, you can also set its space grant role to null with `put_space_grant`.

Stop Keep and back up its complete store directory before an update, offline export, or import.
Keep atomically upgrades schema 5 or 6 to schema 7 and preserves content, IDs, history, and retry records.
A schema 5 upgrade creates Default with the previous space ID.
A schema 6 upgrade preserves workspace IDs and collection assignments. No manual collection move is required.
Alpha.4 and earlier cannot open schema 7.

To reverse a schema upgrade, stop Keep and restore the complete backup from before that upgrade.
Then use the previous executable. The old executable alone cannot reverse the upgrade.
A restored backup loses later writes and restores its historical access state.
See the [access reference](https://github.com/glidermcp/keep/blob/main/tools.md#access-administration) for setup, roles, and recovery.

## Tested systems

| Condition | Linux x64 | Windows x64 | macOS arm64 |
| --- | --- | --- | --- |
| OS | Ubuntu 26.04.1 LTS; kernel 7.2.3-arch1-3 | Windows 11, build 10.0.26300 | macOS 26.5.1; Darwin 25.5.0 |
| Visible logical CPUs | 16 | 32 | 8 |
| Physical memory bytes | 66,751,107,072 | 66,217,689,088 | 17,179,869,184 |
| Model, cache recovery, and backup checks | Passed | Passed | Passed |

These are tested hosts, not minimum system requirements. No clean-machine installation result is claimed.
The Linux build host used Ubuntu 26.04.1. Its ELF version requirements contain a maximum required glibc version of 2.39.
This ABI requirement does not establish a tested minimum distribution or kernel version.

## Model and limits

Default search is lexical and needs no model. Add `--semantic` to enable hybrid search with a local model.
The archives contain no model weights; the first enabled start can download about 86 MiB.
The pinned model is [Snowflake/snowflake-arctic-embed-xs](https://huggingface.co/Snowflake/snowflake-arctic-embed-xs), revision `d8c86521100d3556476a063fc2342036d45c106f`.
All three platforms passed model checksum checks, corrupt-cache recovery, hybrid search, and lexical fallback after model failure.

Hybrid search permits at most 512 documents, 4,096 chunks, and 8,388,608 searchable text bytes per workspace.
Narrow filters do not bypass these limits. Use lexical search when a model is unavailable or a hybrid limit is exceeded.
The measured dataset contains 512 documents, 4,096 chunks, and 6,814,994 searchable text bytes.
It does not exercise the complete 8 MiB text limit. Lexical search remained available after a 513th document exceeded the document limit.

## Observed costs

| Measurement | Linux x64 | Windows x64 | macOS arm64 |
| --- | --- | --- | --- |
| Initial download, verification, and model load | 4.451212 s | 2.266 s | 1.841192 s |
| Model load with verified cache in a fresh process | 70.906 ms | 79 ms | 74.721 ms |
| Index wall time | 790.217937 s | 533.562 s | 371.942883 s |
| Index CPU time | 4,670.23000 s | 7,475.93750 s | 1,885.67000 s |
| Sampled peak resident memory | 213,254,144 bytes | 213,311,488 bytes | 269,516,800 bytes |
| One warm hybrid query | 366.211 ms | 375 ms | 307.488 ms |
| Maximum sample gap during initial download and load | 16.005 ms | 16 ms | 77.391 ms |
| Maximum sample gap during cached-process measurements | 12.385 ms | 16 ms | 57.045 ms |
| Maximum sample gap during indexing | 261.088 ms | 282 ms | 437.876 ms |

The hosts are shared, with no exclusive CPU allocation.
Linux exposed 16 affinity CPUs, no quota in the visible CPU cgroup, and no limit in the visible memory cgroup.
Inherited Linux limits can be stricter. Windows job-object restrictions were not queried.
Windows reports these times in whole milliseconds.

Cached measurements use a fresh process, verified model files, and the same dataset. The OS file cache stays warm.
Model and index times use observed phase transitions. Index CPU time includes protocol work and sums CPU time across threads.
Resident memory is a sampled peak. The warm query cost covers one request after readiness.
The verified-cache model-load interval excludes download and index work.

The requested sample interval is 10 ms, and 250 ms while the index builds. Actual gaps limit precision.
Treat model-load intervals shorter than their maximum sample gaps as coarse observations.
Index times carry up to about half a second of sampling error.
During the first, uncached Windows index build, one sample gap reached 4,562 ms. No reported figure comes from that phase.
The observed index times range from about 6 minutes 12 seconds to 13 minutes 10 seconds on these shared hosts.
These results establish no general speed benefit, memory maximum, or comparison with another product.

## Fresh-agent tasks

Fresh agents completed all six tasks on each native archive.
Independent assessment checked the answers, final persisted state, and method evidence.
The tasks covered exact queries, conditional edits, history restoration, archive access, deletion, and live and pinned record references.

| Native archive | Evaluator MCP tool calls | Result |
| --- | --- | --- |
| Linux x64 | 27 | All six tasks passed |
| Windows x64 | 26 | All six tasks passed |
| macOS arm64 | 26 | All six tasks passed |

Each trial had four requested mutations. No unexpected MCP errors occurred.
Every evaluator filtered the walk query by date and confirmed the deletion with an expected `not_found` read.
Every evaluator discovered both link tools and resolved the current and pre-correction references correctly.
No evaluator changed permissions. These trials do not establish enforcement of scoped credentials; exports exclude access-control tables.
Each evaluator was configured as Claude Opus 5.5 with its default reasoning effort. Independent backend attestation of those settings is unavailable.
Alpha.7 and alpha.8 also used Claude Opus 5.5 evaluators.
Call counts exclude protocol setup, seed operations, stop control, and the final export.

Each trial covers one synthetic store and one fresh evaluator. No matched comparison with another method ran.
These trials do not test semantic retrieval, HTTP, the admin endpoint, array schemas, element queries and totals, concurrency, access administration, expiry, conflicts, or lost-response recovery.
Token counts, comparable evaluator wall-clock duration, and client version are unavailable.
Operators provided transport assistance without task coaching. An independent script scored each trial from its raw transcript and final export.
Call counts establish no performance comparison.

## Integrity and recovery

This release candidate uses checksums-only integrity. The archives are unsigned.
Download the archive and `SHA256SUMS` from the same prerelease. Compare the archive's SHA-256 before extraction.
Use the [public README](https://github.com/glidermcp/keep/blob/main/README.md) for installation and client setup.
Stop Keep before a backup or restore. Copy the complete store directory to preserve every workspace.
The native checks preserved and reopened stopped synthetic backups. They do not establish preservation of an existing deployment.
Uninstall removes only the executable; the personal store and backups remain on disk.
