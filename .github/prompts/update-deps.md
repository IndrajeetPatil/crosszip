---
name: update-deps
description: Update dependencies and ensure the codebase is compatible with the latest versions
---

# Update Dependencies

Run `make update-deps` to refresh `uv` dependencies and `prek` hook revisions, then fix any breaking API changes, type errors, lockfile drift, coverage regressions, or lint failures until `make check-package` and `make hooks` pass.

- Bump minimum versions of updated dependencies in `pyproject.toml`, and keep all dependency lists alphabetically sorted.

- Keep `uv` version bounds in sync across `pyproject.toml` (`required-version` and `uv_build`) and `tests/benchmarks/README.md`.

- Keep matching tool versions in `prek.toml` (such as `ruff`, `ty`, and `unref`) aligned with `pyproject.toml`. `make update-deps` runs `prek update --freeze`, which pins commit SHAs with `# frozen: <tag>` comments; never rewrite a frozen `rev` back to a mutable tag.

- Check the latest release in `IndrajeetPatil/workflows` (`gh release view --repo IndrajeetPatil/workflows`) and update every reusable workflow call in `.github/workflows/` to that release's full commit SHA with a `# vX.Y.Z` comment, alongside any standalone actions. Never leave any workflow or action unpinned or on `@main`. Run `make actions-lock` after changing any workflow `uses:` reference so `.github/workflows/actions.lock` stays in sync.

- Review changelogs and current documentation for upgraded libraries and CLIs. Apply small compatibility simplifications only when they reduce local complexity or remove a workaround, rerunning affected checks after each change, and keep `AGENTS.md`, `.github/prompts/`, and `.agents/skills/` aligned whenever upgraded tool flags, behaviors, or capabilities change.

## Pull request

In the PR body, list dependency groups changed, compatibility fixes made, validation commands that passed, and key refactorings.
