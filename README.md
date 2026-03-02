# pi-session-ask

Ask questions about any Pi session — by **file path**, **session UUID**, or **session name** — via an isolated subagent that keeps your current context clean.

Fork of [w-winter/dot314 session-ask](https://github.com/w-winter/dot314/tree/main/packages/pi-session-ask).

## Install

```bash
pi install npm:pi-session-ask
# or from git:
pi install git:github.com/lajarre/pi-session-ask
```

## Usage

### Slash command

```text
/session-ask <question>                                # current session
/session-ask <question> --path /path/to/session.jsonl  # by file path
/session-ask <question> --id 38e84db4-...              # by session UUID
/session-ask <question> --name "Refactor auth"         # by session name
```

### LLM tools

```ts
session_ask({ question: "What went wrong?" })
session_ask({ question: "...", sessionPath: "38e84db4-2aa9-41e6-95ca-3ddfa031e942" })  // UUID auto-resolved
session_ask({ question: "...", sessionPath: "Refactor auth" })                          // name auto-resolved
```

### Session lineage

```ts
session_lineage({ maxDepth: 50 })
```

## How it works

See [extensions/session-ask/README.md](extensions/session-ask/README.md) for the full architecture.

## Configuration

See [extensions/session-ask/config.json.example](extensions/session-ask/config.json.example).

## License

MIT
