# Decision Records

## Summary

A **decision record** (an architecture decision record, or ADR) is a short file that says what was decided, why, and what follows from it. It is written on the day of the decision, kept next to the code and never edited afterwards except for its status. A decision that turns out wrong is not corrected in place: a new record supersedes it, and the old one stays as the history. Write one for a choice that is hard to reverse or that a newcomer would ask about. A decision taken while a project is still being planned goes in the plan's Decisions table, as [the Keikakusho note](02-keikakusho.md#decisions) says, and a decision taken once code exists gets a record.

## Rules

### When to write one

Write a record when the decision:

- **Is hard or costly to reverse**: a database, a framework, a message format, a hosting platform, an authentication scheme.
- **Changes a boundary**: a new module, a new service, a new dependency that others will build on, a change of public API.
- **Trades one quality for another**: speed for simplicity, consistency for availability, cost for safety.
- **Departs from these conventions**, or chooses where the sources disagree. The "Decisions to review" tables in this repository's principles notes are records of this kind.
- **Will be asked about**: "why do we do it this way?" has been asked twice, or will be.

Do not write one for a choice that a convention, a linter or the formatter already settles, for a local choice inside one function, or for a decision that can be reversed in an afternoon.

### Where they live

- **Folder:** `docs/decisions/` at the root of the repository (or the `decisions/` folder of the project's notes).
- **File name:** `NNNN-title-in-kebab-case.md`, with a four-digit number that starts at `0001` and is never reused: `0007-use-sqlite-for-local-state.md`.
- **Index:** `docs/decisions/README.md` holds a table of every record, newest last:

  | # | Title | Status | Date |
  | - | ----- | ------ | ---- |
  | [0007](0007-use-sqlite-for-local-state.md) | Use SQLite for local state | Accepted | 2026-11-26 |

### The format

Each record has these headings, in this order, and is short enough to read in two minutes:

```markdown
# 0007. Use SQLite for local state

- **Status:** Accepted
- **Date:** 2026-11-26
- **Deciders:** A. Developer
- **Plan:** Keikakusho Section 7.2 (if the project has a plan)

## Context

What forces are at work? The problem, the constraints (technical, time, cost, people), and what is known and not known. Facts, not opinions, with dates and numbers where they matter.

## Options considered

1. **SQLite.** One file, no server, ships with the app. Cannot be shared between machines.
2. **A JSON file per record.** Easy to read in Git. No queries, and a large set is slow to load.
3. **PostgreSQL.** Full queries and sharing. Needs a server the user must run.

## Decision

We will use SQLite for local state. State that must be shared is out of scope for the first version (Section 16 of the plan).

## Consequences

What becomes easier, what becomes harder, and what we must now do. Include the bad consequences, and what would make us revisit the decision.
```

- **Title** is a short noun phrase for the decision, not the problem: "Use SQLite for local state", not "Local state".
- **Context** is neutral. It states the situation and does not argue for the answer.
- **Options considered** lists the real alternatives, including "do nothing", each with its main cost. A record with one option is a note, not a decision.
- **Decision** is written in the active voice, in full sentences: "We will use ...".
- **Consequences** lists the good, the bad and the neutral results. A record with only good consequences has not been thought through. Say what would make you revisit it.
- **Status** is one of `Proposed`, `Accepted`, `Deprecated` and `Superseded by 0012`. A record is `Proposed` until the owner agrees, and it is `Accepted` before the code that follows it is merged.

### Rules for changing a record

- **An accepted record is not edited.** Only the status line changes, and typos and broken links are fixed.
- **To change a decision, write a new record** that says what it replaces. Set the old record's status to `Superseded by NNNN`, and link both ways.
- **A decision that is no longer relevant** (the feature was removed) becomes `Deprecated`. It is never deleted.
- **Number order is time order.** A reader who follows the numbers reads the project's history.

### Plan or record

| When the decision is taken | It goes in |
| -------------------------- | ---------- |
| While the project is being planned, before the first phase starts | The plan's Decisions table (Section 15), one row |
| After code exists, and it changes a boundary or is hard to reverse | A decision record, and, if it changes the plan, a row in the Decisions table of a draft plan or a line in `next-development.md` for an agreed one |
| Where a long reasoning is needed, at any time | A decision record, linked from the plan's row in the Where column |
| In a repository without a plan | A decision record |

The plan's row says what was decided and where it applies. The record says why. Do not write the same reasoning in both: the row links to the record.

### Writing them with an assistant

- An assistant **drafts a record** when a decision is taken in a session, and it shows the draft to the owner. It sets the status to `Proposed` until the owner says it is accepted.
- It **lists the options that were really discussed**, and it does not add options nobody raised so that the record looks balanced.
- It **never records a decision the owner has not made.** An undecided choice is asked, and the answer is recorded.
- Before it proposes a change that a record covers, it **reads the record** and either follows it or proposes a superseding one.

### Checklist for a record

- [ ] The title names the decision.
- [ ] The context states facts and constraints, with dates.
- [ ] At least two real options are listed, with their costs.
- [ ] The decision is one clear sentence in the active voice.
- [ ] The consequences include at least one bad result, and what would reopen the decision.
- [ ] The number is new, and the index has a row for it.

## Sources and raw notes

Sources named in this note and not re-read for it:

- Michael Nygard, "Documenting Architecture Decisions" (2011): the idea of a short numbered record with Title, Status, Context, Decision and Consequences, kept with the code, and superseded and not edited.
- [Architectural Decision Records](https://adr.github.io/) and the [MADR](https://adr.github.io/madr/) template (Markdown Architectural Decision Records): the variant that adds an options section. This note takes the options list from it.

Where this repository adds to the sources: the `docs/decisions/` folder, the division of decisions between the plan and the records, and the rules for an assistant. They are listed in the [principles note](01-principles-and-sources.md#decisions-to-review).
