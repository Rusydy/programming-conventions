---
paths:
  - "**/*.go"
  - "*.go"
  - "**/*.py"
  - "*.py"
  - "**/*.pyi"
  - "*.pyi"
  - "**/*.ts"
  - "*.ts"
  - "**/*.tsx"
  - "*.tsx"
  - "**/*.mts"
  - "*.mts"
  - "**/*.cts"
  - "*.cts"
  - "**/*.js"
  - "*.js"
  - "**/*.mjs"
  - "*.mjs"
  - "**/*.cjs"
  - "*.cjs"
  - "**/*.vue"
  - "*.vue"
  - "**/*.svelte"
  - "*.svelte"
  - "**/*.kt"
  - "*.kt"
  - "**/*.kts"
  - "*.kts"
  - "**/*.sh"
  - "*.sh"
  - "**/*.bash"
  - "*.bash"
  - "**/*.bats"
  - "*.bats"
  - "**/bin/*"
  - "bin/*"
  - "**/*.sql"
  - "*.sql"
---
# Comments (every language)

Comment in the same way in every language. This file is a digest of `sdlc-conventions/07-comments.md` in the programming-conventions repository, which holds the reasons, examples and sources. The exact form of a doc comment is in each language's rule; this file does not repeat it. The digest was synced with the note on 2026-12-07; update it by hand whenever the note changes.

## What and why

- A comment says why: the reason, the constraint, the trade-off, the trap. The code says what. A comment that repeats the code is deleted, and a stale comment is worse than none.
- Prefer a better name or an extracted function to a comment that explains what something means. One true sentence beats a paragraph; long reasoning goes in a decision record, linked.
- Comment every exported or public name in the language's doc form, a business rule that is not obvious (with its reason), a workaround (with what ends it), units, time zones and inclusive or exclusive bounds, and anything a careful reader would "fix" by mistake.
- Do not comment obvious code. Delete commented-out code. No change logs, author lines, banners or closing-brace labels.

## IDs, origins and history stay out

- A comment must make sense to someone who has only the code. No plan or ticket references: `FR-01`, `NFR-02`, `C-12`, "decision 15", "Section 9", `P1`, `G1`, `TICKET-P1-01`, test-plan case numbers. State the rule and its reason in words, even when the plan is open in the same session.
- The reason, not where it came from: no "as the owner asked", "per the manager's list", "agreed in chat" or a person's name as the reason.
- No history: "previously", "until December", "changed from" belong in Git and the changelog.
- Exceptions, still with the words first: the plan, tickets, notes and hand queries beside the plan, commits and pull requests; a TODO naming an open ticket; public stable references (a regulation, an RFC, a published specification, a decision record in the repository, an upstream issue), which must still make sense if the link breaks; an external authority or an owning role (never a person) as the reason, and attribution a licence requires; history that explains a rule still in force, a deprecation notice with replacement and removal version, a workaround's ending dependency version, migration files; runtime data in logs and documented public error codes.
- The same rules apply to test names (`TestRepositoryLeavesOutKC`, not `TestFR01`), test data values (`KC-filter-test`, not `KC-p1-01-test`), log and error messages, and SQL comments inside code.

## TODOs

- `TODO(name): what is left and why`, in the language's comment syntax; it may name an open ticket: `// TODO(ana): also leave out restructured loans (Refs: #45)`.
- A TODO without an owner or a reason is removed or completed; one whose ticket is closed is removed in the change that closes it.

## Keeping comments true

- A comment changes in the same commit as its code. Review the comments of every block you edit.
- Fix the comments of code you edit and leave the rest; a comment cleanup goes in its own commit.
- When a comment and the code disagree, find out which is right, then fix the other.

## Writing

- Full sentences in plain English, capital first and full stop last, unless the language's doc form says otherwise. Spelling is British English in every language (`behaviour`, `normalise`, `colour`), for new comments and new names only. Text and names that already exist keep their spelling, and a name that must match a library, an API, a wire format or a database keeps the spelling it has there.
- No jokes, blame or feelings ("this is a hack"); say the constraint. One idea per comment.
- Never narrate your own work in a comment ("Added the KC filter", "Fixed per review").
