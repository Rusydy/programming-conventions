# Programming Conventions

Sourced, opinionated conventions for writing **Bash, Elixir, Go, Kotlin, Kotlin Multiplatform, Next.js, Nuxt, Python, Svelte, SvelteKit, TypeScript, Vue and Wails** code, for the **infrastructure** that runs it (Linux servers, Docker, nginx and CI/CD), for the **SDLC** around it: the plan, changelog and versions, Git, decision records and releases, and for **Bruno** API collections that test it.

Each set starts from what the language, its compiler and its official tools already do. It adds configuration only where a default does not fit, and it records the reason. Where the official guides disagree, the notes say which source wins and why.

These are one developer's choices. The notes flag the places where they go beyond the official guides.

## Getting started

1. Choose the set for your language, for example [`kotlin-conventions/`](kotlin-conventions/), or for your servers and deployments, [`infra-conventions/`](infra-conventions/).
2. Read its `01-principles-and-sources.md`.
3. Open the topic note for your task, for example [`09-coroutines-and-flow.md`](kotlin-conventions/09-coroutines-and-flow.md).
4. If you use Claude Code, install the rules in [`agent-rules/`](agent-rules/README.md) so that every session follows these conventions.

## Sets

| Set | Folder | What it covers |
| --- | --- | --- |
| Bash | [`bash-conventions/`](bash-conventions/) | Project setup with ShellCheck and shfmt, layout, naming and style, quoting and expansion, functions and control flow, error handling and strict mode, scripts as commands, portability across Bash versions, security, testing with bats-core, patterns and pitfalls |
| Bruno | [`bruno-conventions/`](bruno-conventions/) | API collections in Bruno 4 with OpenCollection YAML: one request per endpoint with cases as saved examples, naming, environments and secrets (`.env`, secret variables, secret managers), signing scripts and case variables, self-checking tests, the guide per collection, running in the app and with the CLI |
| Elixir | [`elixir-conventions/`](elixir-conventions/) | Elixir 1.20: tooling with `mix format`, Credo, Dialyxir and ExUnit, project layout and naming, data and pattern matching, functions and pipes, structs and typespecs, errors and `with`, processes and OTP, documentation, testing, dependencies, configuration and security, modern Elixir by release. In progress: notes 01 to 05 exist |
| Go | [`golang-conventions/`](golang-conventions/) | Tooling, project layout, naming and style, package and API design, types, errors, concurrency and context, testing, service practices, modern Go by release |
| Infrastructure | [`infra-conventions/`](infra-conventions/) | Single-server operations with Docker, Compose, nginx and GitLab CI: repository layout and tooling, the Linux server baseline, Dockerfiles, Compose and the container runtime, nginx, abuse control (rate limits, fail2ban, WAF), secrets, databases, CI/CD and deployment, logging and alerting, backups and recovery, incident response and runbooks, checklists |
| Kotlin | [`kotlin-conventions/`](kotlin-conventions/) | Gradle and static checks, packages, naming, idiomatic use, null safety and types, API design, errors, coroutines and Flow, testing, platform practices (Android, Compose, multiplatform, Spring), modern Kotlin by release |
| Kotlin Multiplatform | [`kmp-conventions/`](kmp-conventions/) | The multiplatform layer on top of the Kotlin set: project setup with the Android-KMP library plugin, module structure and source sets, `expect`/`actual` and platform code, dependencies, architecture and navigation, Compose Multiplatform, concurrency and the iOS boundary, testing and CI, modern Kotlin Multiplatform by release |
| Next.js | [`nextjs-conventions/`](nextjs-conventions/) | App Router projects: routing, Server and Client Components, data fetching and caching, forms, errors and loading, metadata, styling and assets, security, testing, deployment and self-hosting, version policy |
| Nuxt | [`nuxt-conventions/`](nuxt-conventions/) | Nuxt 4 applications on top of the Vue set: setup with `create-nuxt`, `nuxt typecheck`, `@nuxt/eslint` and Prettier, the `app/`, `server/` and `shared/` layout and auto-imports, pages, layouts and middleware, data fetching with `useFetch`, server routes with Zod validation, state and runtime configuration, errors and security, rendering modes, SEO and performance, testing with `@nuxt/test-utils`, deployment with the `node-server` preset behind nginx, TypeScript in Nuxt, modern Nuxt by release |
| Python | [`python-conventions/`](python-conventions/) | Tooling with uv, Ruff, mypy and pytest, project layout, naming and style, idiomatic use, types and data modelling, API and class design, errors and logging, concurrency and async, testing, security and dependencies, platform practices (scripts and Django), modern Python by release |
| SDLC | [`sdlc-conventions/`](sdlc-conventions/) | The process around the code: the Keikakusho (plan, phases, gates, tickets and decisions), the changelog in Keep a Changelog form and Semantic Versioning, Git branches and Conventional Commits, decision records, the release process, and how to comment code |
| Svelte | [`svelte-conventions/`](svelte-conventions/) | Svelte 5 in runes mode for plain Vite apps, such as a Wails frontend: project setup with `svelte-check`, ESLint and Prettier, layout and naming, runes and reactivity, components, props and snippets, events, bindings and attachments, state sharing and context, templates, styling and accessibility, errors and async, testing with Vitest Browser Mode, TypeScript in Svelte, modern Svelte by release |
| SvelteKit | [`sveltekit-conventions/`](sveltekit-conventions/) | SvelteKit 3 applications on top of the Svelte set: setup with `sv` and `vite.config`, layout and routing, `load` and data fetching, form actions, state and navigation, hooks, errors and security, rendering, SEO and performance, testing, deployment with `adapter-node` behind nginx, TypeScript in SvelteKit, modern SvelteKit by release |
| TypeScript | [`typescript-conventions/`](typescript-conventions/) | tsconfig, types and type design, validating external data, modules, naming, functions and async code, errors, testing, TypeScript in React, modern TypeScript by release |
| Vue | [`vue-conventions/`](vue-conventions/) | Vue 3.5 with `<script setup>` for plain Vite apps: project setup with `create-vue`, `vue-tsc`, ESLint and Prettier, layout and naming by the Vue style guide, reactivity, components, props, emits and slots, templates, styling and accessibility, composables, state management with Pinia and provide/inject, routing and data fetching, errors and async code, performance and security, testing with Vitest Browser Mode, TypeScript in Vue, modern Vue by release |
| Wails | [`wails-conventions/`](wails-conventions/) | Wails v3 desktop apps on top of the Go and Svelte sets: setup with the pinned CLI, project layout, application lifecycle, services and bindings, events and windows, the Svelte frontend, security, testing with a headless server build, build, signing and distribution, modern Wails by release |

## How each set is organised

- `01-principles-and-sources.md` holds the rules that every project in the set follows, the order in which sources win when they disagree, how to apply the notes to existing code, and the sources the set was written from. Read it first.
- The numbered notes after it cover one topic each, in reading order. Each one has a summary, its rules, and a list of its sources.
- Where a note says it checked its examples with a tool, the note names the version it used.

## Shared ideas

Several ideas recur across the principles notes:

- **Follow the defaults.** Start from the compiler, the standard tools and the official guides. Replace a default only with a written reason.
- **Optimise for the reader.** Pick the clearest form, not the shortest or the cleverest.
- **Prefer the platform.** Use the standard library before adding a dependency, and add one only when it removes real complexity.
- **Wait for a second use case.** Do not add an abstraction, option or generic "just in case".
- **Check failures explicitly.** Handle every error, and validate input at the edges of the program.
- **Let tools check the rules.** Formatters, linters, the compiler and CI enforce what the notes say.

## Applying the notes

- **New code** follows every note in its set.
- **Existing code:** apply the notes to the lines you write or change. Leave the rest alone unless someone asks for a clean-up, so each review stays small. The infrastructure set makes one exception: an exposure, such as a database port open to the internet or a committed secret, is fixed when found.
- **Mechanical changes**, such as formatter runs, dependency bumps and migrations, go in their own commits.
- **Generated code** is exempt, because the next generation overwrites hand edits.
- **Repositories owned by others:** follow that repository's conventions first.

## Decisions beyond the official guides

- **Bruno:** the [principles note](bruno-conventions/01-principles-and-sources.md#decisions-to-review) lists nine decisions where Bruno's docs are silent, such as one request per endpoint with cases as examples, `CASE_*` variables and `.env.sample`, each with the place to change it.
- **Go:** [named parameters and results](golang-conventions/02-named-parameters-and-results.md) is a labelled personal override. It names every parameter and result, and the note says it deviates on purpose from the Go team's guidance on unnamed results.
- **Bash:** the [principles note](bash-conventions/01-principles-and-sources.md#decisions-to-review) lists the decisions made where the sources disagree, and the place to change each one.
- **Nuxt:** the [principles note](nuxt-conventions/01-principles-and-sources.md#decisions-to-review) lists fifteen decisions, such as auto-imports on, `await useFetch` at the top of `<script setup>`, handlers that import from `nuxt/server`, and tests under `test/` with the Nuxt environment instead of Browser Mode, each with the place to change it.
- **Python:** the [principles note](python-conventions/01-principles-and-sources.md#decisions-to-review) lists twelve decisions made where the sources disagree or leave a choice open, such as an 88-column line length instead of PEP 8's 79.
- **Infrastructure:** the [principles note](infra-conventions/01-principles-and-sources.md#decisions-to-review) lists sixteen decisions, such as nginx on the host before nginx in Compose, Debian slim before Alpine, and the starting rate limits and alert thresholds, each with the place to change it.
- **Kotlin Multiplatform:** the [principles note](kmp-conventions/01-principles-and-sources.md#decisions-to-review) lists eleven decisions, such as keeping Gradle while Kotlin Toolchain is Alpha.
- **Next.js:** the [principles note](nextjs-conventions/01-principles-and-sources.md#decisions-to-review) lists six decisions, such as Tailwind CSS before CSS Modules, each with the reason the built-in does not do the job.
- **Svelte:** the [principles note](svelte-conventions/01-principles-and-sources.md#decisions-to-review) lists nine decisions, such as kebab-case component files and reactive state in classes, each with the place to change it.
- **SvelteKit:** the [principles note](sveltekit-conventions/01-principles-and-sources.md#decisions-to-review) lists eight decisions, such as `adapter-node` behind nginx and explicit `$types` annotations, each with the place to change it.
- **SDLC:** the [principles note](sdlc-conventions/01-principles-and-sources.md#decisions-to-review) lists fifteen decisions, such as a hand-written changelog, squash merge for every project and tags that are never moved, each with the place to change it.
- **TypeScript:** the [principles note](typescript-conventions/01-principles-and-sources.md#decisions-to-review) lists five decisions, such as Vitest beside `node:test`, `tsx` beside type stripping and ESLint beside Oxlint.
- **Vue:** the [principles note](vue-conventions/01-principles-and-sources.md#decisions-to-review) lists sixteen decisions, such as kebab-case component files, Prettier with no config file and Vitest Browser Mode in place of Vue Test Utils, each with the place to change it.
- **Wails:** the [principles note](wails-conventions/01-principles-and-sources.md#decisions-to-review) lists eleven decisions, such as pinning the CLI with a `tool` directive, committing the generated bindings and registering events in `run` instead of `init()`, each with the place to change it.
Read these as one developer's choices, not as consensus.

## Versions

Version numbers in these notes are a snapshot from October 2026 (November 2026 for Kotlin Multiplatform, Nuxt, Svelte, SvelteKit, Vue, Wails and the infrastructure set, December 2026 for Bruno). Each set says which versions it targets. Check the current release notes before you start a project, because version facts go stale quickly.

## Sources

Each note ends with its sources and the date they were read. The main upstream guides are:

- **Bash:** the [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html), [BashGuide](https://mywiki.wooledge.org/BashGuide/Practices) and [BashPitfalls](https://mywiki.wooledge.org/BashPitfalls) from Greg's Wiki, the [Bash Reference Manual](https://www.gnu.org/software/bash/manual/), and the [Command Line Interface Guidelines](https://clig.dev/).
- **Bruno:** the [Bruno documentation](https://docs.usebruno.com/) on secrets, variables, scripting, OpenCollection YAML and the CLI. It has no layout or naming guidance, so those rules are house style.
- **Go:** [Effective Go](https://go.dev/doc/effective_go), [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments), the [Google Go Style Guide](https://google.github.io/styleguide/go/) and the [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md).
- **Infrastructure:** the [Docker documentation](https://docs.docker.com/), the [nginx documentation](https://nginx.org/en/docs/), the [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), the [Mozilla SSL configuration guidelines](https://ssl-config.mozilla.org/), the [GitLab CI/CD documentation](https://docs.gitlab.com/ci/) and [The Twelve-Factor App](https://12factor.net/).
- **Kotlin:** the [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html), the [Android Kotlin style guide](https://developer.android.com/kotlin/style-guide) and the [library authors' guidelines](https://kotlinlang.org/docs/api-guidelines-introduction.html).
- **Kotlin Multiplatform:** the [Kotlin Multiplatform documentation](https://kotlinlang.org/docs/multiplatform/get-started.html), the [Compose Multiplatform compatibility page](https://kotlinlang.org/docs/multiplatform/compose-compatibility-and-versioning.html) and the [Android-KMP library plugin](https://developer.android.com/kotlin/multiplatform/plugin).
- **Next.js:** the [Next.js documentation](https://nextjs.org/docs) and the [support policy](https://nextjs.org/support-policy).
- **Nuxt:** the [Nuxt documentation](https://nuxt.com/docs), read from the `docs` folder of the `nuxt/nuxt` repository, and the [Nuxt releases](https://github.com/nuxt/nuxt/releases).
- **Python:** [PEP 8](https://peps.python.org/pep-0008/) and [PEP 257](https://peps.python.org/pep-0257/), the [Python Developer's Guide](https://devguide.python.org/versions/), and the documentation of [uv](https://docs.astral.sh/uv/), [Ruff](https://docs.astral.sh/ruff/), [mypy](https://mypy.readthedocs.io/) and [pytest](https://docs.pytest.org/).
- **SDLC:** [Semantic Versioning](https://semver.org/), [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- **Svelte:** the [Svelte documentation](https://svelte.dev/docs/svelte), the [Svelte CLI documentation](https://svelte.dev/docs/cli) and the [eslint-plugin-svelte guide](https://sveltejs.github.io/eslint-plugin-svelte/).
- **SvelteKit:** the [SvelteKit documentation](https://svelte.dev/docs/kit) and the [SvelteKit 3 migration guide](https://svelte.dev/docs/kit/migrating-to-sveltekit-3).
- **TypeScript:** the [TypeScript Handbook](https://www.typescriptlang.org/docs/) and the [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html).
- **Vue:** the [Vue documentation](https://vuejs.org/guide/introduction.html), the [Vue style guide](https://vuejs.org/style-guide/) and the [eslint-plugin-vue documentation](https://eslint.vuejs.org/).
- **Wails:** the [Wails documentation](https://wails.io/), read from the `docs/mpress/content` folder of the `wailsapp/wails` repository at the `v3.1.0` tag, and the [Wails v3 repository](https://github.com/wailsapp/wails).

## Contributing

Corrections and additions are welcome. For a wrong or outdated fact, open an issue. For a change to a note:

- Cite a source for each new claim, with its URL and the date you read it.
- Keep the set's structure: principles first, then topic notes in order.
- If a note names the tool versions it was checked with, check your examples with the same versions.
- Keep each pull request to one topic.
- By contributing, you agree that your text is licensed under [CC BY 4.0](LICENSE) and your code samples under the [MIT License](LICENSE-CODE), the same as the rest of the repository. You keep credit for your own contribution through the Git history.

## Licence

- The text in this repository (the notes, the digests in `agent-rules/`, and this README) is licensed under [CC BY 4.0](LICENSE). You may share and adapt it if you give credit.
- The code samples in the notes are licensed under the [MIT License](LICENSE-CODE).
- The notes summarise upstream guides and documentation. Those sources keep their own licences, and any quoted material stays under them.

### Attribution

If you share or adapt these notes, give credit as CC BY 4.0 requires: name the author, link to this repository, and say whether you made changes. For example:

> Based on *Programming Conventions* by Rusydy, <https://github.com/Rusydy/programming-conventions>, licensed under CC BY 4.0. Changes were made.

Keep the copyright notice in `LICENSE-CODE` with any code sample you copy.

Copyright 2026 Rusydy.
