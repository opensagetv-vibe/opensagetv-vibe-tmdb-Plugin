# Common project workflow

## Current local storage

Run this project's `python workspace.py` from any directory to recreate
`../../workspace/opensagetv-vibe-tmdb-Plugin/tmp`, `output` and `persistent`.
Build/test/run entrypoints use these external folders; source stays here.
`tmp` holds caches/staging/active captures; `output` holds packages, fixtures
and compact results; `persistent` holds local settings, credentials and keys.
Do not delete the whole workspace without backing up persistent data and
private email. Missing folders are recreated; missing unique contents are not.
Retire obsolete owned data to `workspace/_deleteme/opensagetv-vibe-tmdb-Plugin/` with its
original relative path. Never empty it automatically. Emails belong only in
`workspace/_EMAIL/` and never in Git/packages. Older artifact paths below are
historical; see `workspace/shared/output/STOCK-CLEANUP-001/LAYOUT_MOVES.jsonl`
for the hash-verified relocation map. Shared scripts now live in
`projects/shared/scripts/`, but this project's initializer is self-contained.

## Task evidence lifecycle (current workspace layout)

Use this project's `python workspace.py` before writing task data. Active raw
captures, logs and staging belong in `../../workspace/opensagetv-vibe-tmdb-Plugin/tmp/active/<task-ID>/`;
compact results belong in `../../workspace/opensagetv-vibe-tmdb-Plugin/output/results/<task-ID>/`.
The root `../../artifacts/` path and project-local `artifacts/` capture roots
are legacy paths, not destinations for new output. Update old tool arguments
before running them; do not recreate those folders.

At task closure, preserve the compact result and any unresolved failure or
canonical input. Preview `python -B ../shared/scripts/workspace-artifacts.py
retire --project opensagetv-vibe-tmdb-Plugin --task TASK-001 --reason "completed and reviewed"`,
then rerun with `--execute` in the same session after checking the exact
source/destination. This moves redundant raw data to
`../../workspace/_deleteme/opensagetv-vibe-tmdb-Plugin/tmp/active/<task-ID>/` with a verified
receipt; it never permanently deletes it. If evidence is mixed, first isolate
only the reviewed redundant files and use the exact-path retirement tool.
Run `python -B ../shared/scripts/workspace-artifacts.py audit` after the test
session to catch old roots and result-backed raw folders that still need review.
A result is a review candidate, not automatic proof that all raw data is safe
to retire. The canonical cleanup report is
`../../workspace/shared/output/CLEANUP_REPORT.md`.


## Task fix and server-boundary policy

Apply this policy to every task workflow, including dependency fixes across
Vibe repositories. Fix and test necessary plugins and update the test-server
plugin without asking again solely for repository-boundary approval.

Prefer client fixes, then the owning stock-compatible plugin. All commissioned
servers, including `.232`, preserve stock Sage.jar, bundled Core natives and
stock FFmpeg. Missing interfaces use supported plugin/container options or stay
documented unavailable; never patch Core as a production or testing fallback.

Stock `.175` installation changes are limited to plugin installation/update.
Do not modify its stock Sage.jar, stock FFmpeg, Core binaries, or server
installation/configuration files. Preserve user settings, recordings and
unrelated clients; reversible supported SageTV playback APIs remain allowed.

Stock `.232` restarts are authorized for task updates without asking
again; coordinate them with active test guards and preserve data/settings.
  Always ask the user before restarting stock `.175`, even when it appears idle,
  unless an explicit user-granted bounded restart window is active. Record
  its UTC expiry in the task/handoff, and check expiry and revocation before
  every restart. After expiry or revocation, ask again; stock files stay protected.

Update owning TASKS.md, linked dependencies and the workspace suggested order
as work changes; move completed checkoffs into the checklist change ledger.
Test only affected gates, preserve unrelated completed matrices, and do not
stop independent authorized work for a status question or a dependency-only
permission request. Unrelated work, publication, destructive actions and
interruption of recordings/other users still require their own authority.

Run `dev.cmd` or `./dev.sh` with `test`, `validate`, `build`, `install`, or
`all`. The initial local workflow verifies the pinned SQLite JDBC checksum,
targets Java 8 bytecode using Java 11, runs the cache/configuration tests, and
packages the API JAR plus its runtime dependency under `output/packages`.

The project is mounted into the existing unified development container and the
root wrappers delegate to the same location-independent component workflow used
by the other Vibe projects. `tmdb-test`, `tmdb-validate`, `tmdb-build`, and
`tmdb-all` are also available from the build-environment root. The targeted
runtime component workflow validates atomic install and rollback without a
Docker image rebuild. Physical server activation still requires a controlled
SageTV restart because JVM plugin classes cannot be replaced safely in place.

The build creates a canonical component ZIP, a versioned public-release ZIP,
a stock SageTV V9 repository manifest with the exact legacy MD5 required by the
plugin manager, and a SHA-256 checksum set for modern artifact verification.
Archive member timestamps and ordering are normalized, so identical source and
dependencies produce byte-identical JAR and ZIP outputs. Repository CI builds
twice and compares the complete checksum set.

For an optional authenticated commissioning smoke test, set `TMDB_TEST_CONFIG`
to a private TOML file outside this repository before running the test gate.
The file and its credentials are never copied into output or handoff packages.
