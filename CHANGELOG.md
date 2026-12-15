# Changelog

All notable changes to this project are recorded in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-12-14

### Changed

- **Breaking:** a plan has two stages. A draft changes freely and its tickets are short. An agreed plan is frozen except its Status line, later changes go in `next-development.md`, and the current phase's tickets are expanded before anyone works on them (`sdlc-conventions/02-keikakusho.md`, and the SDLC agent rule).
- **Breaking:** a ticket now has Status, Priority, Estimated effort, Blocks and Related, then Problem, Acceptance Criteria, What to Implement and Verification. This is the full form of a ticket; the short form keeps the earlier fields. File names are unchanged (`sdlc-conventions/02-keikakusho.md` and the SDLC agent rule).

## [0.2.11] - 2026-12-09

### Changed

- Spelling: new comments and new names use British English in every language (`behaviour`, `normalise`, `colour`). Go and TypeScript changed from American. Existing text and names keep their spelling, and a name that must match a library, an API, a wire format or a database keeps the spelling it has there (`comments.md`, the Go and TypeScript notes, `sdlc-conventions/07-comments.md` and the agent rules).

- Bruno: a header or body field that the script fills carries a `{{NAME}}` placeholder (`X-SIGNATURE: {{X-SIGNATURE}}`, `"customerReference": "{{customerReference}}"`) instead of the text `set by script`, and a header that already has a runtime variable uses it (`Bearer {{ACCESS_TOKEN}}`). Bruno may warn that the placeholder is unresolved; the warning is harmless (`bruno-conventions/04-scripts-signing-and-tests.md` and the Bruno agent rule).

## [0.2.10] - 2026-12-04

### Added

- A note on comments for every language (`sdlc-conventions/07-comments.md`): a comment says why and the code says what; what to comment and what not to; plan and ticket IDs, "as the owner asked" and the history of how the code changed stay out of comments, test names, test data and messages, with named exceptions (plan documents and Git text, a TODO naming an open ticket, public stable references, an external authority or owning role, history that explains a rule still in force, runtime data); TODOs; keeping comments true; and the rules for an assistant. With its own agent rule (`agent-rules/rules/comments.md`), which loads for source files, and a line in the agent-rules index. The Keikakusho note and the SDLC rule point to it.

## [0.2.9] - 2026-12-03

### Added

- Bruno conventions (`bruno-conventions/`): collection layout with one request per endpoint and cases as saved examples, naming, environments and secrets, signing scripts with `CASE_*` variables, self-checking tests, the guide per collection, and running in the app and with the CLI. With an agent rule (`agent-rules/rules/bruno.md`) and an entry in the agent-rules index.
- Go: a service registers every route in one `routes()` method in `routes.go`, so one file shows the whole HTTP surface (`11-service-practices.md` and the agent rule).
- Go: an embedded asset folder outside `internal/`, such as `migrations/`, gets its own one-file package that exports an `embed.FS`, because `//go:embed` cannot reach a parent folder. The service note adds a `migrateUp` example and warns that closing a `migrate.Migrate` built with `WithInstance` also closes the caller's `*sql.DB`.

## [0.2.8] - 2026-12-03

### Added

- A checker for plans, `agent-rules/check-keikakusho`. It reports every deviation from the Keikakusho format as `path:line: message`, and exits with 1 when it finds one.

### Changed

- The Keikakusho note fixes more of a plan's format: Constraints (Section 4) and Out of scope (Section 16, with the condition that brings each item back) are tables, risks have a Likelihood column, non-functional requirements are always grouped by quality, the tech stack is prose, diagrams use a `plaintext` fence, and a rule separates every section.
- The header fields of a plan and of a ticket are a bullet list (`- **Date**: …`), because lines without bullets render as one paragraph. The checker reports a field written without a bullet.

## [0.2.7] - 2026-11-26

### Changed

- The Keikakusho note fixes the format of a plan: the title starts with 計画書, every heading carries its Japanese gloss in Title Case, and the functional and non-functional requirements are tables with `FR-01` and `NFR-01` IDs and RFC 2119 wording. Version and Status are for plans with phases and gates.
- The installer (`agent-rules/install`) updates the index block in `~/.claude/CLAUDE.md` in place when it differs from `CLAUDE-block.md`, with `--force`, and keeps the rest of the file. Before, it skipped the file whenever the block heading existed, so a new line in the index never reached an existing install.

## [0.2.6] - 2026-11-26

### Added

- SDLC conventions (`sdlc-conventions/`): the Keikakusho (plan, phases, gates, tickets and decisions), the changelog and Semantic Versioning, Git branches and Conventional Commits, decision records, and the release process, with an agent rule (`agent-rules/rules/sdlc.md`) and an entry in the agent-rules index.
- A section on automating the next version with git-cliff, including the settings for versions below 1.0.0.
- An attribution paragraph in the README that says how to credit the author, and a contribution sentence that licenses contributions under CC BY 4.0 (text) and MIT (code).
- This changelog.

## [0.2.5] - 2026-11-20

### Added

- Vue conventions (`vue-conventions/`) and an agent rule.
- Nuxt conventions (`nuxt-conventions/`) and an agent rule, with the Vue notes adjusted to point to them.

## [0.2.4] - 2026-11-19

### Added

- Notes on why ESLint and Prettier are kept instead of Oxlint and Oxfmt in the TypeScript and Svelte conventions.

### Changed

- TypeScript error handling uses a typed `HTTP_STATUS` constant instead of bare status numbers. The SvelteKit and Next.js notes and the agent rules follow it.

## [0.2.3] - 2026-11-18

### Added

- Svelte conventions (`svelte-conventions/`) and an agent rule.
- SvelteKit conventions (`sveltekit-conventions/`) and an agent rule.
- Wails conventions (`wails-conventions/`) and an agent rule.

### Changed

- The Svelte notes describe host integration in general terms, not for one host only.
- The Wails notes state which frontend frameworks they cover.

## [0.2.2] - 2026-11-13

### Added

- An installer for the agent rules, `agent-rules/install`. It is a Python script that `uv` runs. It copies the rules to `~/.claude/rules/`, adds the index block to `CLAUDE.md`, and never overwrites a changed rule unless `--force` is given.

## [0.2.1] - 2026-11-11

### Added

- Infrastructure conventions (`infra-conventions/`) for secure single-server operations with Docker, Compose, nginx and CI/CD, and an agent rule.

### Changed

- The TypeScript and Next.js conventions prefer the platform's own tools first, and list the decisions where they depart from that, such as Vitest beside `node:test` and Tailwind CSS before CSS Modules.

## [0.2.0] - 2026-11-10

### Changed

- **Breaking:** the convention folders are named in the plural: `nextjs-convention` is now `nextjs-conventions`, `typescript-convention` is now `typescript-conventions` and `kmp-convention` is now `kmp-conventions`. Update any link or copied path that uses the old names.

## [0.1.0] - 2026-11-06

### Added

- First release: Bash, Go, Kotlin, Next.js and TypeScript conventions, with agent rules and a README.
- Python conventions, including security, platform practices and modern Python by release.
- Kotlin Multiplatform conventions for Compose, concurrency, testing and releases.

[Unreleased]: https://github.com/Rusydy/programming-conventions/compare/v0.2.10...HEAD
[0.2.10]: https://github.com/Rusydy/programming-conventions/compare/v0.2.9...v0.2.10
[0.2.9]: https://github.com/Rusydy/programming-conventions/compare/v0.2.8...v0.2.9
[0.2.8]: https://github.com/Rusydy/programming-conventions/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/Rusydy/programming-conventions/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/Rusydy/programming-conventions/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/Rusydy/programming-conventions/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/Rusydy/programming-conventions/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/Rusydy/programming-conventions/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/Rusydy/programming-conventions/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/Rusydy/programming-conventions/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/Rusydy/programming-conventions/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Rusydy/programming-conventions/releases/tag/v0.1.0
