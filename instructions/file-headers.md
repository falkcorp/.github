<!-- file: instructions/file-headers.md -->
<!-- guid: a1af0f13-c2d3-45dc-ae94-12373e2dae7b -->

# File Headers

**Every file starts with a two-line header: its path and a stable GUID. Nothing
else.** There is no `version:` line and no `last-edited:` line. Git history is
the version record: every falkcorp repo keeps a linear history, so
`git log --follow <file>` says what changed and when.

Version lines were dropped on 2026-12-12 (owner decision). A version line that
every PR rewrites is a merge conflict between any two PRs touching the same
file, and the ids are the only part anything relies on.

## Rules

- **New file:** add `file:` (the path from the repository root) and a fresh
  lowercase UUID v4 as `guid:`.
- **Existing file:** keep its guid. A rename or move updates `file:` and keeps
  the guid (the guid identifies the file across renames).
- **Never add** a `version:`, `last-edited:`, date or timestamp line. If you
  find one, delete it.
- **Generated files** emit the same two fields.
- **Changelog and TODO fragments** (`changelog.d/`, `todo.d/`) carry no header:
  their bodies are folded into another file verbatim.

## Formats by file type

### Go files (`.go`)

```go
// file: internal/package/filename.go
// guid: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

Place this block as the very first lines of the file, before `package`.

### TypeScript and JavaScript (`.ts`, `.tsx`, `.js`)

```typescript
// file: web/src/components/MyComponent.tsx
// guid: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

### Markdown, HTML and other comment-capable text files

```markdown
<!-- file: path/to/file.md -->
<!-- guid: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx -->
```

### Shell, Python and YAML (`.sh`, `.py`, `.yml`)

```bash
# file: scripts/deploy.sh
# guid: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

After the shebang line, if there is one.

## Common mistakes to avoid

- **Do not add a version or date line**, to new files or old ones.
- **Do not change a guid** on edit or rename.
- **Do not use HTML comment format (`<!-- -->`) in Go files** — Go uses `//` comments.
- **Do not use Go comment format (`//`) in Markdown files** — use `<!-- -->`.
