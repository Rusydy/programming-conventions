---
paths:
  - "**/CHANGELOG.md"
  - "CHANGELOG.md"
  - "**/Keikakusho*.md"
  - "Keikakusho*.md"
  - "**/TICKET-*.md"
  - "**/docs/decisions/*.md"
  - "docs/decisions/*.md"
  - "**/decisions/[0-9][0-9][0-9][0-9]-*.md"
---
# SDLC conventions (every project)

Plan, track, record and release in the same shape every time. This file is a digest of the notes in the `sdlc-conventions` folder of the programming-conventions repository, which hold the reasons and sources. Read the matching note before a large change or when a rule here is unclear. The digest was synced with the notes on 2026-12-13; update it by hand whenever a note changes.

Writing a commit message, a tag or a release touches none of the files above, so read this rule first before you commit, tag, release or write a plan.

## Principles

- The repository is the record: plan, decisions, changelog and tags live next to the code.
- One change, one reason: one ticket per branch, one logical change per commit, mechanical changes in their own commits.
- A version number is a promise. A published version and a pushed tag are never changed.
- Ask, do not guess. An undecided point is raised with the owner at once. Never write an "open questions" section, and never record a decision the owner has not made.
- You propose; the owner commits. Commit, push, tag, merge, publish and deploy only when the owner asks.

## Keikakusho (plan) and tickets

- One plan per project, `Keikakusho.md` (or `Keikakusho-<topic>.md` when a folder holds several). Title line `# 計画書 — <name> (<repo or area>)`, then a bullet list of fields (`- **Date**: 2026-11-26`; lines without bullets render as one paragraph): Date (ISO) and Author (required), Evidence (link to the analysis that led to the plan, required when there is one), optional Code base, Run it locally, Companion plan, Test cases, and for plans with phases and gates Version (`MAJOR.MINOR`: major when scope, phases or stack change) and Status, then a rule.
- Numbered sections in this order: 1 Purpose, 2 Functional requirements, 3 Non-functional requirements, 4 Constraints, 5 System overview, 6 Tech stack, 7 Data model, 8 Module design, 9 Commands, 10 Screens and output, 11 Error handling design, 12 Test plan, 13 Delivery plan, 14 Risks and mitigations, 15 Decisions, 16 Out of scope, 17 Glossary. A section that does not apply stays, marked "Not applicable" with a reason. Every section heading is Title Case with its Japanese gloss, as `## 2. Functional Requirements (機能要件 - Kinō yōken)`.
- Write "Section 15", never a symbol. Requirements are checkable statements. Constraints are facts with a date.
- Sections 2 and 3 are tables `| ID | Requirement |` with IDs `FR-01` and `NFR-01` (zero-padded, never reused, a dropped one marked Withdrawn) and RFC 2119 words in capitals (SHALL, SHALL NOT). Split Section 2 under subheadings when long; always group Section 3 by quality (Performance, Reliability, Maintainability, Security, Accessibility), one table each with its gloss. Mark an unaccepted requirement *Proposed*.
- Section 4 is a table `| ID | Constraint | Detail |` (`C-01`, a short name, the fact with its date). Section 14 is `| Risk | Likelihood | Mitigation |` (High, Medium, Low). Section 16 is `| Skipped | Add when |` under the sentence "Each line is skipped on purpose and has the condition that brings it back." Other tables: phases, tickets, decisions, glossary; Section 11 is case and response. Section 6 is prose. Sections 5 and 7 to 10 are prose, lists, diagrams and code; no table where a sentence is clearer. Label a diagram fence `plaintext`. Separate every section with `---`.
- Check a plan with `agent-rules/check-keikakusho PLAN.md` (in the programming-conventions repository) after writing or editing it, and fix every line it reports. It checks the shape, the tables, the IDs and the references; it cannot judge content.
- Phases are `P1`, `P2`, named by result, each ending at a gate `G1`, `G2` (the owner decides). A phase has a ticket table: Ticket, Deliverable, Done when. "Done when" is observable (a command passes, a file exists, a number is measured).
- Two stages, named at the start of Status: `Draft` and `Agreed on <date>` (only the owner agrees). In a draft the plan changes freely. An agreed plan is frozen except its Status line: every new idea, change or decision goes in `next-development.md` beside it, for the next version, which starts as a draft. Settle what a ticket would have to ask before the plan is agreed. If the agreed plan blocks a ticket, mark it Blocked and ask.
- Tickets: `tickets/Phase-0N/TICKET-PN-NN.md`, title `# TICKET-P1-02: <deliverable>`. One ticket is one change on one branch. **Short form** (draft, and phases not yet current), a bullet list Phase, Status, Start, Branch, then Deliverable, Done when, Notes. **Full form** (current phase of an agreed plan, written before any developer or agent works on it, never start a short ticket): a bullet list Status (To Do, In Progress, Blocked, Done on date, Dropped), Priority (High, Medium, Low), Estimated effort, Blocks, Related (plan sections and requirement IDs), then, separated by `---`: Problem, Acceptance Criteria (a checklist, tests included, expanding the plan's "Done when"), What to Implement (a `###` per part with the code or config that shows its shape; steps in words when the owner wants to write the code), Verification (commands with expected results). Add `## Progress on <date>` once work starts (`Done:`, `Not run:`, `Found:`, `Blocked:`). The plan wins over a ticket. A defect outside the ticket becomes its own ticket.
- IDs stay out of the code: plan and ticket IDs belong in the plan, tickets, commits and pull requests, never in comments, test names, test data or messages. The full rule and its exceptions are in `~/.claude/rules/comments.md` (note `sdlc-conventions/07-comments.md`).
- Decisions (Section 15): a table of `#`, Decision, Date, Where, in the order taken. Never reuse a number; a withdrawn decision stays with "Withdrawn on date: why". When a decision is taken, change every dependent section in one pass and verify by searching for the old wording.
- These are for a draft: change every dependent part in one pass. Raise the version and date, update Status. Move history and research to `archive/` with a dated name. Do not change a decision or a gate yourself; propose it. Do not mark a ticket Done before the owner has reviewed it. Name what was run and what was not in Progress.

## Changelog

- `CHANGELOG.md` at the root, Keep a Changelog 1.1.0, newest first, `## [Unreleased]` on top, then `## [1.2.0] - 2026-11-26` (ISO date of the tag). Comparison links at the bottom (`/compare/v1.1.0...v1.2.0` on GitHub, `/-/compare/...` on GitLab). A pulled release gets `[YANKED]` after the date.
- Only these headings, in this order, and none that is empty: Added, Changed, Deprecated, Removed, Fixed, Security.
- Write for the user, one line per change, no commit-log text, no refactors, tests, CI or invisible dependency bumps. A breaking change starts with `**Breaking:**` and says what to do instead. Name the replacement and removal version of a deprecation.
- The author writes the entry in the same pull request, under `Unreleased`. Draft it from the diff and show it to the owner; do not invent effects. Released sections are never edited, except for `[YANKED]`, typos and links.

## Semantic Versioning

- `MAJOR.MINOR.PATCH`, tag `vMAJOR.MINOR.PATCH`. Major: incompatible public API change. Minor: backward-compatible feature or deprecation. Patch: backward-compatible fix. Raise one number per release; the highest kind of change wins.
- Declare the public API in the README ("Versioning"). For an application it is the behaviour users rely on, the file formats and the configuration; a change that makes an existing file unreadable is major.
- Below 1.0.0: a breaking change raises the minor number, a feature or fix raises the patch number. Release 1.0.0 when others depend on the API or it runs in production.
- Pre-release `1.0.0-rc.1` sorts before `1.0.0`; build metadata `+x` is ignored in precedence. Deprecate in a minor, remove in the next major, keep at least one minor.
- `fix` gives a patch, `feat` a minor, `!` or a `BREAKING CHANGE:` footer a major.
- One source of truth: Go has the tag only (major 2 and above adds `/v2` to the module path); Node `package.json` (no `v`); Python `pyproject.toml` in PEP 440 form (`1.4.2rc1`); Gradle `version` with `-SNAPSHOT` for development; Docker tags `1.4.2`, `1.4`, `1` (no `+`; use `_`). CI fails when the tag and the manifest differ. A service reports its version in a version endpoint and at start-up.

## Git and commits

- `main` is always releasable and changes only by pull request, squash-merged, with the pull request title as the commit message. Branches are short-lived: `<type>/<short-kebab>` (`feat/pin-results`) or the ticket (`p1-02-launch-from-source`). Rebase, do not merge `main` in; push with `--force-with-lease`. Never rewrite pulled history; undo with `git revert`.
- Commit message: `<type>[(scope)][!]: <subject>`, blank line, body that says why, wrapped at 72, then footers (`Refs: #12`, `BREAKING CHANGE: ...`). Types: feat, fix, perf, refactor, docs, test, build, ci, style, chore, revert. Subject in the imperative, no full stop, aim for 50 characters, never over 72. One logical change per commit; no "wip", "fix" or "update". A vulnerability fix in a dependency is `fix(deps)`.
- Pull request description: What and why (link the ticket), How it was checked (commands, and what was not run), Changelog (the entry or "none"), Notes for the reviewer. Split a change over about 400 changed lines unless it is one mechanical change.
- Never commit secrets, `.env`, keys or credential files; warn if asked to. Never skip hooks. When asked to commit, show the message and end it with the attribution line the environment requires.

## Decision records

- Write one for a hard-to-reverse decision, a change of boundary, a trade between qualities, a departure from the conventions, or a choice that will be asked about. Not for what a convention or formatter settles.
- `docs/decisions/NNNN-title-in-kebab-case.md`, four digits from `0001`, never reused, with an index `README.md` (#, Title, Status, Date).
- Headings in order: Title (`# 0007. Use SQLite for local state`), Status/Date/Deciders/Plan, Context (facts), Options considered (at least two, with costs), Decision (`We will ...`), Consequences (include bad ones and what would reopen it). Status: Proposed, Accepted, Deprecated, Superseded by NNNN.
- An accepted record is not edited except its status. Change a decision with a new record and link both ways. Planning-time decisions go in the plan's Section 15; later ones get a record, and the plan row links to it while the plan is a draft. Draft as `Proposed` until the owner accepts.

## Release

1. Check `main` is green and security findings are read; `[Unreleased]` is complete; the plan is current.
2. Choose the version from the changes, and state the reason. A script computes it: `git cliff --bumped-version` (git-cliff), with `features_always_bump_minor = false` and `breaking_always_bump_major = false` in `cliff.toml` below 1.0.0. Do not count commits yourself or let a tool tag or publish unattended. Compare the suggestion with the `[Unreleased]` entries, and let the owner confirm.
3. On a release branch, rename `Unreleased` to the version and date, add a new empty `Unreleased`, update the links, bump the manifest, commit `chore(release): vX.Y.Z`, squash-merge.
4. Tag the merge commit with an annotated tag `vX.Y.Z`, push it. Never move or delete a pushed tag.
5. The pipeline builds once from the tag and publishes. Release notes are the changelog section, copied. Deploy to staging, smoke check, then production by hand; check health, version and logs.
6. Rollback by deploying the previous tag. A bad package release is replaced by the next patch and marked `[YANKED]`; never delete it.
7. A release candidate `vX.Y.Z-rc.1` that passes is released as the same commit; the artefact is retagged, not rebuilt.
8. Hotfix from `main` if it holds only shippable work; otherwise from a `release/X.Y` branch off the last tag, then merge the changelog back.
9. Prepare the release and stop before the commit, tag, push, release notes and deploy until the owner asks. Report each step as done or not run.
