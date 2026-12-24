# codEx

[![upstream](https://img.shields.io/github/v/release/openai/codex?style=flat-square&label=upstream&color=412991&logo=github&logoColor=white)](https://github.com/openai/codex/releases/latest)
[![release](https://img.shields.io/github/v/release/NIyueeE/codEx?style=flat-square&label=release&color=2ea44f)](https://github.com/NIyueeE/codEx/releases/latest)
[![license](https://img.shields.io/badge/license-Apache--2.0-003478?style=flat-square)](LICENSE)
[![platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20Windows-0078D6?style=flat-square&logo=linux&logoColor=white)](https://github.com/NIyueeE/codEx/releases/latest)
[![patch queue](https://img.shields.io/badge/patch%20queue-7%20modules-6f42c1?style=flat-square)](#patch-queue-model)
[![CI](https://img.shields.io/github/actions/workflow/status/NIyueeE/codEx/blocking-ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/NIyueeE/codEx/actions/workflows/blocking-ci.yml)

codEx is a community fork of [openai/codex](https://github.com/openai/codex)
aimed at standalone Linux and Windows users. It has fewer moving parts, no
phone-home update checks, and a built-in `codex update` that downloads
verified binaries from this fork's releases.

This repository follows a **patch-queue model**: it stores only the fork's
changes as a `git format-patch` series, plus the scripts that rebuild a full
codex tree from an upstream tag. The code itself lives upstream; `BASE_TAG`
pins the upstream tag the current patch queue applies to (currently
`rust-v0.180.0`).

## Installing from a release

Standalone Linux users can install or update codEx with the installer:

```sh
curl -fsSL https://raw.githubusercontent.com/NIyueeE/codEx/main/install.sh | sh
```

The installer resolves the latest fork release, downloads
`codex-<target>.tar.gz` plus its published sha256 checksum, verifies the
checksum before touching anything, and installs into the standalone layout
under `~/.codex/packages/standalone/releases/<version>-<target>/` so
`codex update` keeps working afterwards. It then links `codex` into
`~/.local/bin` (or `CODEX_INSTALL_DIR`).

The archive is the same canonical package upstream publishes: a
`codex-package.json` manifest next to `bin/`, `codex-path/rg`, and
`codex-resources/`. `bin/` carries the `codex` entrypoint plus the
`codex-code-mode-host` and `codex-exec-server` helpers, and
`codex-resources/` carries the sandbox helper for the platform (`bwrap` on
Linux, `codex-command-runner` and `codex-windows-sandbox-setup` on Windows).
That layout is what `InstallContext` recognizes and what
`codex app-server daemon` copies when it installs the shared background
server.

The installer creates only the CLI package. The shared background server's
own package under `~/.codex/packages/app-server-daemon/` is created by the
first `codex` launch, which copies the CLI package; it is not a separate
release asset, so seeing only `packages/standalone/` before that first launch
is expected.

If `codex` exits with `the CLI package version does not match its executable`,
the install's manifest is out of sync with the binary (older `codex update`
releases replaced only the binary). Re-run the installer once; it replaces the
whole release directory. Releases up to and including `0.164.0` still ship the
binary-only updater, so install `0.174.0` or later with the installer once;
after that, `codex update` keeps the package complete.

Windows users install from the release archive directly:

1. Download `codex-x86_64-pc-windows-msvc.tar.gz` and its `.sha256` from the
   latest fork release.
2. Verify the digest before unpacking. In PowerShell:
   `Get-FileHash codex-x86_64-pc-windows-msvc.tar.gz -Algorithm SHA256`, and
   compare it with the value published next to the asset.
3. Unpack so that `releases/<version>-x86_64-pc-windows-msvc/` holds this
   build and `current` points at it. The layout is
   `~/.codex/packages/standalone/releases/<version>-<target>/`, with `current`
   selecting one of them.
4. Run `codex --version`. It must report the version you just installed.

Do this by hand when an update does not finish. The swap is staged beside the
install and handed to a detached copy of the new binary; if that process dies
before it completes, the update does not complete either, and the steps above
are the way out.

### Upgrading from 0.155.1 or older

Releases up to and including `0.155.1` shipped a flat archive (a bare `codex`
plus `bwrap`). Such an install cannot move to the package layout with
`codex update`: the old binary looks for `codex` at the archive root and
rejects the new package with `release archive is missing codex or bwrap`.

Re-run the installer once instead: it replaces the flat release directory
with a package release directory and repoints `current`, after which
`codex update` works normally:

```sh
curl -fsSL https://raw.githubusercontent.com/NIyueeE/codEx/main/install.sh | sh
```

Environment overrides:

- `CODEX_RELEASE`: version to install, e.g. `0.180.0` (default: `latest`)
- `CODEX_INSTALL_DIR`: directory for the `codex` symlink (default: `~/.local/bin`)
- `CODEX_HOME`: codex home (default: `~/.codex`)

## What changes versus upstream

codEx keeps the upstream `codex` binary name and configuration format, so
existing setups keep working. What changes is everything around the binary:

- **Rollback**: `/rewind` undoes conversation turns and/or workspace file
  changes without git.
- **Input**: Esc no longer interrupts by accident; a double press stops a
  running reply.
- **Updates**: `codex update` is a pure-Rust downloader with checksum
  verification; no `curl | sh`, npm, or brew.
- **Privacy**: no update checks or announcement fetches on startup by default.
- **Search endpoint**: standalone Search & Fetch can use a different base URL
  and API key from the model provider.
- **Headless only**: the closed-source Desktop app, its launcher
  (`codex app`), the `codex://` handoff, the Codex Cloud browser, the
  remote-control relay, and the remote plugin marketplace are all removed.
  codEx is TUI/CLI only; no GUI, no vendor relay.
- **Distribution**: canonical Codex packages for Linux and Windows (the same
  `codex-package.json` layout upstream publishes), no macOS/app-server bundles.
- **Identity**: the CLI and TUI brand themselves as codEx, and
  `codex --version` points at this fork's repository.

### `/rewind`: roll back conversation and workspace files

`/rewind` undoes a conversation turn and/or the file changes that turn made,
without needing git.

**Usage**: type `/rewind`, then choose a scope:

1. **Files and conversation**: pick a past message in the transcript; the chat
   is rewound to just before that message (the conversation is truncated there
   in place, prompt restored into the composer) and the workspace files are
   restored to the snapshot taken right before that message. A confirmation
   shows how many files would be restored and deleted before anything is
   applied; if no matching snapshot exists, the conversation still rewinds
   without touching files.
2. **Conversation only**: pick a past message in the transcript and rewind the
   chat to just before it; files are left untouched.
3. **Files only**: pick a numbered snapshot; a confirmation shows how many
   files would be restored and deleted before the workspace is touched.

Both conversation scopes reuse the transcript picker (the same full-history
view the old double-Esc backtrack used): the newest user message starts
highlighted, **Left** steps to older messages, **Right** steps newer,
**Enter** confirms the rewind, and **Esc** cancels it.

**How snapshots work**:

- Before each main-thread user turn is submitted, the TUI snapshots the
  workspace into `~/.codex/snapshots/<workspace-hash>/threads/<conversation>/<turn>/`
  (or `$CODEX_HOME/snapshots/...`). Each conversation owns an independent
  snapshot chain, so conversations never evict each other's snapshots and the
  numbering always matches the picker's transcript ordinals.
  Side-conversation messages and pending steer edits don't create snapshots.
  Each snapshot contains a `manifest.json` (relative path, size, mtime,
  per-path permission mode, and content object id for every file, plus a
  prompt excerpt, a full-prompt hash for exact message matching, the
  snapshot-time `.gitignore` setting, the capture timestamp, and raw path
  bytes for non-UTF-8 file names) and a small `meta.json` sidecar used by the
  pickers, so opening a picker does not parse every retained file list.
- Storage is a small **content-addressed store**: each unique file content is
  streamed once into `objects/` (hashed and copied in one pass) and snapshot
  manifests reference those objects directly; v4 snapshots do not materialize
  a per-snapshot `files/` tree, while legacy v2/v3 snapshots that used one
  remain restorable. Unchanged files reuse the previous snapshot's object
  without being re-read, and identical content from any earlier turn is never
  stored twice. Same-size, same-mtime changes close to the snapshot's capture
  time are verified by content hash (racy-timestamp protection) instead of
  being trusted blindly. A conversation's first snapshot also seeds object
  reuse from the newest snapshot of any conversation in the same workspace, so
  resumed and forked conversations stay cheap; its change count still reports
  all captured files because that seed is not its own previous state.
- The walk skips `.git` directories (root and nested) at traversal time and,
  by default, respects `.gitignore` files.
- The most recent **100 snapshots per conversation** are kept by default
  (configurable via `rewind_max_snapshots`); each snapshot prunes only its own
  conversation chain, and interrupted (manifest-less) snapshot directories are
  cleaned up. Objects from pruned snapshots are queued in `gc-pending.json`
  and garbage-collected in batches, so an ordinary turn never scans every
  retained manifest. Corrupt or unsupported-version manifests pause object
  collection rather than destroying objects that may still be referenced.
- Unreadable files are skipped instead of failing the whole snapshot; the
  skipped paths are recorded in the manifest, surfaced in the transcript, and
  left untouched by a later restore. A snapshot that fails outright is also
  shown in the transcript rather than only logged. Pruning and garbage
  collection are best effort and never turn an already-written snapshot into
  a reported failure.
- Restore copies snapshot objects back over the workspace and deletes files
  that were created after the snapshot. Files whose size, mtime, and per-path
  mode already match are left alone. The delete set uses the snapshot-time
  `.gitignore` setting against the current workspace's `.gitignore` rules, and
  deletions are skipped if `.gitignore` contents changed since the snapshot (a
  newly un-ignored path was invisible at snapshot time and must not be
  deleted). The confirmation preview and actual restore always agree.
  Restored files keep their original mtime and permission mode, and the
  timestamp is applied to the temporary file before the final mode so later
  snapshots stay cheap even for read-only files.
- Before anything is touched, a restore is preflighted: a missing content
  object, an unsafe recorded path or object id, a directory in the way, or a
  symbolic link above a target aborts it without modifying anything (ancestor
  checks are memoized per directory). A symbolic link or other non-regular
  file at a target path is replaced by the restored regular file (never
  written through), and restore writes go through a temporary file excluded
  from snapshot walks and renamed atomically into place after the mode is
  applied.
- The **Files only** picker lists snapshots from all conversations (each
  labeled with a short conversation id and its per-turn change count), and
  file restore is refused while a task is running or a side conversation is
  active. Every restore is preceded by a dry-run preview that reports the
  files that would be restored and deleted (and is skipped entirely when
  nothing would change); preview computes both counts in a single workspace
  walk. When a conversation rewind has to search other conversations for the
  matching snapshot, ambiguous matches (the same prompt in more than one
  conversation) decline to restore files rather than guessing.

**Configuration** (`config.toml` under the codEx data directory):

| Field | Default | Description |
| --- | --- | --- |
| `rewind_enabled` | `true` | Master switch for `/rewind`. When `false`, the command is disabled and no snapshots are taken. |
| `rewind_respect_gitignore` | `true` | When `true`, snapshots skip `.gitignore`-matched files (and always skip `.git`); set to `false` to snapshot every file. |
| `rewind_max_snapshots` | `100` | How many file snapshots are retained per conversation (`1`-`10000`). Older snapshots are pruned. |

Example:

```toml
rewind_enabled = true            # master switch
rewind_respect_gitignore = true  # respect .gitignore when snapshotting
rewind_max_snapshots = 200       # keep 200 snapshots per conversation
```

**Limitations**:

- Snapshot capture is best effort: a failed capture is surfaced in the
  transcript and the turn continues, so a conversation rewind may have no
  matching file state.
- A workspace that cannot be captured within the bound is left without a
  snapshot for that turn. The transcript says so once and the capture is not
  retried for the rest of that workspace; changing to a different working
  directory gives the new workspace its own chance. `/rewind` still reverts
  the conversation but not the files for the skipped turn.
- Snapshots treat a file as unchanged when its size and modification time
  match the previous snapshot, except that files touched close to the
  snapshot's capture time are verified by content hash. Content changes that
  deliberately preserve an old size and mtime (for example `touch -r`) are
  not detected. The capture runs on its own thread and the input path waits
  for it only up to a fixed bound, so it still reflects the state before the
  turn's file writes whenever it finishes in time, which is every workspace of
  ordinary size, without the interface freezing while a large tree is walked.
- Restore overwrites the current contents of affected files and deletes files
  that were created after the snapshot; edits made after the snapshot are not
  preserved.
- Shell commands can change databases, services, network resources, git
  state, or files outside the active directory; rewind does not reverse those
  side effects, and other processes can edit the workspace between capture
  and restore.
- Snapshots contain the full contents of captured files (excluding
  `.gitignore`-matched paths by default) and are stored under the codEx data
  directory; treat them like source code, not as secret-free metadata.
- Rewind is a convenience for revising recent work, not a replacement for git
  commits or backups.

### Separate model and web-search endpoints

The built-in Search & Fetch tool (`web.run`) normally posts to
`{base_url}/alpha/search` with the model provider's credentials. A provider
can send those requests to a different endpoint and API key:

```toml
[model_providers.example]
base_url = "https://model.example/v1"
env_key = "MODEL_API_KEY"
supports_standalone_web_search = true

# Optional: use a different Search & Fetch endpoint and credential.
web_search_base_url = "https://api.deepseek.com"
web_search_env_key = "DEEPSEEK_API_KEY"
# Or, for programmatic setups (takes precedence over web_search_env_key):
# web_search_bearer_token = "..."
```

Codex appends `alpha/search` to `web_search_base_url` and still speaks the
native Search & Fetch protocol; this is the endpoint used by DeepSeek's Codex
integration. DeepSeek's separate raw Search and Fetch APIs at
`/v1/tools/search` and `/v1/tools/fetch` are not called by Codex. Setting
`web_search_base_url`, `web_search_env_key`, or `web_search_bearer_token` also
enables the standalone web tool. Without any of these fields, search keeps
sharing `base_url` and the model provider's credentials, as upstream does.
Gateway OAuth providers must keep `web_search_base_url` on the gateway's
origin unless they also set `web_search_env_key` or
`web_search_bearer_token`; this avoids sending gateway credentials to a
different host.

### Esc: single press does nothing, double press stops the reply

- A single Esc does nothing. While a reply is running, the **first Esc** shows
  a footer hint ("esc again to stop reply") and arms a **400 ms** window; a
  **second Esc** inside that window interrupts the turn (pending steers are
  submitted first, like the old behavior).
- Esc still works as before in modals, popups, the `?` shortcut overlay,
  history search, bash-mode prompts, vim-insert mode, and the
  request-user-input panel.
- The `chat.interrupt_turn` keybinding is **unbound by default** (you can bind
  it again in `/keymap`; modal views honor it), and the old "Esc-Esc to edit
  previous message" backtrack was removed from the main UI; `/rewind` now
  reuses its transcript picker for message selection.
- The same rule holds in the fullscreen transcript (`tui.fullscreen_transcript`,
  on by default): Esc does not arm backlog browsing there either. With no reply
  running, it only returns a paused viewport to the latest entry.

### `codex update`: pure-Rust self-update

- `codex update` no longer shells out to `curl | sh`, npm, or brew. It is a
  self-contained Rust implementation:
  1. Maps the host architecture to the fork's release target
     (`x86_64-unknown-linux-musl` or `x86_64-pc-windows-msvc`).
  2. Downloads `codex-<target>.tar.gz` and its `.sha256` asset from this
     fork's latest GitHub release.
  3. Verifies the sha256 checksum **before** touching anything.
  4. Reads the archive's `codex-package.json`, checks that the package is
     complete for this target, then installs the **complete package** into its
     own `releases/<version>-<target>/` directory and repoints `current` at it,
     dropping the release it replaces: helper binaries and resources first, the
     `codex` entrypoint next, and the manifest last, keeping a `.old` backup
     during the binary swap. Keeping the manifest in sync with the executable
     is what lets `codex app-server daemon` install the shared background
     server from this package. An archive without a manifest is rejected with a
     pointer to a fresh `install.sh` run, which performs the one-time move to
     the package layout.
- Because the archive is built by the fork's release workflow, the new
  binary's embedded bwrap digest always matches the new bwrap it ships with.
- Windows cannot replace a running executable, so the update is staged beside
  the install and handed to a detached copy of the new binary. That helper
  waits for codEx to exit, swaps the complete package, and reports the finished
  update; run codEx again to start it.
- Non-standalone installs (npm/brew/...) get a message pointing at the fork
  releases for manual download.
- The background daemon never installs from a remote script either: its updater
  loop only supervises the managed install and re-executes when an external
  update replaced the binary, and `codex app-server daemon update` requires
  `--from-cli`, which copies and pins **this CLI's own package** instead of
  fetching upstream's installer.

### No update chatter, no announcements

- `check_for_update_on_startup` now defaults to **`false`**: the TUI does not
  phone home on startup. Set it to `true` in `config.toml` to opt in.
- The startup **announcement fetch** (remote `announcement_tip.toml`) was
  removed entirely; only the local random tooltips remain.
- Update banners/notices, when enabled, point at this fork's releases and tell
  you to run `codex update`.

### Headless only: no closed-source surfaces

codEx is built for headless, self-hosted use in TUI and CLI. Every entry point
that pulled in OpenAI's closed-source products or vendor-run services is
removed, not merely disabled:

- **`codex app` and the Desktop launcher.** The subcommand, its
  `AppCommand`, and the `desktop_app/` downloader are gone. On macOS it used to
  fetch a closed-source `.dmg`; on Windows it opened a vendor install page.
- **`/app` and the `codex://` handoff.** The slash command, its `AppEvent`,
  and the platform launchers (including the PowerShell path that queried the
  `OpenAI.Codex` AppX package) are gone, so the TUI can no longer deep-link
  into the Desktop app.
- **Desktop probes in `codex doctor`.** The `desktop` module, the appcast and
  Windows Store update feeds, and the Sparkle-staging inspection are removed;
  `doctor` no longer contacts `persistent.oaistatic.com`.
- **Desktop-app tooltips.** Startup tips no longer advertise the Desktop app
  on any platform; only upstream's local tooltips remain.
- **`codex cloud`** (Codex Cloud task browser) and **`codex remote-control`**
  plus the daemon's `enable-remote-control` / `disable-remote-control` toggles,
  which paired a local daemon with the vendor relay, are gone.
- **The remote plugin marketplace** (`openai-curated-remote`, served from the
  chatgpt.com backend) is refused. Local and Git marketplaces still work.

Kept on purpose: the model/API backend the agent actually talks to, and the
Windows sandbox plumbing, which references vendor package identities only to
authorize sandbox IPC on the same machine.

### Branding

- `codex --version` prints
  `codEx 0.180.0 (codEx fork, https://github.com/NIyueeE/codEx)`; the status
  bar shows `codEx <version>`.
- The TUI welcome screen, session header, and status header display `codEx`;
  tips reference `codEx` as well.
- The version number itself **matches the upstream base tag** (e.g. `0.180.0`),
  so version parsing stays plain semver and fork release tags stay clean.

### Release & CI (Linux CI + Windows check)

- **Release matrix**: `x86_64-unknown-linux-musl` and
  `x86_64-pc-windows-msvc` (upstream ships macOS/ARM64/app-server bundles;
  this fork does not). Each release publishes two assets per target:
  - `codex-x86_64-unknown-linux-musl.tar.gz` (a canonical Codex package:
    `codex-package.json`, `bin/`, `codex-path/rg`, `codex-resources/`)
  - `codex-x86_64-unknown-linux-musl.tar.gz.sha256`
  - `codex-x86_64-pc-windows-msvc.tar.gz` (the same layout with `.exe`
    entrypoints and the Windows sandbox helpers under `codex-resources/`)
  - `codex-x86_64-pc-windows-msvc.tar.gz.sha256`
- **CI** is plain Cargo on hosted runners, tiered by whether a check needs
  the patch queue applied: `blocking-ci.yml` runs the light gate on every PR
  and push to `main`; `postmerge-ci.yml` runs the heavy gate after a merge.
  Heavy checks also run on dispatch or from a `**full-ci**` branch. The fork
  keeps upstream's workflow names and narrows their content to Linux + Windows.

  | Gate | Workflow | Runs | Contains |
  | --- | --- | --- | --- |
  | Light | `repo-checks.yml` | every PR, every push to `main` | patch-queue layout, README ASCII, README.zh typography, shellcheck |
  | Light | `blob-size-policy.yml` | every PR | changed-blob budget (upstream's policy) |
  | Light | `codespell.yml` | every PR | spelling |
  | Heavy | `rust-ci.yml` | post-merge, on dispatch, and from a `**full-ci**` branch | queue integrity + export-drift check, package/installer suites, TUI/core boundary, `cargo check` on the CLI/TUI/core compile surface, config-schema fixture, `cargo fmt --check` (cargo-deny runs as its own job) |
  | Heavy | `rust-ci-full.yml` | post-merge, on dispatch, and from a `**full-ci**` branch | `cargo build --release --bin codex`, `codex-tui` full suite, `codex-core` unit tests, Windows check |
  | Heavy | `cargo-deny.yml` | post-merge, on dispatch | licence, ban, and advisory drift |

  `blocking-ci.yml` aggregates the light gate and reports the single required
  status; `postmerge-ci.yml` aggregates the heavy gate. The sandbox-dependent
  core integration suite (`suite::*`) and V8-linked `code_mode_host::*` tests
  need prerequisites that hosted CI does not provide and are excluded from
  the core unit-test run, mirroring upstream's own self-hosted-runner setup.
- The workflows bootstrap the tree when it is missing, so they work both in a
  full checkout and in this slim repo: bootstrap first, then build, test, and
  release inside `tree/`.

### Local gates (the same commands, before the remote sees them)

`scripts/gates.sh` is the single gate runner. Both the local git hooks and CI
call it, so a local pass is a CI pass rather than a parallel reimplementation:

```sh
bash scripts/gates.sh light # no patch list, no bootstrap: seconds
bash scripts/bootstrap.sh   # once; the tree gates need the sources applied
bash scripts/gates.sh tree  # queue integrity + compile surface
bash scripts/gates.sh full  # release build + TUI/core suites
bash scripts/gates.sh heavy # tree + full: what CI runs post-merge
bash scripts/gates.sh all   # light + heavy
```

Install the hooks so `git commit` runs the light gate and `git push` adds the
heavy one. The local tier runs first, so most problems never reach remote
CI:

```sh
pip install pre-commit
pre-commit install                        # commit hook: the light gate
pre-commit install --hook-type pre-push   # push hook: the heavy gate
```

`scripts/gates.sh` also auto-detects the tree, so it works from the slim repo,
from `update-work/` during an upgrade, and from a full checkout without a flag.
Both tiers can be sliced when a specific check matters (`--only`/`--skip`, with
the ids listed in the script header), which is how the CI workflows select
their jobs.

### Patch-queue model

The fork's delta is organized as **one patch per feature module** (not one per
commit):

| Piece | Purpose |
| --- | --- |
| `BASE_TAG` | upstream tag the patch queue applies to (e.g. `rust-v0.180.0`) |
| `patches/` | one `git format-patch` per feature module, in fixed order |
| `scripts/patch-modules.conf` | the module manifest: order, subjects, and file ownership |
| `scripts/check-patch-modules.sh` | machine-checks the manifest against the tree and `patches/` |
| `scripts/bootstrap.sh` | sparse-clone `openai/codex@BASE_TAG` and `git am` the patches |
| `scripts/update.sh` | upgrade to a new upstream tag (apply, CI-equivalent checks, regen) |
| `scripts/gen-patches.sh` | regenerate `patches/` from the tree history; refuses to export a layout that violates the manifest |
| `scripts/gates.sh` | the single gate runner (`light` / `tree` / `full` / `heavy` / `all`) that the git hooks and CI both call |
| `scripts/asciicheck.py`, `scripts/check_blob_size.py` | upstream's README and blob-budget checkers, carried byte-identically so the light gate needs no bootstrapped tree |

The queue covers **only the fork's changes to upstream's compile-time
sources**, so every module owns files under `codex-rs/` and nothing else. The
fork's own infrastructure (`scripts/`, `.github/`, `install.sh`, the READMEs,
`AGENTS.md`) lives at the root of this repository as ordinary fork files and
never goes through the queue: the bootstrapped tree is a scratch build
directory that nothing publishes, and duplicating those files into it only
created drift.

The seven modules are `infra` (workspace lockfile and cargo config),
`rollback` (`/rewind`), `updates` (pure-Rust self-update), `input` (double-Esc
interrupt), `privacy` (no startup network chatter), `identity` (branding), and
`search` (separate web-search endpoint and credentials).
Every file changed by the fork is owned by exactly one module;
`check-patch-modules.sh` enforces the partition at export time (gen-patches),
during upgrades (update.sh), in CI (rust-ci), and locally (`gates.sh tree`).

Workflow: a **new feature** adds a section to `patch-modules.conf` and a
matching commit in the bootstrapped tree; a **change to an existing feature**
is rebased/folded into that module's commit. Hand-editing `patches/` is
rejected by the checker.

`bootstrap.sh` + `git am` produce the buildable codEx tree; the CI and release
workflows do exactly that before building. The clone is sparse: the tree
carries only `codex-rs/`, `scripts/`, `.github/scripts/`,
`.github/actions/setup-msvc-env/`, `third_party/`, and `.cargo/`, which is
everything the build, the gates, and the release packaging read. Upstream's
Bazel configuration, Python SDK, npm package, and macOS signing stay out.
See [Building](#building-from-this-repository) and
[Upgrading](#upgrading-to-a-new-upstream-tag) below.

## Building from this repository

The slim repository has no `codex-rs/` checked in, so build from a
bootstrapped tree:

```sh
bash scripts/bootstrap.sh        # clones openai/codex@BASE_TAG into tree/ and applies patches/
cd tree/codex-rs
cargo build --release --bin codex
```

If you happen to have a full-tree checkout (with `codex-rs/` present), build
directly:

```sh
cd codex-rs
cargo build --release --bin codex
```

## Upgrading to a new upstream tag

```sh
bash scripts/update.sh rust-v0.180.0
```

`update.sh` clones the new tag into `update-work/`, applies the patch queue
with `git am --3way`, then runs the same checks as CI (build, `cargo fmt
--check`, and the `codex-tui`/`codex-core` nextest runs) from the `codex-rs`
workspace. It accepts the tag with or without the `rust-v` prefix
(`rust-v0.180.0` or `0.180.0`). If a patch conflicts, resolve it in
`update-work/` (`git am --continue`), then regenerate with
`bash scripts/gen-patches.sh rust-v0.180.0` from inside the bootstrapped tree
(the slim repo has no upstream history, so the script refuses to run there).
The patch queue never changes version numbers; fork releases keep the
upstream semver and are tagged `rust-v<version>` (for example
`rust-v0.180.0`), and the release workflow publishes
`codex-<target>.tar.gz` + sha256 checksums.

## License

The fork retains the upstream license (Apache-2.0). See `LICENSE`.
