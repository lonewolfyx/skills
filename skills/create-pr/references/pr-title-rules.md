# PR Title Rules

The PR title uses the Conventional Commits header shape. Sources of truth:

- Conventional Commits 1.0.0: <https://www.conventionalcommits.org/en/v1.0.0/>
- Angular commit message guidelines: <https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md>

## Shape

```text
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

A PR title uses only the header line. Full messages with body and footers apply to the commits inside the PR.

## Type

- `feat` adds a user-facing capability and maps to a MINOR version bump.
- `fix` fixes a bug and maps to a PATCH version bump.
- Other types are allowed by convention. Standard set: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`.
- Prefer the target repository's allowed type list (commitlint config, CONTRIBUTING.md, commit hooks) when it defines one.
- Prefer the most specific type instead of defaulting to `chore`.

## Scope

- Optional noun for the module, package, or feature area: `feat(api):`, `fix(parser):`.
- Use names the repository already uses; omit the scope when the change is repo-wide or the scope adds no information.
- For multi-provider repositories, use the provider or forge as the scope when the change concerns one, e.g. `fix(gitlab): read nested group paths`.

## Breaking Changes

- Add `!` before the colon for breaking API, behavior, or contract changes: `feat(api)!: remove legacy token endpoint`.
- Optionally add a `BREAKING CHANGE: <explanation>` footer in the commit body.

## Subject Rules

- Use imperative mood: `add`, not `added` or `adds`.
- Do not capitalize the first letter unless an identifier or brand requires it.
- No trailing period or punctuation.
- Keep the header specific and short; target under ~70 characters, and follow a stricter repository validator when it enforces a limit.
- One logical intent per title. When intents differ, split the PR instead of stuffing multiple changes into one header.

## Revert

When the PR reverts a prior commit, use this header shape and put the reverted commit hash in the body or a footer:

```text
revert: <header of the reverted commit>
```

## Examples

```text
feat(api): add task creation endpoint with validation
fix(gitlab): read nested group paths
fix(cli): avoid double submit on enter
refactor: extract diff parsing from cli
feat(upload)!: reject payloads above 100 MB
docs: clarify worktree setup
chore(deps): update vite to v8
revert: feat(api): add task creation endpoint with validation
```
