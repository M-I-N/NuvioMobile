# Local feature-branch workflow for agent memory files

`AGENTS.md`, `CLAUDE.md`, this workflow file, the ONNX helper, and the agent-memory sync/restore tooling are local-only files. They are intentionally not committed to PR branches, but are versioned and backed up on a dedicated `agent-memory` branch in the fork.

## Layout

- Ignored working copies in every checkout: `AGENTS.md`, `CLAUDE.md`, `workflow/local_feature_branch.md`, `workflow/bin/fix-nuvio-onnx-swiftpm`, `workflow/bin/prepare-ios-worktree`, `workflow/bin/xcodebuild`, `workflow/bin/agent-memory-sync`, `workflow/bin/agent-memory-restore`, `workflow/bin/agent-memory-post-checkout`, `workflow/bin/setup-agent-memory`.
- The **main checkout** is the single authoritative source for `git memory-sync`. Linked worktrees are mirrors: refresh them with `git memory-restore` instead of editing them there.
- `~/.local/bin/fix-nuvio-onnx-swiftpm`, `~/.local/bin/prepare-ios-worktree`, and `~/.local/bin/xcodebuild` are symlinked to the main checkout copies so they are available on PATH (the `xcodebuild` wrapper shadows `/usr/bin/xcodebuild` for Nuvio iOS builds).
- They are ignored via `.git/info/exclude` (and `AGENTS.md` via the upstream `.gitignore`), so feature-branch `git status` stays clean and PR diffs stay focused.
- Backup branch: `agent-memory`, pushed to `origin/agent-memory` (the fork).
- Hidden worktree: `.git/agent-memory-worktree` keeps `agent-memory` checked out permanently. This blocks `git switch agent-memory` in the main checkout, which would silently overwrite ignored working copies.
- Installed machine-local pieces: `.git/agent-memory-sync`, `.git/agent-memory-restore`, `.git/hooks/post-checkout`, and the `memory-sync`/`memory-restore` aliases. `setup-agent-memory` installs them from the branch-backed sources under `workflow/bin/`.

## Fresh clone or new machine bootstrap

```bash
git fetch origin agent-memory
git show origin/agent-memory:workflow/bin/setup-agent-memory | sh
```

This restores the ignored working copies into the current checkout, installs the shared helpers and `post-checkout` hook into `.git`, configures both aliases, adds the exclude entries, symlinks the ONNX/iOS helpers into `~/.local/bin`, and creates the local `agent-memory` branch if needed. Run it from the main checkout.

## Daily workflow

1. Start feature branches from upstream:
   ```bash
   git fetch upstream
   git switch -c fix/some-bug upstream/cmp-rewrite
   ```
   Ignored memory files remain in the working tree across switches between feature branches.
2. Work normally. When you learn something that belongs in agent memory, edit the relevant file (`AGENTS.md`, `CLAUDE.md`, or `workflow/local_feature_branch.md`) in the **main checkout**, not in a linked worktree. The ONNX helper and tooling sources under `workflow/bin/` are synced the same way. Do not stage or commit these files on the PR branch.
3. Archive and push memory edits without leaving the current branch, from any worktree:
   ```bash
   git memory-sync
   ```
   The shared helper resolves the common Git directory, reads the main checkout's files, copies them into `.git/agent-memory-worktree`, commits any changes on `agent-memory` as `docs(agent): update memory`, fetches/rebases onto `origin/agent-memory`, pushes to the fork, and updates the main checkout. Your current feature branch and linked worktree's copies stay untouched.
4. Refresh a linked or new worktree with the latest memory files:
   ```bash
   git memory-restore
   ```
   This fetches `origin/agent-memory` and writes the files into the current worktree; if offline it falls back to the local `agent-memory` branch. It overwrites the current worktree's local copies, so move any unsynced edits into the main checkout first.
5. If you changed the tooling sources under `workflow/bin/agent-memory-*` or `setup-agent-memory`, reinstall the machine-local copies after syncing:
   ```bash
   git memory-sync
   sh workflow/bin/setup-agent-memory
   ```
6. Open PRs only from feature branches based on `upstream/cmp-rewrite`, never from `agent-memory`.

## Rules and recovery

- Never check out `agent-memory` in the main worktree and never commit these files on a feature branch. If a branch accidentally tracks them, remove them from that branch before opening a PR.
- Avoid `git clean -fdx` / `git clean -fdX`; it deletes ignored working copies. Use `git memory-restore` to restore them. In a configured clone, the shared `post-checkout` hook restores missing files in new worktrees from the local `agent-memory` branch.
- The branch-backed sources under `workflow/bin/` are recoverable from `origin/agent-memory` on any machine; `setup-agent-memory` recreates the installed `.git` files, hook, aliases, exclude entries, and ONNX/iOS helper symlinks. Other machine-local config (shell profiles, Gradle files, Android Studio settings) still needs separate setup as documented in `AGENTS.md`.

### Remote conflict recovery

If `git memory-sync` reports a rebase conflict:

1. Resolve it in the hidden worktree:
   ```bash
   cd .git/agent-memory-worktree
   # edit conflicted files, then:
   git add <resolved-files>
   git rebase --continue
   ```
2. Copy the resolved files back to the main working tree (`AGENTS.md`, `CLAUDE.md`, `workflow/local_feature_branch.md`, and the `workflow/bin/` helper/ONNX files).
3. Rerun `git memory-sync` to finish the push.
