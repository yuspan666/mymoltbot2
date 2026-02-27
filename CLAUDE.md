# CLAUDE.md — AI Assistant Guide for mymoltbot2

## Project Overview

**mymoltbot2** is a bot project currently in its initialization phase. The repository was created on 2026-01-29 and contains only a placeholder README. Implementation has not yet begun.

This file documents the repository's current state, established conventions, and guidelines for AI assistants contributing to this codebase.

---

## Repository State

| Item | Status |
|---|---|
| Source code | Not yet added |
| Tests | Not yet added |
| Dependencies | Not yet declared |
| CI/CD | Not yet configured |
| `.gitignore` | Not yet added |

The only committed file is `README.md` (one line: `# mymoltbot2`).

---

## Git Configuration

### Remote

```
origin: http://local_proxy@127.0.0.1:34830/git/yuspan666/mymoltbot2
```

Git operations go through a local proxy. Push/pull may require retry on transient network errors.

### Commit Signing

All commits are signed with an SSH key:

```
gpgFormat = ssh
signingkey = /home/claude/.ssh/commit_signing_key.pub
commit.gpgsign = true
```

**Never use `--no-verify` or `--no-gpg-sign`** unless explicitly requested by the user.

### Branch Naming

- `master` — main/default branch
- `claude/<session-id>` — AI-session feature branches (e.g. `claude/claude-md-mm45p2m6o09bqhlp-UyZKO`)

AI assistants must develop on the designated session branch and push to that branch. Never push to `master` without explicit permission.

### Push Command

```bash
git push -u origin <branch-name>
```

On network failure, retry up to 4 times with exponential backoff: 2s, 4s, 8s, 16s.

---

## Development Workflow

Since the project has no source code yet, the following guidelines apply **as soon as development begins**:

1. **Read before editing.** Always read existing files before modifying them.
2. **Minimal changes.** Only change what is directly requested; avoid unsolicited refactoring or cleanup.
3. **No speculative files.** Do not create files unless they are necessary for the current task.
4. **No documentation files** (like additional `.md` files) unless explicitly requested.
5. **Commit often** with clear, descriptive messages. One logical change per commit.
6. **Push to your session branch** when work is complete.

---

## Conventions to Follow (once code exists)

These conventions should be established when the tech stack is chosen. Update this file when they are:

- **Language / runtime**: TBD
- **Package manager**: TBD
- **Code style / linter**: TBD
- **Test runner and command**: TBD
- **Build command**: TBD
- **Environment variables**: TBD — add `.env.example` and keep `.env` in `.gitignore`

---

## Updating This File

Keep this file current whenever significant changes are made to the project:

- New tech stack chosen → update language/framework section
- Test infrastructure added → document how to run tests
- CI/CD added → document pipeline
- Coding conventions established → document them here
- New integrations added → document secrets/env setup

---

*Last updated: 2026-02-27*
