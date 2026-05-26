# Claude Skills Synchronizer — Plan

## What this project does

A Git repo that stores reusable Claude Code skills (slash commands, CLAUDE.md fragments, settings) and syncs them into the local `~/.claude/` directory on any machine. The repo itself contains a `CLAUDE.md` that prompts Claude Code to offer syncing when you open the repo.

---

## Review of the ChatGPT approach

The conversation is broadly correct but has a few gaps worth fixing:

- **`~/.claude/skills` is not the real path.** Claude Code reads slash commands from `~/.claude/commands/` — each `.md` file there becomes a `/command-name` command. Skills in the harness sense come from a different mechanism. We should target the right directories.
- **Symlinks are the right primary approach** (not copies) on Mac/Linux. No re-sync needed; edits propagate immediately in both directions. On Windows, symlinks need Developer Mode or elevated shell — fallback to copy there.
- **Bidirectional sync matters.** If you edit a skill locally, you want to push it back to the repo. The ChatGPT script only does one-way copy.
- **Settings fragments.** Beyond commands, `~/.claude/settings.json` (and project `.claude/settings.json`) can also be shared — worth considering.
- **CLAUDE.md as a trigger.** The idea of having CLAUDE.md instruct Claude to offer syncing when the repo is opened is clever and workable. Claude reads `CLAUDE.md` at project open, so this is the right hook.

---

## Directory structure (target)

```
claude-skills/
├── CLAUDE.md                  # tells Claude to offer sync on open
├── todo.md                    # this file
├── commands/                  # slash commands → synced to ~/.claude/commands/
│   └── (*.md files)
├── memory/                    # memory files → synced to ~/.claude/projects/.../memory/
│   └── (*.md files)
├── settings/
│   └── fragments.json         # shareable settings snippets (reference only)
└── scripts/
    ├── sync.ps1               # Windows: symlink or copy mode
    ├── sync.sh                # Mac/Linux: symlink or copy mode
    └── push-back.ps1          # push local ~/.claude/commands edits back to repo
```

---

## Todo list

### Phase 1 — Scaffold

- [ ] Write `CLAUDE.md` that explains the repo and tells Claude to offer running `sync.ps1` / `sync.sh` when opened
- [ ] Create `commands/` directory with a placeholder example command
- [ ] Create `scripts/sync.ps1` — Windows sync (symlink with Developer Mode check, fallback to copy)
- [ ] Create `scripts/sync.sh` — Mac/Linux sync (symlink preferred)
- [ ] Create `scripts/push-back.ps1` — copies local edits from `~/.claude/commands/` back into the repo

### Phase 2 — Make the CLAUDE.md trigger actually work

- [ ] Test that opening the repo in Claude Code and reading CLAUDE.md causes Claude to offer syncing
- [ ] Refine the CLAUDE.md prompt wording so Claude offers a clear yes/no before running anything
- [ ] Decide: should Claude auto-detect OS and pick the right script, or always ask?

### Phase 3 — Real skills content

- [ ] Migrate any existing skills/commands from local `~/.claude/commands/` into this repo
- [ ] Document conventions: one skill per file, descriptive filename = command name, short frontmatter description

### Phase 4 — Conflict handling

- [ ] Decide on conflict policy: repo wins, local wins, or prompt?
- [ ] Add a diff step to sync scripts that shows what would change before applying
- [ ] Consider a `--dry-run` flag

### Phase 5 — Multi-machine workflow

- [ ] Document the new-machine setup flow (git clone → run sync script → done)
- [ ] Test on a second machine or profile
- [ ] Consider a `.gitignore` that excludes machine-local stuff if any bleeds in

---

## Key design decisions to make

1. **Symlink vs copy on Windows** — Developer Mode makes symlinks possible without admin, but not everyone has it. Default to copy with an optional `--symlink` flag?
2. **Scope of sync** — just `commands/`, or also `settings.json` fragments and `memory/`?
3. **Manual trigger vs auto-sync** — always require explicit confirmation before touching `~/.claude/`, never auto-run.
4. **Repo structure for memory** — memory files are project-scoped in `~/.claude/projects/<encoded-path>/memory/`. Syncing these is trickier since the path encodes the local filesystem path.
