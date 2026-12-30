# Local feature-branch workflow for agent memory files

`AGENTS.md`, `CLAUDE.md`, this workflow file, and the local Xcode 27 ONNX helper (`workflow/bin/fix-nuvio-onnx-swiftpm`) are local-only files. They are intentionally not committed to PR branches, but are versioned and backed up on a dedicated `agent-memory` branch in the fork.

## Layout

- Working copies at the repo root (plus `workflow/`): `AGENTS.md`, `CLAUDE.md`, `workflow/local_feature_branch.md`, `workflow/bin/fix-nuvio-onnx-swiftpm`.
- `~/.local/bin/fix-nuvio-onnx-swiftpm` can be a symlink to the working copy so it is available on PATH.
- They are ignored via `.git/info/exclude` (and `AGENTS.md` via the upstream `.gitignore`), so feature-branch `git status` stays clean and PR diffs stay focused.
- Backup branch: `agent-memory`, pushed to `origin/agent-memory` (the fork).
- Hidden worktree: `.git/agent-memory-worktree` keeps `agent-memory` checked out permanently. This blocks `git switch agent-memory` in the main checkout, which would silently overwrite ignored working copies.

## Daily workflow

1. Start feature branches from upstream:
   ```bash
   git fetch upstream
   git switch -c fix/some-bug upstream/cmp-rewrite
   ```
   Ignored memory files remain in the working tree across switches between feature branches.
2. Work normally. When you learn something that belongs in agent memory, edit the relevant local file (`AGENTS.md`, `CLAUDE.md`, or `workflow/local_feature_branch.md`) while on the feature branch. The ONNX helper at `workflow/bin/fix-nuvio-onnx-swiftpm` is synced the same way. Do not stage or commit these files on the PR branch.
3. Archive and push memory edits without leaving the feature branch:
   ```bash
   git memory-sync
   ```
   The local helper (`.git/agent-memory-sync`) copies the working files into `.git/agent-memory-worktree`, commits any changes on `agent-memory` as `docs(agent): update memory`, fetches/rebases onto `origin/agent-memory`, pushes to the fork, and copies the merged result back into the main working tree. Your feature branch stays checked out and its tracked diff stays untouched.
4. Open PRs only from feature branches based on `upstream/cmp-rewrite`, never from `agent-memory`.

## Rules and recovery

- Never check out `agent-memory` in the main worktree and never commit these files on a feature branch. If a branch accidentally tracks them, remove them from that branch before opening a PR.
- Avoid `git clean -fdx` / `git clean -fdX`; it deletes ignored working copies. Restore them from the committed branch with `git show agent-memory:<path> > <path>` (creating parent directories as needed), `chmod +x workflow/bin/fix-nuvio-onnx-swiftpm`, and symlink or copy it into `~/.local/bin`; the local `post-checkout` hook restores missing files on the next checkout.
- The sync helper, hook, and hidden worktree live under `.git/`, so they are machine-local. The memory content and ONNX helper are backed up on `origin/agent-memory` and can be restored on another clone from that branch.

### Remote conflict recovery

If `git memory-sync` reports a rebase conflict:

1. Resolve it in the hidden worktree:
   ```bash
   cd .git/agent-memory-worktree
   # edit conflicted files, then:
   git add <resolved-files>
   git rebase --continue
   ```
2. Copy the resolved files back to the main working tree (`AGENTS.md`, `CLAUDE.md`, `workflow/local_feature_branch.md`, `workflow/bin/fix-nuvio-onnx-swiftpm`).
3. Rerun `git memory-sync` to finish the push.
