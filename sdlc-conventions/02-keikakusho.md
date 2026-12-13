# The Keikakusho: Plan, Tickets and Decisions

## Summary

A **Keikakusho** (計画書, "plan document") is the one document that says what a project is, why it exists, how it will be built and in what order. It is written before the code and kept true while the code is written. It holds the requirements, the constraints, the design, the test plan, the delivery plan with its phases and gates, the risks, and a table of every decision taken. A phase of the delivery plan is split into **tickets**, each of which is one change on one branch. The shape below is the author's own, kept from project plans that have run this way through planning and delivery. The examples use an invented project called Harbor.

Use a Keikakusho for a project that takes more than a few days, has more than one phase, or has decisions that someone will ask about later. A script or a small fix does not need one: a ticket-sized note in the pull request is enough.

## Rules

### Where the files live

- **One plan per project**, named `Keikakusho.md`, at the root of the project's documentation folder (`docs/Keikakusho.md` in a repository, or the project folder in a notes vault).
- **Tickets** are in `tickets/Phase-0N/TICKET-PN-NN.md` beside the plan. A ticket starts short and gets its detail only when its phase is current ([draft and agreed](#draft-and-agreed)).
- **Earlier versions** of the plan are kept in `archive/` with the date in the name, for example `Keikakusho-2026-03-02.md`. The plan itself carries no history, no research notes and no text of withdrawn ideas.
- **Research and the review tables** that produced a decision stay in their own files and are linked from the Decisions table. They are not pasted into the plan.

### Draft and agreed

A plan has two stages, and its **Status** line says which one it is in.

| Stage | The plan | The tickets |
| ----- | -------- | ----------- |
| Draft | Changes as often as needed | Short form |
| Agreed, when the owner says so | Frozen, except the Status line | The current phase's tickets are expanded to the full form before anyone works on them. Later phases stay short |

- **The Status line** starts with `Draft` or `Agreed on <date>`. Only the owner agrees a plan.
- **After it is agreed, nothing in the plan changes** but the Status line. A new idea, a changed requirement or a decision that the plan does not hold goes in `next-development.md` beside the plan, one line each with its date. It is taken up in the next development, as a new version of the plan that starts again as a draft.
- **Settle what a ticket would have to ask** before the plan is agreed.
- **No one, developer or agent, starts a ticket that is still short.** When a phase becomes current, its tickets are expanded first.
- **If the agreed plan is wrong** and a ticket cannot be done, mark it `Blocked`, say why and ask the owner.

### Header

The plan starts with a title line and a short block of fields, then a rule:

```markdown
# 計画書 — Harbor Export Fix (harbor-service)

- **Date**: 2026-03-02
- **Author**: A. Developer
- **Evidence**: [Export timeouts — analysis](export-timeouts-analysis.md)
- **Code base**: harbor-service `49b83db`, re-checked on 2026-03-02
- **Run it locally**: [Run harbor-service locally](run-harbor-service-locally.md)
- **Version**: 1.2
- **Status**: Phase 1 is under way. Phases 2 and 3 are planned. Every decision so far is recorded (Section 15).

---
```

- **The title line** is `# 計画書 — <name> (<repository or area>)`. The Japanese word is always there, and it is the same in every plan.
- **The fields are a bullet list**, one `- **Field**: value` per line. Lines without bullets run together into one paragraph when the Markdown is rendered, because Markdown joins lines that follow each other. Trailing spaces or a `\` at the end of a line also break the line, but an editor strips them without anyone seeing it. The same rule holds for the fields of a ticket.
- **Required fields:** **Date** and **Author**. **Evidence** is required when an analysis, a report or a ticket led to the plan, and it links to it.
- **Optional fields:** **Code base** (the repository and the commit that was read), **Run it locally**, **Companion plan** (a plan that this one depends on) and **Test cases**. Add a field only when there is something to link to.
- **Version and Status are for plans with phases and gates.** A plan for one fix, with no phases, may leave them out. A plan that has them follows the next two rules.
- **Version** is `MAJOR.MINOR`. Raise the major number when scope, the phases or the tech stack change. Raise the minor number for every other edit that is not a typo.
- **Date** is the date of the last change to the plan, in ISO form (`2026-03-02`).
- **Status** is one or two sentences that say where the project is now. Update it with every change of phase, and when the last decision is taken.

### Sections

The sections are numbered and come in this order. A section that does not apply stays in place, with one line that says "Not applicable" and why, so the numbers do not move between projects.

| # | Section | What it holds |
| - | ------- | ------------- |
| 1 | Purpose (目的 - Mokuteki) | What the project is, for whom, and why it is worth building. The phases in one table or one diagram, and the gate that ends each |
| 2 | Functional Requirements (機能要件 - Kinō yōken) | What the system does, grouped by feature, each as a statement that a test can check |
| 3 | Non-Functional Requirements (非機能要件 - Hi kinō yōken) | Performance, security, accessibility, portability, licensing, each with a measurable limit |
| 4 | Constraints (制約 - Seiyaku) | What cannot change: platforms, budget, licences, people, dates, the machine you build on, as a table of constraint and detail |
| 5 | System Overview (システム概要 - Shisutemu gaiyō) | The parts and how they talk, as one diagram and a short list of where things live |
| 6 | Tech Stack (技術スタック - Gijutsu sutakku) | What is used and what is new, with the reason for each choice and the language sets that apply, in a paragraph or two |
| 7 | Data Model (データモデル - Dētamoderu) | Files, tables, formats and their compatibility rules |
| 8 | Module Design (モジュール設計 - Mojūru sekkei) | Packages or modules, their boundaries and the rules for crossing them |
| 9 | Commands (コマンド - Komando) | Every command a person runs to build, test, run or release the project |
| 10 | Screens and Output (画面と出力 - Gamen to shutsuryoku) | The interface, or the output format of a command line tool |
| 11 | Error Handling Design (エラーハンドリング設計 - Erā handoringu sekkei) | What fails, how it is reported and what the user sees |
| 12 | Test Plan (テスト計画 - Tesuto keikaku) | The workflow, the checklist for manual testing, the unit and integration tests, and acceptance before use |
| 13 | Delivery Plan (作業計画 - Sagyō keikaku) | How the phases run, then one subsection per phase with its ticket table and its gate |
| 14 | Risks & Mitigations (リスクと対策 - Risuku to taisaku) | A table of risk, likelihood and mitigation |
| 15 | Decisions (決定事項 - Kettei jikō) | Every decision, in the order taken |
| 16 | Out of Scope (対象外 - Taishōgai) | What the first version will not do, each with the condition that brings it back, so that nobody has to ask |
| 17 | Glossary (用語集 - Yōgoshū) | Every term that the plan uses in a special way |

- **Every heading carries its Japanese gloss**, as `## 2. Functional Requirements (機能要件 - Kinō yōken)`, in Title Case. A subsection heading may carry one too (`### Performance (パフォーマンス - Pafōmansu)`) and need not.
- A **small project** may merge sections: 7 to 11 into one "Design" section, for example. Keep sections 1, 4, 12, 13, 15 and 16, because those are the ones that answer a question months later.
- **Number references in the text** as "Section 15" or "Section 13.1", never with a symbol, and link to the section when the reference is far from it.
- **Write the requirements as checkable statements.** "Opens a 100 MB file in under 3 seconds on the build machine" can be tested. "Fast" cannot.
- **Sections 2 and 3 are tables**, and the requirement text uses RFC 2119 words in capitals (SHALL, SHALL NOT, SHOULD). A functional requirement has an ID `FR-01`, `FR-02` and so on, zero-padded to two digits, and a non-functional one has `NFR-01`. Numbers are never reused, and a dropped requirement stays in the table marked "Withdrawn".

  ```markdown
  | ID | Requirement |
  | --- | --- |
  | FR-01 | The export SHALL contain the same rows and columns as today for the same data. |
  | FR-02 | The export SHALL NOT query the database once per row. |
  ```

  A section with many requirements is split under subheadings, one table each. The non-functional ones are always grouped by quality, for example Performance, Reliability, Maintainability, Security and Accessibility, each subheading with its own gloss and its own table. A proposed requirement that the owner has not accepted is marked *Proposed* in its row, and it is not a decision until Section 15 records it.
- **Section 4 is a table** `| ID | Constraint | Detail |`, with IDs `C-01`, `C-02` and so on, a short name in the Constraint column and the fact, with its date, in the Detail column.
- **Section 16 is a table** `| Skipped | Add when |`, under one sentence: "Each line is skipped on purpose and has the condition that brings it back." A row with no condition is not out of scope, it is a decision for Section 15.
- **Section 14 is a table** `| Risk | Likelihood | Mitigation |`, with Likelihood one of High, Medium or Low.
- **Other tables:** Section 1's phases (when there are several), the ticket table of each phase in Section 13, Section 15 (decisions) and Section 17 (term, definition). Section 11 is a table of case and response. Sections 5 and 7 to 10 are prose, lists, diagrams and code blocks, with a table only where the content is a list of like items. Section 6 is prose. Label a diagram's code fence `plaintext`.
- **Separate every section with a horizontal rule** (`---`), as the header is separated from Section 1. Do not write a table where a sentence is clearer.
- **Write the constraints as facts with a date.** "40 GiB free on 2026-03-01, gate 15 GB" ages in a way the reader can see.

### Delivery plan and phases

- **Phases** are numbered `P1`, `P2` and so on, and each has a name that says its result ("A working prototype"), not its activity ("Cleaning").
- **Each phase ends at a gate**, `G1`, `G2`. The gate says what must be true and who decides to go on. A gate is a decision by the owner, not a date.
- **A phase subsection** opens with the definitions that the phase needs ("what up to date means", "what no bug means"), then holds a ticket table:

  | Ticket | Deliverable | Done when |
  | ------ | ----------- | --------- |
  | P1-01 | Record the baseline and the disk gate | The baseline commit is recorded. The free space is checked before each build |

- **"Done when" is observable.** It names a command that passes, a file that exists, a number that is measured or a decision that is recorded. "Works well" is not an acceptance.
- **Say which tickets may run in parallel** and which wait for a gate. For example: "P3-01 to P3-03 do not touch the prototype and may start before Gate G2."
- **A phase can end with a result other than the hoped one.** Write down that "staying on the current major version of the framework is a valid result" when that is so, so that nobody reads a safe outcome as a failure.

### Tickets

A ticket is one file, one change, one branch. Its name is `TICKET-P1-02.md`, and its title line is `# TICKET-P1-02: Launch from source`.

#### Short form

Used while the plan is a draft, and for phases that are not current yet.

```markdown
# TICKET-P1-02: Launch from source

- **Phase**: 1, "A working prototype" (see [[Keikakusho]], Section 13.1)
- **Status**: Not started
- **Start**: After TICKET-P1-01
- **Branch**: p1-02-launch-from-source

## Deliverable

Launch from source

## Done when

`./scripts/run.sh` opens the window on the build machine.

## Notes

Copied from the plan's ticket table. Add what was found, what passed and what was not run.
```

While the plan is a draft, the plan wins over a ticket, and the ticket is corrected in the same change.

#### Full form

The short ticket is rewritten in this form after the plan is agreed and before work on it starts.

```markdown
# TICKET-P1-02: Launch from source

- **Status**: To Do
- **Priority**: High
- **Estimated effort**: 1–2 hours
- **Blocks**: TICKET-P1-03
- **Related**: [[Keikakusho]] section 13.1, FR-01

---

## Problem

Nobody can open the window from a fresh clone, so the later tickets have nothing to test against.

---

## Acceptance Criteria

- [ ] `./scripts/run.sh` opens the window on the build machine
- [ ] A startup error is printed with its cause, not swallowed
- [ ] Test (red before green): the script exits with 1 when the runtime is missing

---

## What to Implement

### Script: `scripts/run.sh`

Check the runtime, then start the app:

    command -v node >/dev/null || { echo "node is missing" >&2; exit 1; }
    npm start

---

## Verification

    ./scripts/run.sh   # expect the window to open
```

- **The header** is five fields: **Status**, **Priority** (High, Medium or Low), **Estimated effort** (a range of hours), **Blocks** (the tickets that wait for this one, or `(none)` with the reason) and **Related** (the plan sections and requirement IDs).
- **Problem** says what is missing or wrong now, and what cannot go ahead until it is fixed.
- **Acceptance Criteria** is a checklist of observable results, tests included. It expands the plan's "Done when" and never contradicts it. If the ticket and the plan disagree, the plan wins, and the ticket is corrected in the same change.
- **What to Implement** has one `###` heading per part (a script, a migration, a class) with the code or configuration that shows its shape. When the owner wants to write the code themselves, give the steps in words instead.
- **Verification** gives the commands and the result to expect from each.
- **Other sections** go before Verification when the deliverable needs them, for example the outline of a README.
- **Status** is one of: `Not started` or `To Do` (short or full form), `In Progress`, `Blocked` (with the reason), `Done on <date>` and `Dropped` (with the reason, and a decision in Section 15 when the plan changes).
- **Progress** is added at the end of the ticket once work starts: a `## Progress on <date>` heading per day, newest last, each line starting with `Done:`, `Not run:`, `Found:` or `Blocked:`. A line that says "passed" names what was run. A line that says nothing about a check means it was not run.
- **Branch** follows [the branch rule](04-git-and-commits.md#branches-and-merging): the ticket id in lower case, then a short description.
- **A ticket closes** when every acceptance criterion is ticked, the verification passes, its branch is merged, its changelog entry (if any) is written and its status says `Done on <date>`. The plan's Status line is updated when a gate is reached.
- **A found problem outside the ticket** does not grow the current ticket. A defect against the agreed plan becomes its own ticket. Anything that would change the plan goes in `next-development.md`.

### Decisions

Section 15 is a table of every decision, in the order taken:

| # | Decision | Date | Where |
| - | -------- | ---- | ----- |
| 1 | Three phases: build a prototype, harden it, then release | 2026-03-01 | 1 |

- **One row is one decision**, written as a statement of what was decided, not a question. The date is the day it was decided. **Where** names the sections of the plan that carry the decision.
- **Apply a decision everywhere in one pass.** When a decision is taken, change every section that depends on it, then check by searching for the old wording. The plan is wrong if Section 6 says one thing and Section 15 another.
- **A withdrawn decision** is not deleted. Its row says "Withdrawn on <date>: <why>", and the decision that replaced it is a new row. Numbers are never reused.
- **No "open questions" section.** An undecided point is raised with the owner when it appears, and it is written down only when decided. If the owner needs a batch of choices to review, put the options, the default and the recommendation in a spreadsheet, and record the answers in this table. The spreadsheet stays outside the plan.
- **A decision that is big enough to need its reasoning** gets a [decision record](05-decision-records.md), and the row links to it.

### Keeping the plan true

- **These rules are for a draft**, and for the next version of an agreed plan. An agreed plan is frozen ([draft and agreed](#draft-and-agreed)).
- **Apply a change everywhere in one pass.** A requirement that was dropped, a phase that was split and a constraint that changed are all plan changes.
- **Raise the version and the date** with every change, and update the Status line.
- **Keep it short.** A plan that is read is a plan that is used. When it grows past what one person reads in one sitting, move history, research and withdrawn text to `archive/`, and keep the full copy there under a dated name.
- **Review the plan at each gate**: read it from the top and fix what is stale before the next phase starts.

### IDs stay out of the code

Plan and ticket IDs belong in the plan, the tickets, commit messages and pull requests, never in code. A comment must make sense to someone who has only the code, so it states the rule and its reason in words. The full rule and its exceptions are in [the comments note](07-comments.md#ids-origins-and-history-stay-out).

### Agents and the plan

- An assistant **reads the plan before it starts a ticket**, and reads the ticket's section in full.
- It **writes the Progress entry** at the end of a working session, naming what was run and what was not.
- It **does not change a decision or a gate.** It proposes the change, and the owner decides. In a draft it then applies the decision everywhere and checks by search. After the plan is agreed it adds the line to `next-development.md`.
- It **does not start a short ticket.** It expands the current phase's tickets first and shows them to the owner.
- It **does not mark a ticket Done** until the owner has reviewed it, unless the ticket says the check is automatic.

### Checking a plan

[`agent-rules/check-keikakusho`](../agent-rules/check-keikakusho) is a script that `uv` runs. It checks a plan against this note and prints each deviation as `path:line: message`:

```bash
agent-rules/check-keikakusho docs/Keikakusho.md
```

- **It checks the shape:** the title starts with 計画書, the header is a bullet list with a date and an author, all 17 sections are present in order with their names and glosses, a `---` rule precedes every section, and Section 6 has no table.
- **It checks the tables:** the columns of Sections 2, 3, 4 and 14 to 17, the IDs (`FR-01`, `NFR-01`, `C-01`: padded, unique, one definition each), an RFC 2119 word in every requirement, a gloss on each `###` heading in Section 3, Likelihood values, decision numbers and dates, and the sentence that explains the Add when column.
- **It checks the text:** every ID reference is padded and defined (a line that mentions another plan, such as "the backend plan", is not checked for a definition), no section sign, no open-questions heading or list of undecided points, and a `plaintext` label on a diagram's code fence.
- **It cannot judge content.** A wrong Likelihood, a weak "Done when" or an invented condition passes. That stays the owner's review.
- **Run it** before you commit a plan and after an assistant edits one. The exit status is 0 when clean, 1 when there are problems and 2 for a misuse or an unreadable file, so it can run in CI or in a hook.
- A plan written before this format, such as one with its own section list, fails on purpose. Convert it or leave it unchecked.

### Checklist for a new plan

- [ ] The title starts with 計画書, and the header is a bullet list with a date and an author (and an evidence link, a version and a status where they apply).
- [ ] Sections 1 to 17 are present, or marked "Not applicable" with a reason.
- [ ] Every requirement can be checked by a test or a measurement, and sits in a table with an ID.
- [ ] Every heading has its Japanese gloss, in Title Case.
- [ ] Each phase has a name, a ticket table and a gate.
- [ ] Each ticket has a deliverable and an observable "Done when".
- [ ] `agent-rules/check-keikakusho` reports no problem.
- [ ] Section 15 lists the decisions taken so far, each with a date and a place.
- [ ] Nothing in the plan is written as an open question.
- [ ] Section 16 says what is out of scope.

## Sources and raw notes

This note is derived from the author's own project plans and tickets, not from a published guide. The examples are invented.

- The idea of a gate between phases and of a decision log is common in project management. The notes here keep the minimum of it.
