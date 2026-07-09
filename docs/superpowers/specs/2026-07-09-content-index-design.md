# Content Index + Manifest Bridge — Design Spec

- **Date:** 2026-07-09
- **Status:** Approved for planning
- **Author:** Wesley Lima
- **Scope:** First sub-project of the larger *content-addressed re-seeding* effort.

## 1. Context & motivation

BitTorrent couples a file's identity to a specific torrent. In v1, piece hashes
span file boundaries and piece size varies per torrent, so the same file inside
two different torrents hashes differently — you cannot recognize "the same file"
across swarms, and you cannot serve bytes you hold unless you are a member of the
exact swarm that wants them.

The larger goal is **content resilience**: keep a torrent's content alive and
fetchable even when the people who hold the bytes have (a) discarded the
`.torrent` itself and (b) moved or renamed the files on disk. That requires
identifying content by its bytes, not by path or swarm membership, plus a living
local index of "what content do I hold, and where is it right now" that survives
renames and moves.

The full system is five components in dependency order:

1. **Content index** — persistent, move/rename-resilient map `content_id → file on disk`.
2. **Torrent→content manifest** — map a torrent's files to their `content_id`s.
3. **Discovery** — announce and look up who holds a `content_id` (IPv8 overlay).
4. **Transport** — move verified bytes from holder to requester.
5. **Resurrection glue** — when a download stalls on a dying swarm, walk its
   missing files → `content_id`s → discovery → transport → verify → write.

**This spec covers components 1 and 2 only.** They are entirely local, have no
network surface, and are fully testable in isolation. Discovery, transport, and
resurrection (3–5) are deliberately deferred to a follow-up spec; this spec only
builds the data structures and hooks they will consume.

## 2. Goals & non-goals

### Goals

- A persistent index mapping `content_id → {current path, size, verification data}`
  for files in **opt-in library folders**, kept fresh as files move/rename.
- `content_id` is the **BEP52 per-file Merkle root**, byte-identical to what a
  standard v2 client publishes (basis of cross-client matching).
- A manifest bridge that resolves a torrent's files to their `content_id`s:
  natively for v2/hybrid torrents, and from local bytes for content Tribler
  itself downloaded (v1 included).
- A clean public API (`locate`, `read_block`, `manifest_for`, availability
  callbacks) for the future networked layer to consume.
- Freshness via an authoritative periodic reconciler on all platforms, plus a
  Linux `inotify` event fast-path, both behind one strategy seam.

### Non-goals (this spec)

- No announce/discovery, no peer messaging, no bulk transport, no resurrection.
- No resurrection of **legacy v1 torrents** from the wild. Reach is tier 2:
  content Tribler indexed + v2/hybrid torrents. A v1-only torrent Tribler
  downloads is indexed locally (tier 1) but is not remotely resurrectable,
  because a remote peer with only v1 metadata cannot derive the per-file roots.
- No `watchdog` dependency and no macOS/Windows event watcher yet; those
  platforms use the reconciler until a `watchdog` strategy is added later.
- No content-defined chunking (FastCDC). It would break BEP52 compatibility and
  therefore tier-2 matching; explicitly ruled out.

## 3. Key decisions (settled)

- **Content address = BEP52 per-file v2 Merkle root** (16 KiB leaves). Reuses
  Tribler's existing v2 hashing and interoperates with standard v2 clients.
- **Index scope = opt-in library folders.** The user points Tribler at folders
  to treat as a content library; Tribler scans and rescans them. Opt-in bounds
  privacy exposure and covers the "moved the files" scenario as long as the file
  stays within a watched tree.
- **Freshness = periodic reconciler (authoritative, all platforms) + Linux
  `inotify` fast-path (latency + free rename tracking), behind a `FreshnessStrategy`
  seam.** Events are a lossy optimization, never the source of truth.
- **(A) Separate `content.db`** (its own Pony-ORM store), not `metadata.db`.
  `metadata.db` holds signed, gossiped `TorrentMetadata`; the content index holds
  private local absolute paths that must never leak into gossip. A physically
  separate database makes that boundary impossible to cross by accident.
- **(B) Store `piece_layer` by default**, with a "root-only" knob for constrained
  nodes. `piece_length` is chosen to target a bounded piece count, keeping the
  layer to roughly ≤64 KiB per file.
- **(C) Proposed: the one-module `inotify_simple` dependency** for the Linux
  watcher rather than hand-rolled `ctypes`, to avoid struct-parsing bugs. This is
  the **only new dependency** introduced by this spec, so it is called out for
  explicit confirmation at review (see §13); trivially swappable for zero-dep
  `ctypes` if rejected.

## 4. Architecture & module layout

New package `src/tribler/core/content_index/`, mirroring the existing
`watch_folder/` and `content_discovery/` packages:

```
src/tribler/core/content_index/
  store.py                    # Pony-ORM store + entities (content.db)
  hashing.py                  # content_id derivation (reuses libtorrent)
  manager.py                  # ContentIndexManager: owns store, drives freshness, public API
  freshness/
    strategy.py               # FreshnessStrategy interface + shared change-apply queue
    reconciler.py             # periodic authoritative scan (all platforms)
    inotify_watcher.py        # Linux event fast-path (inotify_simple)
```

Wiring:

- Component launcher in `src/tribler/core/components.py` (follows the existing
  launcher pattern, e.g. `WatchFolder`).
- Config keys in `src/tribler/tribler_config.py`, following the `watch_folder`
  block: `content_index/enabled` (default `False`), `content_index/library_dirs`
  (list), `content_index/scan_interval` (seconds; longer than watch_folder's 10 s
  because hashing is I/O-heavy — proposed default 300 s, and a longer safety-net
  interval on Linux where inotify carries liveness), `content_index/store_piece_layers`
  (bool, default `True` — decision B knob).
- Attached to the `Session` alongside other managers.

**Reference patterns to follow:** `src/tribler/core/database/store.py`
(`MetadataStore` — Pony-ORM store shape), `src/tribler/core/database/orm_bindings/`
(entity binding style), `src/tribler/core/watch_folder/manager.py`
(`TaskManager.register_task` periodic pattern), `src/tribler/core/components.py`
(launcher registration), `src/tribler/tribler_config.py` (config block shape).

## 5. Data model

Primary entity `IndexedFile`:

| field           | type      | notes                                                    |
|-----------------|-----------|----------------------------------------------------------|
| `path`          | str       | absolute, unique — identity of a file on disk            |
| `content_id`    | bytes(32) | BEP52 v2 file root — **indexed** (the content key)       |
| `size`          | int       | bytes                                                    |
| `mtime`         | float     | with `size`, the cheap skip-fingerprint                  |
| `piece_length`  | int       | piece size used for `piece_layer`                        |
| `piece_layer`   | bytes     | concatenated 32-byte piece hashes; nullable (root-only)  |
| `state`         | enum      | `present` / `missing` / `error`                          |
| `library_dir`   | str       | which watched root it belongs to (scoped removal)        |
| `verified_at`   | float     | last time bytes were confirmed against the root          |

- Lookup "do I hold X" = index scan on `content_id where state = present`.
- The same `content_id` may map to multiple `path`s (duplicate files). Allowed;
  `locate()` returns the best present candidate (prefer most-recently-verified).

Secondary entity `LocalManifest`: maps `infohash → {file_index: content_id}`,
populated on download completion (see §8), so that v1 content Tribler downloaded
remains resolvable (tier 1). One row per (infohash, file_index).

Both entities live in a dedicated `content.db` (decision A), never serialized
into gossip.

## 6. content_id derivation (`hashing.py`)

**Reuse libtorrent; never reimplement the Merkle padding.** BEP52's leaf-padding
and tree-construction rules are subtle, and any deviation silently breaks
interoperability (our `content_id` would no longer equal a real v2 client's file
root, defeating tier-2 matching).

- **Arbitrary library file:** build a single-file `lt.file_storage`, a v2
  `lt.create_torrent`, and run `lt.set_piece_hashes` — the machinery already in
  `src/tribler/core/libtorrent/torrents.py::create_torrent_file`. Read the file's
  root hash and piece layer out of the resulting `torrent_info` / `create_torrent`.
  This guarantees a byte-identical `content_id`.
- **File from a v2/hybrid torrent:** skip hashing entirely — read the per-file
  root and piece layer directly from the torrent's metadata (`torrent_info`
  file roots / piece layers; see `TorrentDef` in
  `src/tribler/core/libtorrent/torrentdef.py`).
- **Execution:** hashing reads whole files and MUST run in an executor thread
  (as the existing create-torrent path does), never on the reactor. Concurrency
  is throttled (e.g. 1–2 concurrent hash jobs) to bound I/O impact.
- `piece_length` is chosen to target a bounded piece count so `piece_layer` stays
  small; it does not affect `content_id` (the root is piece-size-independent).

## 7. Freshness service (behind a `FreshnessStrategy` seam)

Both strategies funnel changes into **one serialized change-apply path** in the
manager (an asyncio queue drained one item at a time), so scans and events cannot
race; hashing is dispatched from there to the executor.

### Reconciler (authoritative, all platforms) — `reconciler.py`

- Registered via `TaskManager.register_task` on `content_index/scan_interval`.
- `os.scandir` walk of each library dir. For each file: `stat` for `(size, mtime)`.
  - Known path, `(size, mtime)` unchanged → skip (no re-hash).
  - New or changed → enqueue a hash job.
- **Move detection:** a known `content_id` whose `path` has vanished, plus an
  unknown file of matching `size`, triggers a hash of the candidate; if the root
  matches, update `path` in place (no new row). Otherwise the vanished file →
  `state = missing`.
- On Linux the reconciler still runs, at a long safety-net interval, because
  inotify carries liveness.

### inotify watcher (Linux fast-path) — `inotify_watcher.py`

- Uses `inotify_simple` (decision C). Watches each library dir; adds watches for
  new subdirectories on `IN_CREATE | IN_ISDIR` (inotify is not recursive).
- The inotify fd is integrated with the asyncio loop via `loop.add_reader`.
- Event handling:
  - `IN_MOVED_FROM` + `IN_MOVED_TO` (shared cookie) within watched trees →
    **free path update, zero re-hash** (the headline win: a pure rename does not
    change bytes).
  - `IN_MOVED_FROM` with no matching `IN_MOVED_TO` (moved out of tree) → `missing`.
  - `IN_MOVED_TO` / `IN_CLOSE_WRITE` for a new file → debounced hash
    (`IN_CLOSE_WRITE` is the clean "writer finished" signal; debounce guards
    against hashing a half-written file).
  - `IN_DELETE` / `IN_DELETE_SELF` → `missing`.
  - `IN_Q_OVERFLOW`, or `inotify_add_watch` failing with `ENOSPC`
    (`fs.inotify.max_user_watches` exhausted) → fall back to a targeted reconcile
    of the affected tree; log; never crash.

## 8. Manifest bridge

`resolve_manifest(tdef) → [(file_index, path_in_torrent, size, content_id | None)]`.

- **v2/hybrid `TorrentDef`:** `content_id` read natively per file from the torrent
  metadata.
- **v1-only `TorrentDef`:** `content_id` is `None` remotely. But when a v1 download
  **completes** into a watched library dir, the index hashes those files anyway,
  and we persist a `LocalManifest(infohash → {file_index: content_id})`. This is
  what makes tier-1 ("content Tribler indexed") resolvable.
- **Completion hook:** subscribe to `Download` completion (the torrent-finished
  alert path in `src/tribler/core/libtorrent/download_manager/download.py`) to
  populate `LocalManifest` and prompt indexing of the completed files.
- No network consumer in this spec — we are only building the data so the future
  resurrection layer can walk `infohash + file_index → content_id → locate()`.

## 9. Public API (`ContentIndexManager`)

The seam the networked layer will consume:

- `locate(content_id: bytes) -> LocatedFile | None` — current path + size if
  `present` and verified, else `None`.
- `read_block(content_id: bytes, block_index: int) -> bytes` — one verified 16 KiB
  block, checked against the stored `piece_layer` (recomputing leaves within the
  relevant piece from disk). On mismatch → mark `error`/`missing` and raise.
- `manifest_for(infohash: bytes) -> Manifest | None` — file_index → content_id for
  a known torrent (native or locally derived).
- Management: `add_library_dir(path)`, `remove_library_dir(path)`, `index_now(path)`.
- Availability callbacks: `on_content_available(content_id)` /
  `on_content_lost(content_id)` — wired but with no subscriber yet; the future
  announce layer plugs in here.

## 10. Error handling & edge cases

- Empty files, sub-16 KiB files, sparse files — covered by BEP52 tree rules; test
  explicitly.
- **TOCTOU:** file may change between `stat` and hash — re-`stat` at hash time and
  re-enqueue if `(size, mtime)` moved.
- Unreadable / permission-denied files → `state = error` + log; do not crash the
  scan.
- **Symlinks not followed by default** (avoid loops and duplicate indexing).
- **Do not index files backing an in-progress download** — coordinate with
  `DownloadManager` and index only on completion, to avoid hashing partial data.
- Library dir on a network mount → inotify may deliver nothing; the reconciler
  covers it. Optionally detect and warn.
- Very large libraries → throttle hash concurrency, persist progress via the
  `(size, mtime)` skip so indexing resumes across restarts.
- `content_id` (SHA-256) collisions assumed impossible.
- Privacy invariant: `content.db` is local-only; paths never leave the node in
  this spec.

## 11. Testing strategy

Follow existing test conventions (see `src/tribler/test_unit/core/watch_folder/test_manager.py`):

- **Hashing:** `content_id` cross-checked against `lt.create_torrent` over the same
  bytes; BEP52 edge sizes (empty, < 16 KiB, exactly one piece, multi-piece).
- **Reconciler:** temp dirs exercising create / move / rename / delete / modify →
  assert `IndexedFile` state transitions; verify the `(size, mtime)` skip avoids
  re-hashing; verify move detection updates `path` without a new row.
- **inotify watcher:** Linux-gated tests driving real filesystem ops in a tmpdir;
  `IN_MOVED_FROM`/`IN_MOVED_TO` correlation → path update with no re-hash; direct
  unit test of the overflow/ENOSPC fallback handler.
- **Manifest:** a v2/hybrid `TorrentDef` fixture → per-file `content_id`s match
  index hashing of the same bytes; a completed v1 download → `LocalManifest`
  populated.
- **API:** `locate` / `read_block` verified reads; `read_block` verification-failure
  path (corrupt a file → raises and marks `error`/`missing`).

## 12. Out of scope / future specs

- **Discovery** — announce/lookup of `content_id` holders over IPv8
  (`ContentDiscoveryCommunity` / DHT).
- **Transport** — bulk verified block transfer (IPv8 messages vs. an ephemeral
  synthesized libtorrent swarm).
- **Resurrection glue** — stalled-download detection → per-file content lookup →
  fetch → verify → write into the download's save path.
- **`watchdog` freshness strategy** — event fast-path for macOS/Windows.
- **Legacy v1 (tier 3)** — a network-shared `torrent → {file: content_id}` mapping
  to resurrect old v1 torrents.

## 13. Open items for review

- Confirm decision **(C)**: accept the `inotify_simple` dependency, or require
  zero-dep `ctypes`?
- Confirm the proposed default `content_index/scan_interval` (300 s) and the Linux
  safety-net interval.
