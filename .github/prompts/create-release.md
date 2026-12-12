---
name: create-release
description: Create and publish a patch, minor, or major release
---

# Create a Release

Ask the user one question before doing anything else:

> Which release type should I create: patch, minor, or major?

Wait for an explicit valid choice (`patch`, `minor`, or `major`, case-insensitive);
do not infer the release type from repository state or begin release work before
receiving it.

## Prepare the release

Read `AGENTS.md`, `.github/workflows/release.yml`, `pyproject.toml`, and the
latest entries in `CHANGELOG.md`. Publication happens only through the
trusted-publishing workflow in `.github/workflows/release.yml`: never run
`uv publish` or `gh release create` locally, and do not upload distributions
from the developer's machine.

1. Verify `gh` authentication, fetch and prune `origin`, and inspect the working
   tree. Preserve unrelated local changes; use a clean worktree if needed.

2. Start from `origin/main` and confirm that `pyproject.toml`, the latest GitHub
   release tag, and the latest PyPI release match the expected current stable
   version. Versions and tags use the unprefixed `x.y.z` form (no `v` prefix).

3. Preview the bump with `uv version --bump <patch|minor|major> --dry-run`,
   create branch `release-x.y.z`, and apply it with
   `uv version --bump <patch|minor|major>` (never edit `uv.lock` by hand).

4. Review commits and merged pull requests since the latest release, and add a
   new `## x.y.z` section at the top of `CHANGELOG.md` matching its existing
   style (unprefixed heading without a date, and a blank line between entries).
   Include every user-facing change and do not invent entries.

5. Prepare a temporary release-notes file matching the new `CHANGELOG.md` entry
   body (without the `## x.y.z` heading) outside the repository, or keep it
   untracked so it is not committed, to update the GitHub release after
   publication.

6. Check open code-scanning alerts
   (`gh api repos/IndrajeetPatil/crosszip/code-scanning/alerts`). Fix legitimate
   findings before release, or dismiss alerts only when repository evidence
   supports the documented reason (`false positive`, `won't fix`, or
   `used in tests`; see `AGENTS.md` for reusable-workflow pinning alerts) via
   `gh api -X PATCH repos/IndrajeetPatil/crosszip/code-scanning/alerts/<number> -f state=dismissed -f dismissed_reason="..."`.

## Validate and merge the release pull request

Run `make check-package`, `make build-docs`, `make hooks`, and `git diff --check`,
confirm that the built artifacts in `dist/` use the `x.y.z` version, remove
untracked build artifacts if desired, and commit only the intended version,
lockfile, and changelog changes.

Push `release-x.y.z` and open a pull request against `main` whose title includes
the version and whose body lists the release notes and validation, then follow
the PR and merge rules in `AGENTS.md`. Confirm `origin/main` contains the release
commit before publishing.

## Publish and verify

Dispatch the trusted-publishing workflow from `main`:

```bash
gh workflow run release.yml --ref main
```

Watch the resulting run to completion and inspect logs if it fails; do not retry
blindly if a tag or package version may already have been published.

After the workflow succeeds:

- Verify the exact version on PyPI by installing it in an isolated `uv`
  environment and checking its installed metadata.

- Verify the GitHub release tag and target commit.

- Replace the generated GitHub release notes with the prepared notes so they
  match `CHANGELOG.md` exactly.

- Re-inspect the GitHub release to confirm its title, tag, body, and assets.

Report the pull request, merge commit, workflow run, GitHub release, PyPI
version, and validations. Do not claim publication succeeded until both GitHub
and PyPI are verified.
