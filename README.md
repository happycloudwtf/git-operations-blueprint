# Git Operations Blueprint

An independent [Agent Skill](https://agentskills.io/specification) for safe Git and hosted-repository operations during AI-assisted software work.

## What it covers

- repository detection, preflight inspection, branches, commits, remotes, fetch/pull/push, and divergence;
- logical commits, project checks, staged-file safety, and commit verification;
- `.gitignore` creation based on the actual project instead of an oversized template;
- release preparation, annotated tags, changelog/release notes, publication, and verification;
- SSH key setup and provider connection checks without exposing private keys;
- GitHub fine-grained PAT guidance, credential-manager preference, expiry, minimal permissions, and user handoff;
- secret-risk checks, leaked-credential response, conflict handling, backups, reflog, and destructive-operation confirmation;
- a deliberate distinction between shared team instructions/public project documentation and private or transient AI-agent context that should remain local.

The skill separates local changes from externally visible operations. It may inspect freely, but push, release publication, SSH-key generation, credential changes, force operations, deletion, and history rewriting require the project's policy or explicit user confirmation. It never asks the user to paste a private key or token into chat.

## Install

From the project where you want to use it:

```bash
npx skills add happycloudwtf/git-operations-blueprint
```

Or copy [SKILL.md](SKILL.md) into the agent's documented skill directory.

## References and adaptations

| Reference | What the skill uses |
| --- | --- |
| [Git `gitignore` manual](https://git-scm.com/docs/gitignore) | Ignore-source precedence, tracked-file behavior, and when to use repository, local, or global excludes. |
| [Git `git-push` manual](https://git-scm.com/docs/git-push) | Refspecs, upstreams, dry runs, `--force-with-lease`, and why force push can lose commits. |
| [Pro Git: Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging) | Annotated release tags, explicit tag publication, and the difference between local tags and shared tags. |
| [GitHub: Connecting with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) | Check-before-generate flow, ssh-agent, public-key registration, and connection testing. |
| [GitHub: Managing personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) | Fine-grained token preference, minimal repository permissions, expiry, credential safety, and user-managed authentication. |

These references are adapted into provider-neutral operational guidance. GitHub-specific links cover the provider examples; the workflow still follows the target project's actual host and policy.

## Companion skills

Use [Project Roadmap](https://github.com/happycloudwtf/project-roadmap-blueprint/blob/main/SKILL.md) for release and task state, [Documentation](https://github.com/happycloudwtf/documentation-blueprint/blob/main/SKILL.md) for changelogs and handoffs, [Codebase](https://github.com/happycloudwtf/codebase-blueprint/blob/main/SKILL.md) for repository boundaries, [Configuration](https://github.com/happycloudwtf/configuration-blueprint/blob/main/SKILL.md) for environment files, [Security](https://github.com/happycloudwtf/security-blueprint/blob/main/SKILL.md) for credentials and controls, and [Feature](https://github.com/happycloudwtf/feature-blueprint/blob/main/SKILL.md) for verified implementation slices. Links are navigation, not automatic loading or dependencies.

## License

MIT. See [LICENSE](LICENSE).
