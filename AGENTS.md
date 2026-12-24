# agents-md-sync

What the tool does: `README.md`.

## Scope

- Writes `AGENTS.md` and a placeholder `.agents/PROJECT.md` when missing, nothing else under a target's `.agents/`.
- No git, no PR hosts, no multi-repo config: removed in 1.0, not coming back without a design discussion.
- One profile per run. Multi-profile (polyglot) is out of scope.
- No templating engine: include markers are plain string replacement. `commander` stays the only runtime dependency.

## Code and tests

- I/O (fs, console) stays in `src/run.ts`; `src/compose.ts` stays pure. A change to it ships with a test.
- `profiles/<profile>/NAME.md` wins over `common/NAME.md`: test both paths.
- `examples/sample-output-*.md` are golden: fragment or header change → `npm run render:samples`, commit the result in
  the same change.
- Gate: `npm test` (sample check, lint, vitest).
- Never commit real template or target paths.
