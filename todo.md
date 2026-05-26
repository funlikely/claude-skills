# Claude Skills Synchronizer — Plan

## What this project does

A Git repo that stores reusable Claude Code custom slash commands (skills) and syncs
them into `~/.claude/commands/` on any machine via a simple copy script. The repo's
`CLAUDE.md` instructs Claude to offer syncing when the repo is opened.

---

## Current state of local skills

No custom `~/.claude/commands/` directory exists yet — there are no user-authored
skills to migrate. The skills visible in Claude Code (code-review, commit-commands,
hookify, etc.) all come from the official plugin marketplace at
`~/.claude/plugins/marketplaces/claude-plugins-official/plugins/`. Those are managed
by Claude Code itself and don't belong in this repo.

This repo is a clean start. All new skills go here.

---

## Review of the ChatGPT approach (corrected)

- **Correct:** Git repo + sync script + CLAUDE.md as a trigger is the right pattern.
- **Corrected:** `~/.claude/skills` doesn't exist. The real target is `~/.claude/commands/`
  — each `.md` file there becomes a `/command-name` slash command in Claude Code.
- **Simplified:** No symlinks. Plain copy only. The repo is a reference store, not
  a live-sync mechanism. If you edit a skill locally, you push the edited file back
  to the repo manually or via the sync-back script.
- **Scope:** Commands only for now. Settings and memory are out of scope (see notes below).

---

## Directory structure (target)

```
claude-skills/
├── CLAUDE.md                  # tells Claude to offer sync when repo is opened
├── todo.md                    # this file
├── commands/                  # skills → copied to ~/.claude/commands/
│   └── (*.md files)
└── scripts/
    ├── sync-down.ps1          # copy commands/ → ~/.claude/commands/  (Windows)
    ├── sync-down.sh           # copy commands/ → ~/.claude/commands/  (Mac/Linux)
    ├── sync-back.ps1          # copy ~/.claude/commands/ edits → commands/ (Windows)
    └── sync-back.sh           # (Mac/Linux)
```

---

## Todo list

### Phase 1 — Scaffold

- [ ] Write `CLAUDE.md` explaining the repo and asking Claude to offer sync on open
- [ ] Create `scripts/sync-down.ps1` — copies `commands/` into `~/.claude/commands/`
      with a diff preview before applying
- [ ] Create `scripts/sync-down.sh` — same for Mac/Linux
- [ ] Create `scripts/sync-back.ps1` — copies local edits back into `commands/`
- [ ] Create `scripts/sync-back.sh`

### Phase 2 — Skills wishlist (build these as actual command files)

- [ ] **spell-check** — reads all files in the current project, checks spelling
      with awareness of: compound-word variable names (e.g. `getUserById` → not an error),
      common programming acronyms (API, URL, DB, etc.), and language keywords.
      Outputs a table of suspect words with file + line context, and saves a
      `spell-check-report.md` to the project root.

- [ ] **todo-hunt** — scans all code files for TODO/FIXME/HACK/NOTE comments,
      displays results as a markdown table with columns:
      File, Line, Comment, Importance (Claude's estimate), Plan (Claude's suggestion).
      Saves output to `todo-report.md`.

- [ ] **skills-sync** — compares `~/.claude/commands/` against this repo's `commands/`
      directory, shows a diff of what's new, modified, or only-local, then prompts
      the user to sync down (repo → local), sync back (local → repo), or skip each.

### Phase 3 — Workflow polish

- [ ] Test that opening this repo in Claude Code and reading CLAUDE.md causes Claude
      to proactively offer running sync-down
- [ ] Add a `--dry-run` flag to sync scripts (show what would change, don't apply)
- [ ] Document the new-machine setup flow in CLAUDE.md

---

## Out of scope (for now)

### Settings sync
`~/.claude/settings.json` is machine-specific enough (theme, update channel, effort
level) that syncing it cross-machine isn't obviously useful. Skip for now.

### Memory sync — why it's hard

Claude Code stores project-scoped memory under a path like:

```
~/.claude/projects/<encoded-path>/memory/
```

The `<encoded-path>` is your local filesystem path with path separators replaced by
`--`. For example, the project at `C:\gitprojects\funlikely\damedan` becomes:

```
~/.claude/projects/C--gitprojects-funlikely-damedan/memory/
```

On another machine where the same repo lives at the same path (e.g. also cloned to
`C:\gitprojects\funlikely\damedan`), the encoded path would match and the memory files
would be interchangeable. But if paths differ across machines — or you're on Mac/Linux
where the path starts with `/home/user/...` — the encoded folder names won't match,
so synced memory files would be invisible to Claude.

There's no way around this without either:
- Enforcing identical clone paths on all machines (fragile), or
- A smarter sync script that re-encodes the path for the local machine on import

This is solvable but adds real complexity. Skipping for now.
