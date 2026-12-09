# Comments

## Summary

A **comment** tells the next reader what the code cannot: why it is written this way, which rule of the business it follows, and what would break if someone "fixed" it. The code already says what it does. A comment that repeats the code is noise, and a comment that has gone stale is worse than none, because it is believed. Code also outlives everything around it: the plan is archived, the ticket is closed and the chat is forgotten, so a comment must make sense to someone who has only the code.

This note is the same for every language. The exact form of a doc comment (where it goes, what its first word is, how it ends) belongs to each language and is in that language's notes; this note points to them and does not repeat them.

## Rules

### What a comment is for

- **Explain why, not what.** Write the reason, the constraint, the trade-off or the trap: "The disbursement time is sent as WIB wall-clock text, because the column has no zone and the driver would convert a `time.Time` to UTC." Do not write "Format the date."
- **Prefer a better name to a comment.** If a comment only explains what a variable or a block means, rename the variable or extract a function with that name, and drop the comment.
- **Short beats complete.** One true sentence is better than a paragraph nobody reads. Put long explanations in a decision record and link to it.

### What to comment

- **Every exported or public name**, with a doc comment in the language's own form: Go doc comments ([golang-conventions](../golang-conventions/05-naming-comments-and-style.md)), Python docstrings ([python-conventions](../python-conventions/01-principles-and-sources.md)), KDoc ([kotlin-conventions](../kotlin-conventions/01-principles-and-sources.md)), TSDoc ([typescript-conventions](../typescript-conventions/01-principles-and-sources.md)), and the function header of a Bash script ([bash-conventions](../bash-conventions/04-naming-comments-and-style.md)).
- **A business rule that is not obvious**, with its reason: "Loans whose id starts with KC belong to the old platform and are not reported."
- **A workaround**, with what it works around and what ends it: "The driver drops the zone of a `DATETIME`; remove this when the DSN sets `loc`."
- **Units, time zones and bounds**: money in minor units, a time in WIB or UTC, an end that is exclusive.
- **Anything a careful reader would change by mistake**: an order that matters, a query kept byte for byte because a client compares the output, a magic number with its source.

### What not to comment

- **Obvious code.** `i++ // add one to i`.
- **Commented-out code.** Delete it. Git keeps it.
- **A change log or an author line.** Git records who changed what and when.
- **Closing-brace labels, banners and decoration** that the editor already shows.

### IDs, origins and history stay out

- **No plan or ticket references.** Requirement, constraint and decision IDs (`FR-01`, `NFR-02`, `C-12`, "decision 15"), plan structure ("Section 9", phases and gates such as `P1` and `G1`), ticket IDs (`TICKET-P1-01`, `P1-03`) and case numbers from a test plan ("negative case 22") mean nothing without the plan open. State the rule and its reason in words instead.
- **The reason, not where it came from.** "As the owner asked", "per the manager's list", "agreed in chat" and a person's name are not reasons. Write the reason itself.
- **No history.** "Previously the city was matched with a SQL join", "until December this returned `Unknown`" and "changed from `CURDATE()`" belong in Git and the changelog. A comment describes the code as it is.

Exceptions, each still with the explanation in words first:

- **Plan documents and Git text.** The plan, the tickets, notes and hand queries kept beside the plan, commit messages and pull request descriptions are where IDs belong (`Refs: #12` in a commit footer).
- **A TODO may name an open ticket** (see [TODOs](#todos)). A requirement ID still does not belong there.
- **Public, stable references** may be cited: a regulation (`POJK 40/2024 Article 171`), a standard (`RFC 9457`), a published specification, a decision record in the repository (`docs/decisions/0007-use-sqlite-for-local-state.md`) or an upstream issue that a workaround depends on. The comment must still make sense if the link breaks.
- **An external authority or an owning role as the reason**: "OJK counts a loan as macet from day 91", "Finance sets these bands; change them only with Finance". Name the role, never the person. Attribution that a licence requires ("Adapted from X, MIT licence") is also fine.
- **History that explains a rule still in force**: "kept byte for byte as before, because a client compares the files". A deprecation notice names the replacement and the removal version (`Deprecated: use StartReport; removed in v3.0.0.`), a workaround may name the dependency version that will end it, and a migration file describes a change by nature.
- **Runtime data** in logs (job ids, request ids, loan codes) and error codes documented as part of a public API are data, not references.

### Beyond comments

The same rules apply to the other text that lives in code and outlives the plan:

- **Test names** say the behaviour: `TestRepositoryLeavesOutKC`, not `TestFR01`.
- **Test data values** say the case: `KC-filter-test`, not `KC-p1-01-test`.
- **Log and error messages** say what happened and what to do, in words a later reader understands.
- **SQL comments inside code**, such as a query held in a string constant.

### TODOs

- **Form:** `TODO(name): what is left and why`, in the comment syntax of the language. Bash writes `# TODO(name): ...` ([bash-conventions](../bash-conventions/04-naming-comments-and-style.md)).
- **It may name an open ticket**, because a TODO is temporary and the ticket holds the work: `// TODO(ana): also leave out restructured loans (Refs: #45)`.
- **A TODO without an owner or a reason** is removed or completed. A TODO whose ticket is closed is removed in the same change that closes it.

### Keeping comments true

- **A comment changes in the same commit as its code.** Review the comments of every block you edit.
- **Fix the comments of code you edit, and leave the rest.** Rewriting comments in untouched code makes a diff that hides the real change. A comment cleanup goes in its own commit.
- **When a comment and the code disagree, believe neither.** Find out which is right, then fix the other.

### Writing

- **Full sentences in plain English**, starting with a capital and ending with a full stop, except where the language's doc form says otherwise.
- **Spelling is British English in every language** (`behaviour`, `normalise`, `colour`), by the team's decision of 2026-12-07, for new comments and new names only. Text and names that already exist keep their spelling, and a name that must match a library, an API, a wire format or a database keeps the spelling it has there. The standard libraries of Go and TypeScript use American English.
- **No jokes, blame or feelings** ("this is a hack", "don't ask"). Say what the constraint is.
- **One idea per comment.** Two reasons get two sentences.

### Agents and comments

- An assistant **writes a comment only where this note asks for one**, and explains a rule in words, never by a plan or ticket ID, even when the plan is open in the same session.
- It **updates the comments of the code it changes** and leaves others alone.
- It **does not add comments that narrate its own work** ("Added the KC filter", "Fixed per review").

### Checklist for a change

- [ ] Every new exported name has a doc comment in the language's form.
- [ ] Every non-obvious rule says why, in words.
- [ ] No plan, ticket or test-plan ID, no "as asked" and no history, except the named exceptions.
- [ ] Test names and test data say the case.
- [ ] Every TODO has an owner and a reason.
- [ ] The comments of every edited block still match the code.
- [ ] No commented-out code.

## Sources and raw notes

Sources named in this note and not re-read for it:

- The comment guidance of the language guides this repository already follows: Effective Go and Go Code Review Comments (doc comments, full sentences), PEP 8 and PEP 257 (Python comments and docstrings), the Kotlin coding conventions (KDoc), TSDoc, and the Google Shell Style Guide (function headers and TODOs). Each language's notes hold the details.
- The rule that a comment says why and the code says what is common to these guides and to the general literature on readable code.

Where this repository adds to the sources: keeping plan and ticket IDs, origins and history out of code, with the named exceptions, and applying the same rules to test names, test data and messages. They come from the author's projects, where comments that cited plan IDs lost their meaning once the plan moved on.
