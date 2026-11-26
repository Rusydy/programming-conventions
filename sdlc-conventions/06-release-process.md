# Release Process

## Summary

A release is the same short sequence every time: check that the default branch is ready, choose the version, cut the changelog, bump the version in one commit, tag that commit, let the pipeline build and publish the artefact, deploy it, check it and write the notes. The artefact that was tested is the artefact that ships, and it is built once, from the tag. A release can be undone by deploying the previous version. A tag, once pushed, is never moved or deleted. A bad release is replaced by the next patch, and the changelog says that it was pulled.

## Rules

### Before you start

- The default branch is green: the last pipeline on `main` passed, including the security jobs, whose findings have been read.
- Every change since the last tag is in a merged pull request, and nothing else is in flight that must go in this release.
- `CHANGELOG.md` has entries under `## [Unreleased]` for every user-visible change, and they read well. Read them as a user would.
- The [Keikakusho](02-keikakusho.md) is up to date, and if the release ends a phase, its gate is passed and the Status line is changed.
- For a service, the [backup and rollback](../infra-conventions/12-backups-and-recovery.md) paths are known to work, and a database migration in this release has a way back or is marked one-way in the changelog.

### Steps

Follow these in order. Each step is a command or a check, and none is skipped for a small release.

1. **Choose the version** from the changes since the last tag, using the [table](03-changelog-and-semantic-versioning.md#choosing-the-number). The highest kind of change wins. Say the number and the reason before you go on.
2. **Branch** `release/vX.Y.Z` from the default branch, or work on a branch of the form `chore/release-vX.Y.Z`. The release is a pull request like any other change.
3. **Cut the changelog.** Rename `## [Unreleased]` to `## [X.Y.Z] - YYYY-MM-DD`, add a new empty `## [Unreleased]` above it, and update the comparison links at the bottom of the file:

   ```markdown
   [Unreleased]: https://gitlab.com/example/project/-/compare/vX.Y.Z...HEAD
   [X.Y.Z]: https://gitlab.com/example/project/-/compare/vPREVIOUS...vX.Y.Z
   ```

4. **Bump the version** in the manifest, where the [table](03-changelog-and-semantic-versioning.md#where-the-version-is-written) says it lives. A Go module has no file to change.
5. **Commit** both changes in one commit with the message `chore(release): vX.Y.Z`. Open the pull request, let CI pass, and squash-merge it.
6. **Tag the merge commit** on the default branch with an annotated tag:

   ```bash
   git switch main
   git pull --ff-only
   git tag -a vX.Y.Z -m "vX.Y.Z"
   git push origin vX.Y.Z
   ```

   The tag must point at the commit whose manifest and changelog say `X.Y.Z`. A signed tag (`git tag -s`) is welcome where keys are managed.
7. **Let the pipeline build the release.** The tag pipeline builds the artefact once, from the tag, runs the tests and publishes the artefact: a package, a binary, or an image tagged `X.Y.Z`. A release that retags an image already built and tested for the same commit does not rebuild it ([CI/CD](../infra-conventions/10-ci-cd-and-deployment.md)).
8. **Publish the release notes** on the platform. The body is the changelog section of this version, copied and not rewritten:

   ```bash
   awk '/^## \[X\.Y\.Z\]/ { found = 1; next } /^## \[/ { found = 0 } found' CHANGELOG.md | sed '/^\[[^]]*\]: /d' > notes.md
   gh release create vX.Y.Z --title vX.Y.Z --notes-file notes.md
   ```

   On GitLab use `glab release create vX.Y.Z --notes-file notes.md`. Attach the artefacts and their checksums.
9. **Deploy** the tag to staging, run the smoke checks, then deploy the same tag to production by hand, one deployment at a time, as [CI/CD](../infra-conventions/10-ci-cd-and-deployment.md) describes.
10. **Check after the release** (see below).
11. **Close the loop.** Mark the tickets done, update the Status line of the plan, and add a decision record if the release carried a decision that is not recorded.

### Pre-releases

- A release candidate is tagged `vX.Y.Z-rc.1`, goes to staging and to testers, and carries no changelog section of its own.
- **If the candidate passes, release the same commit** as `vX.Y.Z`: the final tag points at the commit that was tested, and the artefact is retagged, not rebuilt. If anything changes, the next candidate is `-rc.2`.
- `alpha` and `beta` are for libraries and tools whose users opt in. A service does not have them.

### Rules for tags

- **Name:** `v` and the full version, `v1.4.2`. A pre-release is `v1.5.0-rc.1`.
- **Annotated:** `git tag -a`, with the version as the message. A lightweight tag carries no date, author or message.
- **On the release commit:** the one that carries the version bump and the dated changelog section.
- **Never moved and never deleted** once pushed. Package managers, mirrors and caches keep a copy of a tag, and a moved tag makes two people with the same version hold different code. If the tag is wrong, publish the next version.
- **One tag per release.** A tag that names a branch, a date or an environment is not a release tag.

### Check after the release

For a service:

- The health check passes, and the version endpoint reports `X.Y.Z`.
- The smoke checklist of the [test plan](02-keikakusho.md#sections) (section 12 of the plan) passes on production.
- The error counters and the logs are quiet for the length of one normal cycle ([logging](../infra-conventions/11-logging-monitoring-and-alerting.md)).
- A migration that ran left the data as expected.

For a library, a tool or an application:

- The published package installs on a clean machine, and `--version` or the equivalent reports `X.Y.Z`.
- The documented example from the README runs.
- The download links and checksums on the release page match the files.

### Rollback

- **A service:** deploy the previous tag with the same script. Do not fix forward under pressure unless the bug is a one-line change that has been tested. A migration that cannot go back needs a restore from backup, and its changelog entry said so.
- **A package or an application:** publish the next patch with the fix. Mark the bad version `[YANKED]` in the changelog, and yank it in the registry where the registry has that feature (it hides the version from new installs and leaves existing ones working). Do not delete it.
- **Write a note:** a short incident entry that says what failed, how it was found, how it was undone and what check was added ([incident response](../infra-conventions/13-incident-response-and-runbooks.md)).

### Hotfixes

- **If `main` holds only changes that are ready to ship**, a hotfix is an ordinary patch release from `main`.
- **If `main` holds unreleased work that is not ready**, branch `release/X.Y` from the last tag, apply the fix there (cherry-pick it from `main` if it was fixed there first), update the changelog on that branch, tag the next patch version and release. Merge the changelog section back into `main` afterwards, so that no entry is lost.
- A hotfix changes only what is needed. It is not the time to bump dependencies.

### Releasing with an assistant

- An assistant **prepares** the release: it proposes the version with its reason, drafts the changelog cut, bumps the version, and runs the checks.
- It **stops before** the commit, the tag, the push, the release notes and the deploy, and asks the owner for each, unless the owner has told it to do the whole release.
- It **never moves a tag**, never force-pushes and never deploys to production without the owner's word that day.
- It reports each step as done or not run. "The pipeline is green" is reported only after the pipeline has been read.

### Release checklist

- [ ] `main` is green, and the security findings are read.
- [ ] `[Unreleased]` is complete and reads well.
- [ ] The version is chosen, with the reason written down.
- [ ] The changelog is cut, the date is today, and the links are updated.
- [ ] The manifest version equals the changelog version.
- [ ] The release commit is merged, and the annotated tag points at it.
- [ ] The artefact was built once, from the tag.
- [ ] The release notes are published, and the artefacts have checksums.
- [ ] Staging passed the smoke checks before production.
- [ ] After the deploy, the health check, the version and the logs are checked.
- [ ] The previous version is known and can be redeployed.
- [ ] Tickets and the plan's Status line are updated.

## Sources and raw notes

Pages read on 2026-11-26:

- [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/): the release practice of moving `Unreleased` entries into a dated version, the comparison links and the `[YANKED]` tag.
- [Semantic Versioning 2.0.0](https://semver.org/): that a released version must not be modified, and that a pre-release sorts before its release.

Sources named and not re-read for this note: the Git documentation for `git tag` (annotated and signed tags, and the advice not to move a published tag, in the section "On Re-tagging"), `gh release create` and `glab release create`; the infrastructure set's notes on [CI/CD](../infra-conventions/10-ci-cd-and-deployment.md), [backups](../infra-conventions/12-backups-and-recovery.md) and [incident response](../infra-conventions/13-incident-response-and-runbooks.md), which this note builds on.

Checked: the `awk` and `sed` pipeline was run on macOS (BSD awk 20200816) against a sample changelog, for the newest and for the oldest version, and printed the body of the named version only, without the link lines at the bottom of the file. The `git`, `gh` and `glab` commands were not run; their text comes from the manuals.

Where this repository adds to the sources: the release commit `chore(release): vX.Y.Z`, the rule that a pre-release's final tag points at the tested commit, and the rules for an assistant. They are listed in the [principles note](01-principles-and-sources.md#decisions-to-review).
