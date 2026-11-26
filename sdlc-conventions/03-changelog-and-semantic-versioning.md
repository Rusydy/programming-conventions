# Changelog and Semantic Versioning

## Summary

Every project that is released keeps a `CHANGELOG.md` in the format of Keep a Changelog 1.1.0 and numbers its releases by Semantic Versioning 2.0.0. The changelog is for people who use the project: it says what changed for them, newest first, grouped by kind. The version number says how risky the upgrade is. The author of a change writes its changelog entry in the same pull request, under `Unreleased`. The release cuts `Unreleased` into a dated version. A version, once published, is never edited.

## Rules

### Changelog

#### The file

- **`CHANGELOG.md` is at the root of the repository**, in Markdown, in English.
- The file starts with a title and a two-line preamble, then an `Unreleased` section, then releases with the newest first:

```markdown
# Changelog

All notable changes to this project are recorded in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Export a report as CSV from the report toolbar.

## [1.2.0] - 2026-11-26

### Added

- Save a report as a template.

### Changed

- **Breaking:** the `--format` option of `export` no longer accepts `tsv`; use `--delimiter tab`.

### Fixed

- A report with an empty first section no longer fails to open.

## [1.1.0] - 2026-10-30

### Security

- Update the HTTP server to fix a request-smuggling issue (CVE-2026-0000).

[Unreleased]: https://gitlab.com/example/project/-/compare/v1.2.0...HEAD
[1.2.0]: https://gitlab.com/example/project/-/compare/v1.1.0...v1.2.0
[1.1.0]: https://gitlab.com/example/project/-/tags/v1.1.0
```

- **Dates** are ISO 8601 (`2026-11-26`), the day the tag is created.
- **Each version heading** is a link reference to the comparison between the previous tag and this one. The first release links to its tag. The `Unreleased` link compares the last tag with `HEAD`. On GitHub the comparison path is `/compare/v1.1.0...v1.2.0`, and on GitLab it is `/-/compare/v1.1.0...v1.2.0`.
- **A version that was pulled** keeps its place and gets `[YANKED]` after the date: `## [1.2.1] - 2026-11-27 [YANKED]`. It is not deleted, because people have it installed.

#### Change types

Use only these six headings, in this order, and leave out a heading that has no entries:

| Heading | Use it for |
| ------- | ---------- |
| Added | A new feature |
| Changed | A change to an existing feature |
| Deprecated | A feature that will be removed in a later release |
| Removed | A feature that was removed in this release |
| Fixed | A bug fix |
| Security | A fix for a vulnerability. Say what is affected and give the CVE when there is one |

#### Writing entries

- **Write for the user.** An entry says what the user can now do, what behaves differently or what no longer works, in the words of the product. "Fixed a null pointer in `ResultStore.load`" is for the commit log. "A notebook with an empty first cell no longer fails to open" is for the changelog.
- **One line per change**, in the imperative or in the past tense, used the same way through the file. Start with a capital letter and end with a full stop.
- **A breaking change** starts with `**Breaking:**` and says what to do instead. A breaking change under `Changed` or `Removed` is also a major (or, below 1.0.0, a minor) version bump.
- **A deprecation** names the replacement and the version in which the old form will go.
- **What does not belong:** refactors, test changes, formatter runs, CI changes and dependency bumps with no visible effect. A dependency bump that fixes a vulnerability belongs under Security.
- **Do not paste the commit log.** Squash-merged commit messages are for maintainers. The changelog is edited by hand.
- **Link an issue or a merge request** at the end of the line when a reader may want the discussion: `(#123)`.

#### Who writes it, and when

- **The author of a change writes the entry in the same pull request**, under `## [Unreleased]`. A pull request with a user-visible change and no entry is not ready for review.
- **The reviewer checks the entry** as part of the review: right heading, written for the user, breaking changes marked.
- **The release** moves the `Unreleased` entries under the new version heading ([release](06-release-process.md#steps)). Nobody else edits released sections, except to add `[YANKED]` or to fix a typo or a broken link.
- **An assistant** drafts the entry from the diff and shows it to the owner. It does not invent an effect that the diff does not show.

#### A project with no users yet

A project that has not been released needs no changelog entries. Start the file at the first release with one line under `## [0.1.0]`: "First release." Do not reconstruct the history.

### Semantic Versioning

#### The three numbers

A version is `MAJOR.MINOR.PATCH`, three non-negative integers with no leading zeros, separated by dots. A tag adds a `v` in front: `v1.4.2`.

| Number | Raise it when | Reset |
| ------ | ------------- | ----- |
| MAJOR | You make an incompatible change to the public API | MINOR and PATCH go to 0 |
| MINOR | You add functionality in a backward-compatible way, or mark something deprecated | PATCH goes to 0 |
| PATCH | You make a backward-compatible bug fix | none |

- **Raise only one number per release.** The highest kind of change in the release decides which one.
- **A released version never changes.** Any change, even a typo in the package, is a new version.
- **A release that is wrong is replaced, not edited.** Publish the next patch, and mark the bad one `[YANKED]` in the changelog. Do not move or delete its tag ([tags](06-release-process.md#rules-for-tags)).

#### What the public API is

Semantic Versioning needs a declared public API. Write it down in the README, in a short section called "Versioning", so that a reader knows what the number promises:

| Kind of project | The public API is |
| --------------- | ----------------- |
| Library | Exported functions, types, constants and their documented behaviour |
| Command line tool | Commands, flags, exit codes and the format of output meant for scripts |
| Web service | The documented endpoints, request and response shapes, status codes and the configuration keys |
| Application | The behaviour a user relies on, the format of files it reads and writes, and the configuration it accepts. A change that makes an existing file unreadable is a major change |
| Data format or schema | Every field and its meaning. A new optional field is minor; a removed or renamed field is major |

What is not in the public API (private functions, log wording, internal files) can change in any release.

#### Before 1.0.0

- **Version `0.y.z` is for initial development.** Anything may change at any time. SemVer makes no promise there.
- **This repository's rule for `0.y.z`:** a breaking change raises `y`, and a feature or a fix raises `z`. This keeps the number informative before the API settles.
- **Release `1.0.0`** when the software is used in production, or when other people depend on its API, or when you decide that the API is stable. Say so in the changelog entry for `1.0.0`. Do not stay at `0.x` for years to avoid the promise.

#### Pre-releases and build metadata

- A **pre-release** adds a hyphen and dot-separated identifiers: `1.0.0-alpha.1`, `1.0.0-rc.2`. It sorts before the release it leads to, and it carries no stability promise. Use `alpha`, `beta` and `rc`, with a number, in that order.
- **Build metadata** adds a plus sign: `1.0.0+20261126`. It is ignored when versions are compared, so two versions that differ only in it have the same precedence. Do not use it to tell releases apart.
- **Compare versions** number by number, from the left: `1.9.0 < 1.10.0 < 2.0.0`. A pre-release sorts before its release: `1.0.0-rc.1 < 1.0.0`.
- **Pre-releases do not go in the changelog** as their own sections. Their changes join the final release's entry. A project that publishes release candidates to users may keep a section for each one, and it removes them at the final release.

#### Deprecation

- **Deprecate before you remove.** A feature is marked deprecated in a minor release, named under `Deprecated`, and removed in the next major release.
- **A deprecated feature stays for at least one minor release**, and the deprecation message names the replacement.
- A **security fix** may remove a feature in a patch or minor release when keeping it would harm users. The entry says why, under `Security`.

#### Choosing the number

Decide the number from the changes since the last tag, with the highest kind winning:

| The release contains | The number goes |
| -------------------- | --------------- |
| Any breaking change (a `Removed`, a `**Breaking:**`, a commit with `!`) | Major (minor below 1.0.0) |
| Any feature (an `Added`, a `feat:` commit), and no breaking change | Minor (patch below 1.0.0) |
| Only fixes (a `Fixed`, a `Security`, `fix:` commits) | Patch |

[Conventional Commits](04-git-and-commits.md#commit-messages) map to this table: `fix` is a patch, `feat` is a minor, and a `!` or a `BREAKING CHANGE:` footer is a major. A tool may suggest the number, and the owner confirms it against the changelog.

### Where the version is written

The version has one source of truth, and everything else reads or checks it.

| Ecosystem | Source of the version | Tag | Notes |
| --------- | --------------------- | --- | ----- |
| Go module | The Git tag only; there is no version in `go.mod` | `v1.4.2` | From major version 2 on, the module path ends in `/v2`, and the import paths follow. A pre-release tag such as `v1.4.2-rc.1` is allowed |
| Node and TypeScript | `version` in `package.json` | `v1.4.2` | npm uses Semantic Versioning without the `v`. `npm version` can set it, and it can create the tag |
| Python | `version` in `pyproject.toml` | `v1.4.2` | Python follows [PEP 440](https://peps.python.org/pep-0440/), where a pre-release is `1.4.2rc1`, not `1.4.2-rc.1`. The tag and the changelog heading use the PEP 440 form of the same release (`v1.4.2rc1`) |
| Kotlin and Gradle | `version` in the build file or `gradle.properties` | `v1.4.2` | A development build uses the `-SNAPSHOT` suffix. A release drops it |
| Docker image | The tag of the image | `1.4.2` | Tag the same image `1.4.2`, `1.4` and `1`. A Docker tag cannot hold a plus sign, so write `+` as `_` or put the build number in a label. Production pins the full version and the digest ([CI/CD](../infra-conventions/10-ci-cd-and-deployment.md)) |

- **The tag and the manifest agree.** CI fails a tag build when the version in the manifest differs from the tag (without its `v`).
- **A running service reports its version**, from the same source, in a health or version endpoint and in its logs on start-up, so that "which version is this" has an answer.

### Checks

- A pre-merge check fails a pull request that changes user-visible behaviour and does not touch `CHANGELOG.md`. A label such as `no-changelog` is the escape for changes with no user-visible effect.
- A release check confirms that `CHANGELOG.md` has a section for the tag's version and that the date is today's date or earlier.
- A linter (`markdownlint`) checks the file's headings. The heading rule for `Unreleased` and the six change types is checked by a short script in the release job.

## Sources and raw notes

Pages read on 2026-11-26:

- [Semantic Versioning 2.0.0](https://semver.org/): the three numbers, "Major version zero (0.y.z) is for initial development", "Version 1.0.0 defines the public API", that a released version must not be modified, pre-release and build metadata, and precedence.
- [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/): the guiding principles, the `Unreleased` section, the six change types, ISO dates, the comparison links and the `[YANKED]` tag.
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/): the mapping of `fix`, `feat` and breaking changes to the three numbers.
- [Go modules: version numbers](https://go.dev/doc/modules/version-numbers): the meaning of the numbers for a Go module, and pre-release versions.

Sources named and not re-read for this note: [PEP 440](https://peps.python.org/pep-0440/) (the form of a Python pre-release) and the Docker documentation on image tags.

Where this repository adds to the sources: the rule for `0.y.z` (a breaking change raises the minor number), the declared public API per kind of project, the hand-written changelog in the pull request and the checks. Those are one developer's choices, listed in the [principles note](01-principles-and-sources.md#decisions-to-review).
