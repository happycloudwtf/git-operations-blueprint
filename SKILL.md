---
name: git-operations-blueprint
description: Safely manage Git repositories and hosted-repository workflows for AI-assisted software work. Use for repository detection and setup, status, branches, commits, pushes, remotes, synchronization, releases and tags, .gitignore, SSH access, personal access tokens, credentials, secret checks, recovery, and GitHub or other provider operations. Inspect the repository and existing policy first, preserve user work, require confirmation for destructive or externally visible actions, and verify results without exposing secrets.
---

# Git Operations Blueprint

Treat version control as a safety boundary. Preserve user changes, make history understandable, never expose credentials, and distinguish local history changes from actions that publish or delete data remotely.

## 1. Inspect before operating

Before changing a repository, establish facts:

- Check whether Git is installed (`git --version`) and whether the current directory is inside a work tree (`git rev-parse --show-toplevel`). If Git is absent, explain what it enables and offer installation; do not install it silently.
- Read the repository's `AGENTS.md`, `CLAUDE.md`, README, contribution/release instructions, CI workflows, hooks, and project roadmap when present. Preserve project-specific branch, commit, signing, review, and release policy.
- Inspect `git status --short --branch`, current branch/HEAD, remote names and sanitized fetch/push destinations (do not dump URLs that might contain credentials), upstream, `git log`, staged diff, unstaged diff, ignored files, tags, and relevant configuration. Never assume the remote is `origin`, the default branch is `main`, or that a clean status means the desired files are staged.
- Identify repository root and nested repositories/worktrees before running commands. Run commands from the intended repository, not an enclosing workspace.
- Do not overwrite, stash, reset, clean, amend, rebase, merge, or delete anything merely to make a command succeed. Explain conflicts and preserve the user's work.

If no repository exists, first check whether the project should be cloned from an existing remote. For a genuinely new project, initialize only the agreed root and branch, confirm commit identity without changing global settings, and review ignore rules and the initial file list before staging. Do not initialize the enclosing workspace or add a remote without agreement.

Use a short preflight record when reporting: repository root, branch, HEAD, working-tree state, sanitized remote destinations, and the operation's intended scope.

## 2. Choose an operation level

Use the least powerful operation that completes the request:

- **Read-only:** status, diff, log, show, branch listing, remote inspection, `git diff --check`, `git check-ignore`, and local secret-risk checks.
- **Local reversible change:** create a branch, edit `.gitignore`, stage selected files, or create a logical commit. Show the affected paths and verify the result.
- **External or destructive change:** push, publish/delete a tag or release, create/delete a remote or branch, change access configuration, amend published history, force push, reset, clean, merge, rebase, or rewrite history.

A user request for implementation does not automatically authorize publication. Commit locally when a logical, verified slice is complete if project policy or the user permits agent commits. Push only when explicitly requested or an existing project instruction clearly authorizes automatic pushes. If authorization is unclear, stop after the local commit and report the exact command that would publish it.

## 3. Commit safely

Before committing:

1. inspect staged and unstaged changes separately;
2. confirm the staged set belongs to one logical change and does not include secrets, generated output, unrelated user work, or accidental files;
3. classify AI-agent and documentation files before staging:
   - leave new agent instructions or settings out by default; include them only when explicitly designated for sharing in this repository. A filename such as `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, or a path under `.cursor/rules/` does not itself imply approval. Apply the same audience check to architecture docs and roadmaps;
   - keep private prompts, personal notes, transient handoffs, machine-specific agent settings, local experiments, and private documentation out of commits, regardless of location or whether the files are already tracked or staged; if their intended audience is unclear, leave them out and ask;
   - use `.git/info/exclude` or a global excludes file for personal-only files; add a project-wide pattern to `.gitignore` only when every clone should ignore it;
   - never blanket-ignore or blanket-stage all AI-related files: determine whether each file is shared project policy or private context;
4. run the project's required checks in its documented order; check the staged patch with `git diff --cached --check`;
5. update roadmap, changelog, documentation, or release notes when the project requires them;
6. use a concise, truthful message following the repository's convention (use Conventional Commits only when adopted or requested).

Stage paths explicitly rather than using a blanket add when unrelated or untracked files exist. Do not use `--no-verify` to bypass hooks unless the user explicitly accepts the trade-off and it is recorded. After committing, verify `git status`, commit contents, author/signing status if relevant, and the new commit ID.

Do not amend a commit that may be shared without explicit confirmation. If a prior commit is wrong but already published, prefer a new corrective commit over rewriting history.

## 4. Synchronize and publish

Before fetch/pull/push, inspect the remote URL and current/upstream branch. Never put a token or password in a remote URL or command line. Prefer the repository's configured credential manager or SSH. For HTTPS authentication, GitHub recommends fine-grained tokens where supported; use the minimum repository and permission scope and an expiration.

- Fetch is normally safe but can change remote-tracking refs; report it when it affects decisions.
- Do not use `pull` blindly. If the branch is behind or diverged, inspect incoming commits and project policy, then choose merge, rebase, or another documented strategy. Never discard local work to resolve divergence.
- Before push, check the exact refspec, remote, branch, upstream, and local/remote relationship. Review all outgoing commits, not just the staged diff or final tree: a private file removed in a later commit can still be published. Stop if any outgoing commit contains private material. Use a dry run where useful. Push only the intended branch or tag; do not use `--all`, `--mirror`, or `--tags` casually.
- Never use `--force` by default. A history rewrite requires explicit confirmation, a fresh fetch, inspection of the remote tip, and preferably `--force-with-lease` with a documented reason. Do not force-push protected or shared branches without explicit authorization.
- After push, verify the remote ref/tag points to the expected commit and report any server-side checks or rejection.

If authentication fails, diagnose whether Git, the remote URL, permissions, credentials, SSH agent, or provider policy is at fault. Do not retry blindly and do not ask for a secret in chat.

## 5. Configure SSH and tokens without handling secrets

Check for existing keys before generating one. Generate an Ed25519 key only after explicit user approval, use a non-destructive path, protect the private key with a passphrase, and never print, read into chat, commit, upload, or overwrite a private key. Add only the public key to the provider through the user's authenticated UI/CLI flow and test with the provider's documented SSH command. Use `~/.ssh/config` only when multiple accounts/keys require explicit host routing.

Personal access tokens are passwords. Do not create, receive, display, log, store, or test a token value in the conversation. Prefer SSH, GitHub CLI, or a credential manager. If a PAT is necessary, hand off token creation to the user, recommend a fine-grained token with minimal repository permissions and expiry, and let the user enter it into the credential prompt. For browser login, 2FA, captcha, approval, or SSO authorization, stop and request a user handoff.

If a credential is exposed, do not merely add it to `.gitignore`: stop publication, advise immediate revocation/rotation, identify affected history without printing the secret, and propose history cleanup as a separate reviewed operation.

## 6. Create and maintain `.gitignore`

Inspect the actual language, tools, build outputs, IDEs, OS files, local databases, and secret conventions before creating or changing `.gitignore`. Add only project-wide generated or sensitive paths that should be ignored for every clone. Keep personal-only patterns in `.git/info/exclude` or the user's global excludes file.

Do not ignore source, migrations, lockfiles, deployment definitions, templates, or documentation merely because a broad template suggests it. Check patterns with `git check-ignore -v --no-index <path>` and inspect `git ls-files` for already tracked files. `.gitignore` does not affect tracked files; removing one from tracking requires an explicit, reviewed `git rm --cached` operation and does not erase its history.

Keep sections readable and avoid duplicate or contradictory patterns. Recheck `git status` after editing.

## 7. Branches, tags, and releases

Follow the project's existing branch and versioning policy. If none exists, propose a minimal policy before introducing one; do not invent release dates or promise a provider release.

- Use a task-specific branch when project policy or collaboration requires it; choose a safe name from the roadmap/feature, not raw user input.
- Before a release, require a clean or intentionally documented worktree, verified checks, reviewed commits, updated version/changelog/release notes, and a clear target commit. Confirm the version/tag does not already exist.
- Prefer annotated tags (`git tag -a`) for releases; sign them only when signing is configured and required. A local tag is not a published release.
- Publish tags explicitly and only with authorization. Verify the remote tag and provider release after publication. Do not delete or move a published release tag without explicit confirmation and a documented recovery plan.
- Generate notes from actual changes and project conventions; distinguish pre-release, patch, minor, and major compatibility impact. Use the provider's release UI/CLI only after checking authentication and repository policy.

## 8. Recovery and destructive operations

Before `reset --hard`, `clean -fd`, deleting branches/remotes/tags, merge/rebase, reflog recovery, or history rewriting, explain exactly what may be lost and request explicit confirmation. Prefer a backup branch, patch, or bundle when practical. Never use these commands to hide uncertainty or make status clean.

For conflicts, stop at the conflict state, list affected files, explain ours/theirs and the operation in progress, and let the user choose when intent is ambiguous. After recovery, verify the worktree, history, upstream, and tests. Record unresolved risk in the project roadmap or task record.

## Verification checklist

- [ ] Git installation and repository root were confirmed.
- [ ] Existing instructions, branch policy, remotes, and user changes were inspected.
- [ ] Only intended paths are staged or changed. Private docs and local agent context are absent from the staged diff and all commits about to be pushed.
- [ ] Secrets, private keys, tokens, and sensitive generated files are not exposed or staged.
- [ ] Required checks and `git diff --check` passed or their limitations are reported.
- [ ] Commit, push, tag, or release result was verified at the correct local or remote ref.
- [ ] Destructive or externally visible actions had the required confirmation.
- [ ] Documentation, roadmap, changelog, and release notes match the actual result.

Report the preflight state, commands/checks, changed refs and paths, authentication limitations, confirmation boundary, verification evidence, and next action. Never claim a push or release from a local commit alone.
