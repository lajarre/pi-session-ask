# Session Resolution by UUID — Spec

## Problem

`session_ask`, `session_lineage`, and `/session-ask` only accept full `.jsonl` file paths. Users and agents naturally reference sessions by UUID (visible in footer, `/session`, subagent logs). When a UUID is passed, it's treated as a relative path → file not found → the agent wastes turns searching the filesystem.

## Requirements

| ID | Requirement |
|----|-------------|
| R0 | User/agent can target any session by UUID (full or prefix) |
| R2 | Existing path usage continues to work |
| R3 | Resolution is fast (<100ms) |
| R4 | Ambiguous matches (multiple UUID prefix hits) → error listing candidates |
| R5 | Works for `session_ask` tool, `session_lineage` tool, `/session-ask` command |
| R6 | Zero new infrastructure |

## Architecture

### New function: `resolveSessionPath(input: string): string`

Single entry point, shared by all three call sites.

**Classification:**
```
contains '/' or ends with '.jsonl'  →  treat as file path (existing behavior)
everything else                     →  treat as UUID (full or prefix)
```

**Path resolution:** delegates to existing `expandHomePath()`.

**UUID resolution:**
1. `readdirSync('~/.pi/agent/sessions/')` — list all project subdirectories
2. For each subdirectory, `readdirSync()` — list `.jsonl` files
3. Match: `file.includes(input) && file.endsWith('.jsonl')`
4. Collect all matches

**After collection:**
- 0 matches → throw with message: `No session found matching "${input}". Sessions are stored in ~/.pi/agent/sessions/. Use /resume to browse sessions.`
- 1 match → return full path
- 2+ matches → throw with message listing each candidate (path, extracted timestamp)

**Performance:** ~10ms for 240 sessions (validated by spike). UUID is embedded in filenames — zero file content reading.

### Wire into call sites

**1. `session_ask` tool**

Update `sessionPath` parameter description:
```
"Session file path (.jsonl), or session UUID (full or prefix)"
```

In `execute()`, before the existing `expandHomePath` / existence check, call `resolveSessionPath(input)`.

**2. `session_lineage` tool**

Same treatment: resolve before expanding.

**3. `/session-ask` command**

Add `--id <uuid>` flag to `parseSessionAskArgs()`. Also: when the existing `--path` value doesn't contain `/` and doesn't end `.jsonl`, route it through UUID resolution (backward-compatible upgrade — if someone was already passing a UUID to `--path`, it now works).

### Error messages

Current error on missing file:
```
Error: session file not found: /path/that/was/tried.jsonl
```

New errors:

**No match:**
```
Error: no session found matching "a1b2c3d4". Sessions stored in ~/.pi/agent/sessions/. Use /resume to browse.
```

**Ambiguous:**
```
Error: multiple sessions match "a1b2". Pass a longer prefix or full UUID.
  1. ~/.pi/agent/sessions/--proj-a--/2026-03-01T10-00-00Z_a1b2c3d4-....jsonl
  2. ~/.pi/agent/sessions/--proj-b--/2026-02-28T09-00-00Z_a1b2e5f6-....jsonl
```

## Files changed

Only `extensions/session-ask/index.ts`:
- Add `resolveSessionPath()` (~30 lines)
- Update `session_ask` tool `execute()` — 1 line change
- Update `session_lineage` tool `execute()` — 1 line change  
- Update `parseSessionAskArgs()` — add `--id` flag handling
- Update `/session-ask` command handler — 1 line change
- Update tool parameter descriptions — 2 lines

## Testing

Manual verification:
1. `session_ask({ question: "...", sessionPath: "<full-uuid>" })` → resolves
2. `session_ask({ question: "...", sessionPath: "<8-char-prefix>" })` → resolves
3. `session_ask({ question: "...", sessionPath: "/full/path.jsonl" })` → works as before
4. `session_ask({ question: "...", sessionPath: "nonexistent-uuid" })` → clean error
5. `/session-ask what happened --id <uuid>` → resolves
6. `/session-ask what happened --path /full/path.jsonl` → works as before
7. `session_lineage({ sessionPath: "<uuid>" })` → resolves
