# Repository instructions

## Milestone commits

Use this workflow when a feature, fix, or release checkpoint is ready to commit.

1. Run the [project checks](MASTER.md#verification) relevant to the changes and record any checks that remain pending.
2. Add a dated entry to [MILESTONES.md](MILESTONES.md) with what changed and the verification results.
3. Review and stage the milestone's files and `MILESTONES.md`, then make a local Git commit following the rules below.

## Commit messages

Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). Use `type: description` or `type(scope): description`. Choose the type that describes the primary change.

### Core types

| Type | Use for |
| --- | --- |
| `feat` | New feature (SemVer MINOR) |
| `fix` | Bug fix (SemVer PATCH) |
| `refactor` | Code restructuring that preserves behavior |
| `perf` | Performance improvement |
| `docs` | Documentation-only changes |
| `style` | Formatting, whitespace, or lint-style edits |
| `test` | Adding or updating tests |
| `build` | Build system or dependency changes |
| `ci` | CI/CD pipeline changes |
| `chore` | Routine maintenance such as tooling or `.gitignore` updates |

### Scope and breaking changes

- An optional scope is a noun naming the affected area, as in `fix(export): keep shared thumbnails`. Avoid issue numbers as scopes.
- Breaking changes take precedence over the type's usual version impact (SemVer MAJOR). Add `!` immediately before the colon, include a `BREAKING CHANGE:` footer describing the change, or use both. For example, `feat(api)!: drop legacy tokens`.

### Writing and history

- Keep each commit atomic. Separate unrelated refactors and formatting changes.
- Aim for 50 characters or fewer in the entire subject. Use the imperative mood (`add`, `fix`, `remove`) and omit the trailing period.
- Leave a blank line before the body and wrap body lines at about 72 characters. Explain why the change matters and any trade-offs. Put ticket or issue references in the body or trailers.
- Use `git commit --amend` or interactive rebase to clean up local, unpublished history. Avoid rewriting shared or public branches.
