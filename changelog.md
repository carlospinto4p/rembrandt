
## Changelog - Rembrandt


### v6.3.97 - 26th December 2026

- Removed the `warn-unstaged-claude` pre-commit check and its script. It never
  stopped a commit: pre-commit sets unstaged edits aside before it runs any
  hook.
- Updated the changelog scripts in `.pre-commit-scripts/` and `scripts/`: they
  also read a Godot project's version, and skip crates copied into
  `src-tauri/vendor/`.


### v6.3.96 - 25th December 2026

- `.claude/rules/versioning.md`: breaking changes are collected for the
  next major version, which the owner decides when to make. One that
  touches nothing released yet takes a minor version.


### v6.3.95 - 23rd December 2026

- Rotated changelog: archived 2 entries to `changelog/2026.md`.


### v6.3.94 - 22nd December 2026

- Corrected `.claude/rules/testing.md`: the unit tests are in `tests/unit/`,
  and it no longer refers to a rule that is not in this repository.


### v6.3.93 - 16th December 2026

- Rotated changelog: archived 3 entries to `changelog/2026.md`.


### v6.3.92 - 13th December 2026

- Updated the changelog pre-commit guards:
  - `.pre-commit-scripts/check_changelog_headers.sh`: deleting one copy
    of a version entry that appears twice in the staged changelogs no
    longer counts as overwriting it.
  - `.pre-commit-scripts/check_version_changelog.sh`: also checks a
    version bump in the root `CMakeLists.txt`.


### v6.3.91 - 13th December 2026

- Updated `.claude/rules/committing.md` from programme: the
  sentence about committing `uv.lock` in the lock-file step is
  rewrapped to the line length. No wording changed.


### v6.3.90 - 13th December 2026

- Rotated changelog: archived 2 entries to `changelog/2026.md`.


### v6.3.89 - 12th December 2026

- Added `.pre-commit-scripts/check_lock_version.py` and a
  `check-lock-version` hook in `.pre-commit-config.yaml`: it
  refuses a commit whose staged `uv.lock` records a different
  version for this project than `pyproject.toml`.
- `.claude/rules/committing.md`: user-facing changes now update
  the `docs/` page, with `README.md` kept as a short overview
  that links to it. The "Sync the lock file" step now says every
  version bump updates `uv.lock`'s own version line in the same
  commit, using `check_lock_version.py --fix` on a non-code bump.


### v6.3.88 - 10th November 2026

- Rotated changelog: archived 3 entries to `changelog/2026.md`.


### v6.3.87 - 7th November 2026

- Fixed `tests/unit/test_db.py`: `_add_history` dated every row
  `2026-02-27`, outside the 30-day window of
  `Database.retention_rate`, so both retention-rate tests had failed
  since late March. Rows are now dated at insert time.
- `tests/unit/test_fsrs.py`: removed the module-wide
  `pytest.mark.asyncio`, redundant under `asyncio_mode = "auto"`
  and the source of 27 warnings on sync tests.


### v6.3.86 - 7th November 2026

- Added `LICENSE`: MIT, chosen by the owner on 7th November 2026.
- `pyproject.toml`: declared `license = "MIT"` and
  `license-files = ["LICENSE"]`.


### v6.3.85 - 25th October 2026

- Rotated changelog: archived 2 entries to `changelog/2026.md`.


### v6.3.84 - 22nd October 2026

- `.claude/rules/committing.md`: synced the trimmed canonical
  from programme (7.9k to 5.5k characters, same headings and
  instructions) to cut the instruction text loaded per session.


### v6.3.83 - 16th October 2026

- Rotated changelog: archived 2 entries to `changelog/2026.md`.


### v6.3.82 - 13th October 2026

- `CLAUDE.md` `## Core Rules`: removed "Update CLAUDE.md Each
  Iteration". Self-Improvement already says to update the file
  when a rule changes. Periodic Reviews is now rule 3. Pushed from
  `programme` v4.159.10.


### v6.3.81 - 13th October 2026

- Rotated changelog: archived 2 entries to `changelog/2026.md`.


### v6.3.80 - 12th October 2026

- Added `.programme-artifacts` with `data = .`, so programme's
  Dropbox data restore puts `data_science.db` back at the project
  root. It used to write it to a `data/` folder nothing reads.


### v6.3.79 - 28th September 2026

- Rotated changelog: archived 2 entries to `changelog/2026.md`.


### v6.3.78 - 27th September 2026

- `.claude/rules/committing.md`/`versioning.md`: pulled programme's
  canonical trim (2026-09-27 context-budget pass) — shorter
  Concurrent-Sessions wording, one fewer commit-message example, and
  the stale PEP-735 `uv pip install -e ".[dev]"` wording fixed. No
  behavior change.


### v6.3.77 - 25th September 2026

- Rotated changelog: archived 2 entries to `changelog/2026.md`.


### v6.3.76 - 23rd September 2026

- Gave the backup's temporary file a per-process name, so two runs
  snapshotting the same database can no longer write the same file.
  Fleet-wide change following the failure this caused in
  `knowledge_graph_news` on 2026-09-22, where a retired systemd unit
  was left installed beside its replacement and both ran the identical
  command at 02:00.
  - `scripts/backup_db.py`:
    - Added `_tmp_sibling`: writes `<dest>.<pid>.tmp` instead of the
      shared `<dest>.tmp`.
    - Added `_sweep_stale_tmp`: deletes temp siblings untouched for a
      day, including the older fixed `<dest>.tmp` form, which nothing
      reclaims once every run writes a pid-suffixed name. Errors are
      swallowed, since a concurrent run may sweep the same file and
      cleanup must not fail the backup it precedes.
    - Added `_STALE_TMP_AGE_S`.
- Added `tests/unit/test_backup_db.py` coverage: 6 tests — no temp file
  left behind, the pid in the name, a stale sibling and a stale legacy
  `.tmp` both swept, and a fresh sibling and the destination both left
  alone.


### v6.3.75 - 10th August 2026

- Rotated changelog: archived 2 entries to `changelog/2026.md`.


### v6.3.74 - 9th August 2026

- **Documented the Dropbox backup restore procedure.** Added a
  `## Restoring from backup` section to `README.md` — the plain `cp`
  step to copy `data_science.db` back from
  `~/Dropbox/home/development/db/rembrandt/` after `scripts/backup_db.py`
  has snapshotted it.


### v6.3.73 - 4th August 2026

- Rotated changelog: archived 2 entries to `changelog/2026.md`.


### v6.3.72 - 1st August 2026

- Moved dev tooling from `[project.optional-dependencies]` to PEP 735
  `[dependency-groups]` in `pyproject.toml` — a bare `uv run`/`uv sync`
  no longer uninstalls pytest/ruff/pre-commit, since extras are
  opt-in per invocation but groups are not. Added `[tool.uv]
  default-groups = ["dev"]`.
- Updated `CLAUDE.md` and `.claude/rules/committing.md` install
  instructions from `uv sync --all-extras` to a bare `uv sync`.


### v6.3.71 - 31st July 2026

- Rotated changelog: archived 2 entries to `changelog/2026.md`.


### v6.3.70 - 30th July 2026

- Pruned the stale `Read(credentials/**)` deny from `.claude/settings.json`
  (superseded by the git-aware `block-read-secrets` hook, fleet-wide
  `push_to_projects.py --types projectperms` sync).


### v6.3.69 - 28th July 2026

- Rotated changelog: archived 4 entries to `changelog/2026.md`.


### v6.3.68 - 27th July 2026

- Updated `.claude/rules/committing.md` from canonical: added a
  "Concurrent Sessions" section covering the cross-session
  commit-pollution hazard (check `git status --porcelain`
  immediately before every commit, stage by name, diff before
  re-shipping a change another session already committed).


### v6.3.67 - 26th July 2026

- Redeployed the hardened `scripts/changelog-add.sh`: guards against
  the CWD-relative wrong-repo footgun (comparing the target
  changelog's version against the wrong repo's manifest when invoked
  from outside its own directory).


### v6.3.66 - 25th July 2026

- Updated `.claude/rules/committing.md` from canonical: clarifies that
  a lock file's self-referential version drifting by a patch after a
  non-code bump is expected and harmless — not something to chase
  across repos.
