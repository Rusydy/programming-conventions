# Git, Branches and Commit Messages

## Summary

The default branch is always releasable, and it changes only by pull request. Work happens on a short-lived branch, one ticket or one topic per branch. Every commit message follows Conventional Commits 1.0.0: a type, an optional scope, a short subject and, when the reason is not obvious, a body that says why. A pull request is squash-merged, so the default branch has one commit per change, and the pull request title is that commit's message. That message drives the version bump and helps the author write the changelog entry. An assistant commits, pushes and tags only when the owner asks.

## Rules

### Branches and merging

- **One default branch**, called `main`. It builds, passes its tests and could be released at any moment. Nobody pushes to it directly, and a failing build on it is fixed before anything else.
- **Branch from the default branch, and keep the branch short.** A branch that lives longer than a few days is split into smaller changes, or rebased onto `main` every day.
- **Name a branch `<type>/<short-description>`**, in lower-case kebab-case, with the same types as commits: `feat/report-templates`, `fix/empty-first-section`. For a ticket of a [Keikakusho](02-keikakusho.md#tickets), use the ticket: `p1-02-launch-from-source`. A branch with a ticket needs no type, because the ticket says what it is.
- **One branch, one change.** A mechanical change (a formatter run, a rename, a dependency bump, a move of files) is on its own branch or in its own commit, so that a review shows the change and not the noise.
- **Open a pull request for every change**, even in a one-person project. The pull request is where CI runs, where the description is written and where the changelog entry is checked. Pull requests and merge requests are the same thing in these notes.
- **Merge by squash.** The default branch has one commit per pull request. Set the platform's squash commit message to use the pull request title and description, and set "delete the branch after merge".
- **Rebase, do not merge `main` into a branch.** `git rebase main` keeps the branch's history linear. After a rebase, push with `git push --force-with-lease` and never with `--force`.
- **Never rewrite history that others have pulled**: `main`, a release branch or a branch someone else works on. A bad commit on `main` is undone with `git revert`, which adds a commit.
- **Protect the default branch** on the platform: no direct pushes, no force pushes, CI must pass, one approval where there is a second person.

### Commit messages

A commit message follows [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>[optional scope][!]: <subject>

[optional body]

[optional footers]
```

- **Type** is one of:

  | Type | Use it for | Bump |
  | ---- | ---------- | ---- |
  | `feat` | A new feature for the user | Minor |
  | `fix` | A bug fix for the user | Patch |
  | `perf` | A change that makes it faster or smaller | Patch |
  | `refactor` | A change to the code that neither fixes a bug nor adds a feature | None |
  | `docs` | Documentation only | None |
  | `test` | Adding or correcting tests | None |
  | `build` | The build system, dependencies and packaging | None |
  | `ci` | The pipeline and its configuration | None |
  | `style` | Formatting and white space only, with no change to the meaning | None |
  | `chore` | Anything else that does not touch the product, such as `chore(release)` | None |
  | `revert` | A revert of an earlier commit | As the reverted type |

  A dependency bump that fixes a vulnerability is `fix(deps)`, because the user is affected.
- **Scope** is a noun in brackets that names the part of the project: `feat(export):`, `fix(parser):`. Use a short list of scopes per project, and write it in `CONTRIBUTING.md`. Omit the scope when the change is not in one part.
- **A breaking change** has `!` before the colon, a `BREAKING CHANGE:` footer, or both: `feat(api)!: remove the v1 endpoints`. The footer says what the user must do. `BREAKING CHANGE` is upper case, as the specification requires.
- **Subject:** the imperative mood ("add", not "added" or "adds"), no full stop at the end, lower-case after the colon unless it starts with a proper noun. Aim for 50 characters, and never go over 72. The subject finishes the sentence "If applied, this commit will ...".
- **Body:** separated from the subject by a blank line, wrapped at 72 characters. It says **why** the change was made, and what was considered and left out. The diff says what changed. A body is optional for a one-line change and required for one whose reason is not plain from the subject.
- **Footers** are `Token: value` lines after a blank line: `Refs: #123`, `Closes: #123`, `BREAKING CHANGE: ...`, `Co-Authored-By: Name <address>`.
- **One logical change per commit.** If the subject needs "and", split the commit. A commit that does not build or breaks the tests is not made, so that `git bisect` works.
- **No commit says** "wip", "fix", "update" or "changes". A work-in-progress commit on a branch is cleaned up before review with `git commit --fixup` and `git rebase --autosquash`, or by the squash.

Examples:

```text
feat(export): add CSV export of a report

The toolbar had only JSON. Users who open a report in a spreadsheet had
to convert it by hand. The delimiter is a comma, and a field that holds
a comma or a line break is quoted as RFC 4180 describes.

Refs: #41
```

```text
fix(report)!: reject a section id that is not a UUID

A section id was accepted as any string, so two reports could merge to
the same id and lose a section. Files that hold other ids must be
migrated with `harbor migrate section-ids`.

BREAKING CHANGE: a report with a section id that is not a UUID no longer
opens until it is migrated.
```

### Pull requests

- **The title is the commit message** of the squash: `type(scope): subject`, within 72 characters. A check on the pull request enforces the form (`commitlint` or the platform's own rule).
- **The description has four parts**, in this order:
  1. **What and why:** two or three sentences, with a link to the ticket or the plan section.
  2. **How it was checked:** the commands that were run and what they printed. Say which checks were not run, and why.
  3. **Changelog:** the entry added to `CHANGELOG.md`, or "none, no user-visible change".
  4. **Notes for the reviewer:** where to look first, and anything that looks wrong and is on purpose.
- **Keep it reviewable in one sitting.** A change over about 400 changed lines, not counting generated files and lock files, is split unless it is one mechanical change.
- **The author reads the diff first**, as the reviewer would, before asking for a review. An assistant does the same and reports what it found.
- **Review for:** the change does what the ticket says, tests cover it, the changelog entry is right, no secret or debug code is in the diff, and the plan is updated if a decision changed.
- **A comment is answered**, with a change or with a reason. The reviewer resolves it.

### Commits by an assistant

- **An assistant does not commit, push, tag or merge unless the owner asks.** It stages nothing on its own.
- **When asked to commit**, it writes the message in the form above, shows the message, and ends it with the attribution line that its environment requires.
- **It never skips hooks** (`--no-verify`), never rewrites published history, and never force-pushes.
- **It does not commit files that likely hold secrets** (`.env`, credentials, private keys) and warns when asked to.

### What is never committed

- **Secrets:** keys, tokens, passwords and `.env` files. A secret that was committed is treated as leaked: rotate it, then remove it from the history if the repository is shared ([secrets](../infra-conventions/08-secrets-and-configuration.md)).
- **Generated and local files:** build output, caches, editor settings and machine paths go in `.gitignore`. A generated file that must be committed (a lock file, the generated bindings) is committed in its own commit.
- **Large binaries** that change often. Use the platform's large-file storage or an artefact registry.

### Tags

Tags are covered with the release in [the release note](06-release-process.md#rules-for-tags): annotated, named `vMAJOR.MINOR.PATCH`, on the release commit, and never moved.

### Checks

Automate what a tool can check, in a local hook and again in CI:

- The pull request title and each commit message match Conventional Commits (`commitlint`).
- The branch name matches the pattern.
- No secret is in the diff (`gitleaks`), as the [infrastructure set](../infra-conventions/10-ci-cd-and-deployment.md) describes.
- The formatter and the linters of the language set pass.

## Sources and raw notes

Pages read on 2026-11-26:

- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/): the grammar (type, optional scope, optional `!`, colon and space, description, body, footers), the `BREAKING CHANGE` footer in upper case, `feat` and `fix` and their link to the minor and patch numbers.
- [Semantic Versioning 2.0.0](https://semver.org/): the meaning of the bumps in the table.

Sources named and not re-read for this note: the Git documentation on [`SubmittingPatches`](https://git-scm.com/docs/SubmittingPatches) (the imperative mood, a short subject, a body that explains why) and on `git rebase --autosquash`, `git commit --fixup` and `git push --force-with-lease`; the `@commitlint/config-conventional` type list for the types other than `feat` and `fix`, which the specification allows but does not define.

Where this repository adds to the sources: the 50 and 72 character limits, the branch names, squash merge for every project, the 400-line guide for a pull request and the rules for an assistant. They are listed in the [principles note](01-principles-and-sources.md#decisions-to-review).
