# SDLC Principles and Sources of Truth

## Summary

These notes cover the parts of the software development life cycle that sit around the code: the plan (the Keikakusho), the changelog and version numbers, Git and commit messages, decision records and the release. They are about process, so they apply to every project whatever its language. They are short on purpose. Each note fixes one shape, so that a project, a pull request or a release looks the same on the day you return to it as it did the day you left it.

The set assumes one developer or a very small team, Git as the history, a hosted remote (GitLab or GitHub), and an AI assistant that writes or reviews some of the changes. The notes say what the assistant may do alone and what waits for the owner.

## Rules

### Principles

1. **The repository is the record.** The plan, the decisions, the changelog and the tags live in the repository, next to the code. A decision kept only in a chat, a ticket tracker or a head is lost within a month ([decision records](05-decision-records.md)).
2. **Write the plan before the code, and keep it true.** A change that alters scope, a phase, a constraint or a decision updates the plan in the same change ([Keikakusho](02-keikakusho.md)).
3. **One change, one reason.** A branch holds one ticket, a commit holds one logical change, and a mechanical change (a formatter run, a dependency bump, a rename) is its own commit ([Git](04-git-and-commits.md)).
4. **Write for the reader of the release, not for the author.** The changelog tells a user what changed for them. The commit log tells a maintainer why ([changelog](03-changelog-and-semantic-versioning.md)).
5. **A version number is a promise.** Semantic Versioning says what the number promises. A published version is never changed: a mistake is fixed by the next version ([versioning](03-changelog-and-semantic-versioning.md#semantic-versioning)).
6. **Record the why while it is fresh.** A hard-to-reverse choice gets a short record on the day it is made, with the options that were rejected ([decision records](05-decision-records.md)).
7. **Release the same way every time.** A release is a checklist, not a feeling. The same artefact that was tested is the one that ships, and every release can be undone by deploying the previous one ([release](06-release-process.md)).
8. **Ask, do not guess.** A point the owner has not decided is raised with the owner at once. It is not written into a plan, a record or a changelog as an assumption, and a plan has no "open questions" section.
9. **An assistant proposes; the owner commits.** An assistant writes files and runs checks, and it commits, tags, pushes or publishes only when the owner asks ([Git](04-git-and-commits.md#commits-by-an-assistant)).
10. **Automate the checks; write down the rest.** A linter can check a commit message, a changelog heading or a tag. Whatever cannot be checked goes on a checklist that someone else has tried to follow.

### Order of precedence

When two sources disagree, the lower number wins.

1. The project's own written process (a `CONTRIBUTING.md`, a team agreement, the rules of the hosting platform).
2. The notes in this folder.
3. The specifications the notes build on: [Semantic Versioning 2.0.0](https://semver.org/), [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) and [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).
4. The documentation of the tools: Git, GitLab, GitHub and the language package managers.
5. Common practice, such as Michael Nygard's decision records.

### Applying the notes

- **New projects** follow every note in this folder from the first commit.
- **Existing projects:** adopt the notes when you next touch the thing. Start a `CHANGELOG.md` at the next release and write only that release's entry. Do not rewrite the history of old commits, and do not invent entries for old releases.
- **Mechanical changes** (a first `CHANGELOG.md`, a renamed branch, an index of old decisions) go in their own commits.
- **Generated files** are exempt, such as a changelog or release notes that a tool writes from commit messages and that nobody edits by hand.
- **Repositories owned by others:** follow the conventions that repository documents first.
- **Code and infrastructure:** the language sets say how to write the code, and [infra-conventions](../infra-conventions/01-principles-and-sources.md) says how a pipeline builds and deploys. [Release](06-release-process.md) links to the pipeline and does not repeat it.
- **Agent rule:** a condensed digest of these notes is in [agent-rules/rules/sdlc.md](../agent-rules/rules/sdlc.md). Install it as a user-level Claude Code rule, as [agent-rules](../agent-rules/README.md) describes. Its `paths` field lists globs for `CHANGELOG.md`, the plan and ticket files, decision records and release files, so Claude Code loads it when it uses Read, Write or Edit on a matching file. Writing a commit message or tagging a release touches no such file, so the index block in `CLAUDE.md` tells Claude to read the rule before it commits, tags or releases. The digest is a manual copy: update it in the same change whenever a note here changes, and bump the sync date in its first paragraph. [The comments note](07-comments.md) has its own digest, [agent-rules/rules/comments.md](../agent-rules/rules/comments.md), which loads for source files instead, because comments are written in code and not in the files of the process.

### How the notes fit together

```plaintext
Keikakusho ──► tickets ──► branch ──► commits ──► pull request ──► default branch
 (plan,        (one change   (one       (Conventional   (squash, one       │
  decisions)    per branch)   ticket)    Commits)        commit)           ▼
      │                                                           CHANGELOG [Unreleased]
      ▼                                                                    │
 decision records ◄── a hard-to-reverse choice                             ▼
                                                              release: version, tag, deploy
```

A line in the plan becomes a ticket. A ticket becomes a branch and a pull request. The pull request title is the commit message, and it decides the version bump. The changelog entry is written in the same pull request. The release cuts the changelog, sets the version, tags the commit and deploys it.

### Decisions to review

These are the choices made where the sources leave a choice open or where they disagree. Each one says where to change it.

| # | Decision | Reason | Change it in |
| - | -------- | ------ | ------------ |
| 1 | The plan is one Markdown file named `Keikakusho.md`, with numbered sections in a fixed order | This shape has worked in the author's own projects, and one file is read in one sitting | [Keikakusho](02-keikakusho.md#sections) |
| 2 | Every section heading carries its Japanese gloss, `(目的 - Mokuteki)`, and the plan title starts with 計画書 | The author's plans all use it, so a plan is recognised at a glance. It is a house style, not a requirement of the sources | [Keikakusho](02-keikakusho.md#sections) |
| 3 | A plan has no "open questions" section; an undecided point is asked and then recorded as a decision | A list of open points grows and goes stale; a plan with such lists tends to go stale once the points are decided elsewhere | [Keikakusho](02-keikakusho.md#decisions) |
| 4 | One ticket is one change on one branch, named `TICKET-P1-02` | Keeps review small and ties the branch to the plan | [Keikakusho](02-keikakusho.md#tickets) |
| 5 | The plan version is `MAJOR.MINOR`: major when scope or phases change, minor otherwise | A reader can tell a rewrite from an edit by the number | [Keikakusho](02-keikakusho.md#header) |
| 6 | The changelog follows Keep a Changelog 1.1.0 and is written by hand in the pull request | Generated changelogs list commits, and a commit is not a user-facing change | [changelog](03-changelog-and-semantic-versioning.md#changelog) |
| 7 | While a project is at `0.y.z`, a breaking change raises `y` and a fix or feature raises `z` | SemVer allows anything below 1.0.0; this keeps the number informative | [versioning](03-changelog-and-semantic-versioning.md#before-100) |
| 8 | SemVer for every kind of project, with no CalVer | One scheme to learn; an application's public API is its user-visible behaviour | [versioning](03-changelog-and-semantic-versioning.md#what-the-public-api-is) |
| 9 | The default branch is protected and changes arrive by pull request, squash-merged, even for a solo project | The pull request title becomes the commit message and the changelog's source | [Git](04-git-and-commits.md#branches-and-merging) |
| 10 | Commit subjects are 50 characters to aim for and 72 as a hard limit | Git's own guidance, and the length at which `git log --oneline` stays readable | [Git](04-git-and-commits.md#commit-messages) |
| 11 | Decision records live in `docs/decisions/` and are numbered `0001-...` | The common layout in the ADR community; the number gives the order | [decision records](05-decision-records.md#where-they-live) |
| 12 | A decision taken while planning goes in the plan's Decisions table; one taken after code exists gets a record | Avoids two places for the same decision | [decision records](05-decision-records.md#plan-or-record) |
| 13 | A release commit is `chore(release): vX.Y.Z`, tagged with an annotated tag | One commit carries the version bump and the dated changelog; the tag marks it | [release](06-release-process.md#steps) |
| 14 | A pushed tag is never moved or deleted | Consumers cache tags; SemVer says a released version is never modified | [release](06-release-process.md#rules-for-tags) |
| 15 | git-cliff computes the next version, and the owner confirms it | The rule is mechanical, so a script is cheaper and more consistent than asking an assistant | [release](06-release-process.md#automating-the-version) |

## Sources and raw notes

Pages read on 2026-11-26:

- [Semantic Versioning 2.0.0](https://semver.org/): the rules for the three numbers, major version zero, pre-release and build metadata, and precedence.
- [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/): the file layout, the six change types, `Unreleased` and the `[YANKED]` tag.
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/): the commit grammar and its relation to Semantic Versioning.
- [Go modules: Developing a module, version numbers](https://go.dev/doc/modules/version-numbers): the meaning of each number for a Go module.

Sources named in the notes and not re-read for this set: Michael Nygard, "Documenting Architecture Decisions" (2011), and the [MADR](https://adr.github.io/madr/) template; the Git documentation on [`SubmittingPatches`](https://git-scm.com/docs/SubmittingPatches); [PEP 440](https://peps.python.org/pep-0440/) for Python versions.

The Keikakusho note is derived from the author's own project plans and tickets, not from a published guide. The rules there are this repository's own.
