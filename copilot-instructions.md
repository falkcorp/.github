<!-- file: copilot-instructions.md -->
<!-- guid: d032697f-4ca2-4677-8d25-5031b576daa8 -->

# falkcorp — Org-wide Coding Standards

These instructions apply to all repositories in the falkcorp org.
Per-repo `CLAUDE.md` and `.github/copilot-instructions.md` add project-specific context on top.

## File Headers (MANDATORY — read this first)

**Every file starts with a two-line header: `file:` and `guid:`. No `version:`
or `last-edited:` line, ever** — git history is the version record. Full rules:
[instructions/file-headers.md](instructions/file-headers.md).

```go
// Go files — first lines, before `package`:
// file: internal/package/filename.go
// guid: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

```markdown
<!-- All other files (Markdown, YAML, JSON, HTML): -->
<!-- file: path/to/file.md -->
<!-- guid: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx -->
```

## Git Operations

1. **MCP GitHub tools** (preferred) — use for all git operations when available.
2. **Native git** (fallback) — when MCP tools aren't available.

All commits MUST use conventional commit format: `type(scope): description`.
Full rules: [instructions/commit-messages.md](instructions/commit-messages.md).

## Language-specific standards

- Go: [instructions/go.md](instructions/go.md)
- TypeScript/React: [instructions/typescript.md](instructions/typescript.md)
- File headers: [instructions/file-headers.md](instructions/file-headers.md)
- Commit messages: [instructions/commit-messages.md](instructions/commit-messages.md)

## Security

- Never commit secrets, tokens, or credentials.
- Validate all user input at system boundaries.
- Use parameterized queries — no string interpolation in SQL.
- Pin GitHub Action references to SHAs, not tags.

## Testing

- Every new function with business logic needs a test.
- Use table-driven tests for Go, Vitest for TypeScript.
- Integration tests that hit real I/O must be skippable in short/unit mode.
