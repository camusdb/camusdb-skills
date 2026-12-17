# Physical backup, PITR, and WAL recovery

Sources: https://camusdb.github.io/docs/backup-and-restore,
https://camusdb.github.io/docs/camus-cli (Backups section),
https://camusdb.github.io/docs/wal-recovery

## What a physical backup is

- A base image of the storage engine plus the WAL written after it.
- It covers a whole node: every database on the node at once. There is no
  per-database or per-table backup or restore.
- There is no `BACKUP` SQL statement. It is an HTTP admin API.
- Restore is offline. It builds a fresh directory. It never touches the
  running server. There is no hot restore in place.
- Backup, list, and chain validation are online and safe under traffic.
- Artifacts are not encrypted. Protect `backup_dir` with file permissions and,
  ideally, an encrypted volume.

## Enable backups

Backups are off by default. Add this under `kahuna:` and restart the node:

```yaml
kahuna:
  backup_dir: /opt/camusdb/backups        # required; enables the API
  pitr_window_seconds: 3600               # > 0, at most 21600 (6 hours)
  base_snapshot_interval_seconds: 1800    # must not exceed pitr_window_seconds
  restore_root: /opt/camusdb/restores     # required for POST /v1/restore
  allow_unconfined_remote_restore: false  # keep false in production
```

- Until `backup_dir` is set, every endpoint returns `503 CADB0700
  BackupNotConfigured`.
- Until `restore_root` is set, restore returns `403 CADB070C
  RemoteRestoreDisabled`. Restore targets must be inside `restore_root`.
- `backup_dir` must not be a symbolic link, and the group or other users must not
  have write access to it. Otherwise: `CADB070F BackupInsecureRoot`. The server sets
  a directory that passes to owner-only (mode `0700`).
- A restore target must not be a symbolic link or pass through one below
  `restore_root`. Otherwise: `CADB0707 RestoreTargetConflict`.
- A shorter base-image interval makes restore faster but uses more disk.

Cluster extras (same value on every node):

```yaml
kahuna:
  backup_cluster_id: prod-cluster-a
  backup_mac_key_file: /etc/camusdb/backup.key   # HMAC-SHA-256; keep outside backup_dir
```

## Access rules

- Authentication on: every endpoint needs a superuser bearer token
  (`Authorization: Bearer <token>`). Use HTTPS (port `7141` by default). When
  TLS is required, a token over plaintext fails, except from loopback.
- Authentication off: the server accepts backup requests from loopback only.
  A remote caller fails with `CADB0517 InsufficientPrivilege`.

## The HTTP API

The API is under `/v1` on the server's HTTP port (`http_port`, default `5095`).
JSON bodies use camelCase.

| Method | Path | Body | Purpose |
| --- | --- | --- | --- |
| `POST` | `/v1/backups/full` | none | Full backup now. |
| `POST` | `/v1/backups/incremental` | `{ "parentBackupId": "<guid>" }` | Incremental on top of a parent. |
| `POST` | `/v1/backups/coordinated` | none | Consistent backup across the cluster. |
| `GET` | `/v1/backups` | none | List the catalog. |
| `GET` | `/v1/backups/{id}/chain` | none | Resolve and validate the chain ending at `{id}`. |
| `POST` | `/v1/backups/gc?dryRun=<bool>` | none | Preview or run retention and orphan-file sweep. |
| `POST` | `/v1/restore` | `{ "leafBackupId", "targetDir", "targetTimeMs" }` | Offline restore into a fresh data root. |

```bash
curl -sX POST http://localhost:5095/v1/backups/full \
  -H "Authorization: Bearer $TOKEN"

curl -sX POST http://localhost:5095/v1/backups/incremental \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"parentBackupId":"<full-guid>"}'

curl -s http://localhost:5095/v1/backups -H "Authorization: Bearer $TOKEN"
curl -s http://localhost:5095/v1/backups/<leaf-guid>/chain -H "Authorization: Bearer $TOKEN"
```

Drop the `Authorization` header when authentication is off and you call from
the same host. A failure looks like
`{ "status": "failed", "code": "CADB0701", "message": "..." }`.

## The camus-cli backup commands

`camus-cli` wraps every operation. It is easier than curl. `backup restore` needs
`camus-cli` 0.20.4 or later.

```text
backup full                            take a full backup
backup incremental <parent-backup-id>  chain an incremental onto a backup
backup coordinated                     take a cluster-wide consistent backup
backup list                            list the node's backup catalog
backup chain <leaf-backup-id>          resolve and validate a restore chain
backup gc preview                      report what retention would reclaim
backup gc                              run retention now
backup restore <leaf-backup-id> to '<directory>' [at '<UTC time>']
```

- Works at the prompt, in `source` files, with `-e`, and with `-f`. Not in
  `--tui`. Needs no selected database.
- With authentication on, connect as a superuser (`-u` or `--token`).
- The backup API is REST only. With an explicit `Protocol=grpc` connection
  string, add `BackupEndpoint=` with the server's HTTP endpoint.
- `BackupTimeout=` in the connection string sets the backup timeout (default
  300 seconds). Set a higher value for a large restore. A restore can continue on
  the server after the client times out.
- `backup coordinated` must reach the coordinator node. Pin `BackupEndpoint=`
  to it when `Endpoint=` lists several nodes.

```bash
camus-cli -e "backup list"
camus-cli -c "Endpoint=http://localhost:5096;Protocol=grpc;BackupEndpoint=http://localhost:5095" -e "backup full"
```

## Chains and restore points

- A chain is a full backup plus incrementals on top. A restore replays one
  chain.
- `backup chain <leaf>` (or `GET /v1/backups/{id}/chain`) validates it. It
  reports `minRecoverablePhysicalMs` and `maxRecoverablePhysicalMs`. Those are
  your possible restore points.
- Coverage belongs to the chain, not the clock. An archived chain stays
  restorable inside its own range.
- `targetTimeMs` is Unix epoch milliseconds. `0` means the latest point in the
  chain. A value outside coverage fails with `422 CADB0703`.
- If an incremental's parent aged past the retention floor, the server takes a
  full backup instead. The response shows `requestedKind`, `actualKind`, and
  `substitutionReason`. When the parent chain spans several nodes, that full
  backup must be coordinated. On a node that is not the backup coordinator, the
  request fails with `CADB070E`. Retry on the coordinator.
- Every artifact is checked by size and SHA-256. Any damage fails closed with
  `CADB0706`.

## Restore runbook

Confirm each step with the user. A restore replaces what a server will serve.

1. **Find and validate the chain** with `backup list` and `backup chain <leaf-guid>`.
   Pick a time inside the reported range. If the data directory is lost, start a
   server with the same `backup_dir` and an empty `data_dir`. The list comes from
   `backup_dir`.
2. **Restore into a fresh directory** inside `restore_root`. It is an absolute path on
   the server. It must be new or empty: a directory with files fails with
   `CADB0400`. A target outside `restore_root`, or one that overlaps the live
   `data_dir`, its `kv` or `wal` subdirectory, or another job's target, fails with
   `409 CADB0707`. The running server does not change.

   ```text
   backup restore a8f84658-1f1a-46de-b47e-41f8b3d47cec to '/opt/camusdb/restores/r1' at '2026-08-10 04:10:00'
   ```

   `at` is UTC. Without it, the restore uses the latest point of the chain. For a
   script, use the HTTP request:

   ```bash
   curl -sX POST http://localhost:5095/v1/restore \
     -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
     -d '{"leafBackupId":"<leaf-guid>","targetDir":"/opt/camusdb/restores/r1","targetTimeMs":1750000000000}'
   ```

   The response returns `dataRoot`, `partitionsRestored`, `entriesApplied`,
   `lastAppliedPhysicalMs`, the recoverable range, and the resolved chain.
3. **Stop the CamusDB server.**
4. **Start a server with `data_dir` set to the restored directory:**
   `camusdb --data-dir /opt/camusdb/restores/r1`. The restored storage is
   at `{targetDir}/kv`, with an empty `{targetDir}/wal`. No files need moving.
   Keep the same `kahuna.storage` value and revision settings as the backup.
   Solarium does not read RocksDB files, and RocksDB does not read Solarium files.
5. **Verify** with `SHOW DATABASES`, `SHOW TABLES`, and row counts.
6. **In a cluster,** a full-cluster recovery restores every node to one
   coordinated point, then starts the cluster together. To add a node to a
   running cluster, use [a seeded join](#seed-a-joining-node-from-a-backup).

To recover only one table or database: restore to a separate directory, start
a separate server on it, then `camus-dump` the needed objects and replay them
into production with `camus-cli`.

`kahuna.backup_restore_throttle_bytes_per_sec` limits the checkpoint copy rate.

A physical backup is bound to its storage revision. To cross revisions, restore
with the CamusDB version that took the backup, then use a logical dump.

## Seed a joining node from a backup

A node that joins with an empty WAL presents to the leader at index 0. The
leader sends a full snapshot, and that snapshot overwrites a restored store. A
restored data root alone saves nothing. A seeded join avoids this. The node
replays the chain and writes one committed checkpoint per partition. The leader
then sends only the later entries.

1. **Restore the chain** into a fresh data root with `POST /v1/restore` on any
   node. Note the `leafBackupId` and the `targetTimeMs`.
2. **Copy the data root to the new host.** Use it as that node's `data_dir`. Do
   not start a node on it before step 4. Its WAL must stay empty.
3. **Make the backup catalog readable on the new host.** Set `kahuna.backup_dir`
   to it. The seed reads the chain from there.
4. **Start the node with the seed options:**

   ```yaml
   mode: cluster
   peers: [10.0.0.1:7070, 10.0.0.2:7070]    # members of the running cluster
   join_existing: true
   pitr_bootstrap_from: <leafBackupId>
   pitr_bootstrap_target_time_ms: 0          # the restore's targetTimeMs; 0 = latest
   kahuna:
     backup_dir: /opt/camusdb/backups
   ```

   The command-line form is
   `--join-existing true --pitr-bootstrap-from <leafBackupId>`.
5. **Remove `pitr_bootstrap_from`** from the configuration after the node is up.

`pitr_bootstrap_target_time_ms` must match the restore's `targetTimeMs`.
Otherwise the store and the WAL describe two different points in time.

The node refuses to start with `CADB0710 PitrBootstrapFailed` when:

- `{data_dir}/kv/{revision}` is missing or empty.
- `{data_dir}/wal/{revision}` is not empty. Copy a fresh data root, or remove
  `pitr_bootstrap_from` to start the node as it is.
- The store or the WAL is not RocksDB.
- A manifest fails authentication against `kahuna.backup_mac_key_file`.
- A manifest carries a different `kahuna.backup_cluster_id`. A chain with no
  cluster id is accepted.
- The chain cannot be resolved, or the target is outside its coverage.
- The target is older than the leader's retention window
  (`pitr_window_seconds` plus `base_snapshot_interval_seconds`).
- An earlier seed attempt in the same process failed. After a partial seed
  attempt, copy a new restored data root before you retry.

For joins without a backup, see
https://camusdb.github.io/docs/growing-a-one-node-cluster.

## Clusters

- Issue `coordinated` backups on the coordinator. Other nodes answer `421
  CADB070E BackupNotCoordinator`.
- A topology change during the backup aborts it with `503 CADB070D`. Nothing is
  published. Retry after membership is stable.
- On a single node, coordinated and full backups are the same operation.
- Each manifest records `kahuna.backup_cluster_id` and the coordinator node.
  Listings show them as `clusterId` and `coordinatorNode`. A restore fails for
  files from another cluster or an old topology.

## Retention of backups

| Setting | Default | Meaning |
| --- | --- | --- |
| `kahuna.backup_retention_max_chains` | `0` | Keep at most N chains. `0` = no limit. |
| `kahuna.backup_retention_max_age_seconds` | `0` | Delete chains older than this. `0` = no limit. |
| `kahuna.backup_retention_max_bytes` | `0` | Cap total backup bytes. `0` = no limit. |
| `kahuna.backup_gc_interval_seconds` | `3600` | Background reaper period. `0` disables it. |

GC runs after each backup and on the timer. It deletes whole chains only and
never strands a leaf. The response has `bytesReclaimed`, `retentionDeletions`
(with a reason for each backup), and `orphanReclamations` (files in the backup
directory that no manifest names). Always preview first, and ask before a real
run:

```bash
curl -sX POST 'http://localhost:5095/v1/backups/gc?dryRun=true' -H "Authorization: Bearer $TOKEN"
```

Disk planning: retained WAL is about `pitr_window_seconds` times write
throughput, plus the base images that overlap the window.

## Backup error codes

| Code | Name | HTTP | Meaning |
| --- | --- | --- | --- |
| `CADB0517` | `InsufficientPrivilege` | 403 | Not a superuser, or a remote caller with authentication off. |
| `CADB0700` | `BackupNotConfigured` | 503 | `kahuna.backup_dir` unset. |
| `CADB0701` | `BackupChainInvalid` | 422 | No full root, gap, broken link, or cycle. |
| `CADB0702` | `BackupNeedsFullBackup` | 409 | Reserved, not returned in practice. The server takes a full backup instead. |
| `CADB0703` | `RestorePointOutOfWindow` | 422 | `targetTimeMs` outside chain coverage. |
| `CADB0704` | `RestoreFailed` | 500 | Failed during base copy or WAL replay. |
| `CADB0705` | `BackupParentMissing` | 404 | `parentBackupId` does not exist. |
| `CADB0706` | `BackupCorruptArtifact` | 422 | Artifact missing, truncated, extra, duplicated, or bad digest. |
| `CADB0707` | `RestoreTargetConflict` | 409 | Target outside `restore_root`, through a symbolic link, or over a protected path. |
| `CADB0708` | `BackupExactCheckpointUnavailable` | 409 | Backend cannot cut an exact checkpoint there. |
| `CADB0709` | `BackupUnsupportedFormat` | 422 | Legacy or unsupported manifest format. |
| `CADB070A` | `BackupRetryableLeadershipLoss` | 503 | Leader lost. Nothing durable applied. Retry. |
| `CADB070B` | `BackupCancelled` | 499 | Caller cancelled. Retryable. |
| `CADB070C` | `RemoteRestoreDisabled` | 403 | No `kahuna.restore_root`, and `kahuna.allow_unconfined_remote_restore` is `false`. |
| `CADB070D` | `BackupTopologyChanged` | 503 | Topology changed. Nothing published. Retry. |
| `CADB070E` | `BackupNotCoordinator` | 421 | Coordinated backup, or an incremental whose fallback must be coordinated, sent to a non-coordinator. |
| `CADB070F` | `BackupInsecureRoot` | 500 | `backup_dir` is a symlink or group/world writable. |
| `CADB0710` | `PitrBootstrapFailed` | 500 | A joining node could not seed itself from the chain. It refuses to start. |

Retryable on the same node: `CADB070A`, `CADB070B`, `CADB070D`. After `CADB070E`, send
the same request to the coordinator. The rest need an operator decision.

## WAL crash recovery basics

- Every committed change goes through a per-partition Raft log (Kommander),
  then into the key/value store (Kahuna). RocksDB backs both by default.
  `kahuna.storage` and `kahuna.wal_storage` can select another engine, such as
  Solarium.
- At startup each partition replays the committed entries that the KV store
  does not have yet. An entry that did not commit is not applied. It stays in
  the log until the partition leader commits or replaces it.
- The databases open only after every partition finishes its restore.
- Restart time grows with the entries to replay. The node log has a
  `KeyValueRestorer` line per partition, and its `replayed` count shows the
  size of the replay.
- A transaction that never committed never appears as committed. A committed
  distributed transaction finishes through its durable decision record, even
  after a leader change.
- About 30 seconds after the first write since the last checkpoint, the
  partition leader writes a checkpoint entry. Older log entries can then be
  compacted, so recovery time stays bounded.
- You do nothing for crash recovery. Never delete or edit the `kv` or `wal`
  directories under `data_dir`.
- WAL replay restores the last committed state. To go back in time, or to
  rebuild a lost disk, use a backup.
