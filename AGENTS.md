# AGENTS.md — Working conventions for hok

## Pre-commit checklist

Before every commit, run **both** in order:

```sh
cargo clippy --fix --allow-dirty
cargo fmt
```

If clippy introduces changes, re-run `cargo fmt` afterwards.  
Only commit when both pass without warnings.

## Push policy

Never push to remote unless explicitly asked.  
Commit locally only — the user decides when to push.

## Commit message format

```
<type>(<scope>): <short description>

[optional body: bullet points for what and why, not how]

[skip ci]
```

### Types

| Type       | When to use                              |
|------------|------------------------------------------|
| `feat`     | New feature or user-facing addition      |
| `fix`      | Bug fix                                  |
| `refactor` | Code change that is neither feat nor fix |
| `style`    | fmt-only, clippy-only, formatting        |
| `chore`    | CI, deps, tooling, maintenance           |
| `docs`     | Documentation only                       |

### Scope

Lowercase, matches the crate or module name, e.g. `list`, `status`, `cli`, `libscoop`, `archive`, `bucket`.

### Body

- Explain **what** changed and **why**, not how.
- Use `- ` bullet points.
- If CI should be skipped (formatting-only, docs, etc.), append `[skip ci]` at the end.

### Examples

```
feat(archive): add native 7z extraction via sevenz-rust2

- Integrate sevenz-rust2 for native .7z archive extraction
- Add use_external_7zip config flag to control extraction backend

[skip ci]
```

```
fix(list): resolve unknown bucket for packages installed by Scoop

When a package is installed by the original Scoop, its install.json
lacks a bucket field. Fall back to URL-path parsing and bucket scan.

[skip ci]
```

## Working style

### Be systematic

- One logical change per commit.
- If a fix requires a refactor, do the refactor first in its own commit.

### Be sceptical

- Every surprising claim needs evidence (test output, compiler error, log).
- Every hidden assumption needs a tag (`TODO`, `FIXME`, `HACK`).
- Do not guess — trace the code path and verify.

### Be conservative

- If unsure about a behaviour, do not "complete" the missing part with imagination. Add a `FIXME` and move on.
- Prefer small, safe changes over large rewrites.

### Be useful

- Write for the next agent (or yourself in a month), not for the moment.
- Write for implementation, not for literary quality.
- Name things by what they do, not how they do it.

## Rust conventions

- `crate::` imports for internal crate references.
- Errors use `crate::error::Fallible` and `crate::error::Error`.
- Public API gets doc comments (`///`); internal items are `pub(crate)`.
- Match existing patterns: look at neighbouring files before writing new code.

## Acceptance criteria

The work is done when:

- the code compiles (`cargo build`)
- `cargo fmt` produces no diff
- `cargo clippy` produces no warnings
- relevant tests pass (`cargo test -p libscoop`)
- the behaviour is demonstrable (a CLI invocation or a test assertion)
