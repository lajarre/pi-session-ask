# Session Resolution: UUID & Name Support

## Problem

`session_ask` and `/session-ask` only accept full file paths. But users and agents naturally reference sessions by:
- **UUID** — visible in footer, `/session`, subagent logs (`a1b2c3d4-e5f6-7890-abcd-ef1234567890`)
- **Name** — set via `/name` (`my-refactor-session`, `debug-auth-flow`)
- **Partial UUID** — prefix match (`a1b2c3d4`)

The current code has `expandHomePath()` which handles `~` but nothing else. When a UUID is passed, it gets treated as a relative path → file-not-found → the agent goes on a multi-turn `find` scavenger hunt.

## Solution: `resolveSessionPath(input)`

A single resolver function that handles all cases:

```
input                                  → resolution strategy
───────────────────────────────────────────────────────────────
/full/path/to/session.jsonl            → use as-is (existing)
~/path/to/session.jsonl                → expandHomePath (existing)
a1b2c3d4-e5f6-7890-abcd-ef1234567890   → UUID scan: filename glob
a1b2c3d4                               → UUID prefix scan: filename glob
my-refactor-session                    → name scan: grep session_info entries
```

### Detection heuristic

```typescript
function classifyInput(input: string): 'path' | 'uuid' | 'name' {
  if (input.includes('/') || input.endsWith('.jsonl')) return 'path';
  if (/^[0-9a-f]{8}(-[0-9a-f]{4}){0,4}$/i.test(input)) return 'uuid';  // full or prefix
  return 'name';
}
```

### UUID resolution

Scan filenames in `~/.pi/agent/sessions/*/` — the UUID is embedded in the filename as `<timestamp>_<uuid>.jsonl`. A `readdirSync` across session dirs matching against the input. Fast: ~10ms for 240 sessions.

```typescript
function resolveByUuid(uuid: string): string | null {
  const sessionsDir = path.join(homedir(), '.pi', 'agent', 'sessions');
  for (const dir of fs.readdirSync(sessionsDir)) {
    const dirPath = path.join(sessionsDir, dir);
    if (!fs.statSync(dirPath).isDirectory()) continue;
    for (const file of fs.readdirSync(dirPath)) {
      if (file.endsWith('.jsonl') && file.includes(uuid)) {
        return path.join(dirPath, file);
      }
    }
  }
  return null;
}
```

### Name resolution

Requires reading `session_info` entries from JSONL files. Two approaches:

**A) Lazy scan (simple, ~500ms for 240 sessions):**
Read the last few KB of each JSONL, grep for `session_info` type, extract `name` field. Stop on first match, or collect all matches and pick most recent.

**B) Leverage SessionManager.list()** if available via ctx:
`SessionManager.list(cwd)` and `SessionManager.listAll()` already return session metadata. If the extension context gives us access, this is the cleanest path.

Recommendation: **A** for now (no dependency on ctx shape), with a note that B is better if SessionManager is accessible.

For ambiguous name matches (multiple sessions with same name), return the most recent one and note the ambiguity in the tool result.

## Changes to the extension

### 1. New function: `resolveSessionPath(input: string): string`

Add to `index.ts`, used by both the tool and the slash command.

### 2. Update `session_ask` tool parameter

Current:
```typescript
sessionPath: Type.Optional(Type.String({ description: "Optional explicit path to a .jsonl session file" }))
```

Change to:
```typescript
sessionPath: Type.Optional(Type.String({ 
  description: "Session file path, UUID (full or prefix), or session name (set via /name)" 
}))
```

### 3. Update `/session-ask` command

Current: `--path /path/to/file.jsonl`

Add:
- `--id <uuid>` (or partial uuid)  
- `--name <session-name>`
- Keep `--path` for backward compat
- **Bare non-flag arg that looks like a UUID** → auto-resolve (no `--id` needed)

### 4. Update `session_lineage` tool

Same treatment: accept UUID/name in `sessionPath` param.

### 5. Error messages

When resolution fails, include the sessions dir path and suggest:
```
No session found matching "a1b2c3d4". Sessions stored in ~/.pi/agent/sessions/. Use /resume to browse.
Use /resume to browse sessions, or pass a full .jsonl path.
```

## Non-goals (for now)

- No FTS index / SQLite — keep it zero-infra
- No cross-session pattern analysis — that's a different tool
- No caching of name→path mappings (sessions dir is small enough)
