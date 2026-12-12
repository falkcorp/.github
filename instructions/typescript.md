<!-- file: instructions/typescript.md -->
<!-- guid: 9e6514a2-a628-4557-a572-765b551f0505 -->

# TypeScript / React Coding Standards

See [file-headers.md](file-headers.md) for the mandatory file header rules.

## File headers

TypeScript/TSX files use line comments, with `file` and `guid` only:

```typescript
// file: web/src/components/MyComponent.tsx
// guid: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

No `version:` or `last-edited:` line.

## General rules

- Prefer `const` over `let`; never use `var`.
- Use explicit return types on exported functions and React components.
- No `any` — use `unknown` + type narrowing or proper interfaces.
- Use `AbortController` for fetch cleanup in `useEffect`.

## React components

- Functional components only; no class components.
- Clean up subscriptions, timers, and event listeners in `useEffect` return.
- Use `useMemo` / `useCallback` only when profiling shows a measurable benefit.
- Keep components focused — split into smaller pieces if a component exceeds ~150 lines.

## Imports

Group in three blocks:

1. React and third-party libraries
2. Internal components and hooks
3. Types and utilities

## Error handling

- Never swallow errors silently — surface them to the user or log them.
- Use React error boundaries for component-level failures.
