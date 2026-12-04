## Programming conventions

Before you write or change code in one of these languages, or the infrastructure files below, check that its convention rule is in context. If it is not, read the rule file first:

- Bash (`*.sh`, `*.bash`, `*.bats`, files in `bin/`): `~/.claude/rules/bash.md`
- Go (`*.go`, `go.mod`): `~/.claude/rules/golang.md`
- Kotlin (`*.kt`, `*.kts`, `libs.versions.toml`): `~/.claude/rules/kotlin.md`
- Kotlin Multiplatform (a module with a `commonMain` source set or the `org.jetbrains.kotlin.multiplatform` plugin, and its Gradle build files): `~/.claude/rules/kmp.md`, together with `kotlin.md`
- Python (`*.py`, `*.pyi`, `pyproject.toml`): `~/.claude/rules/python.md`
- TypeScript (`*.ts`, `*.tsx`, `*.mts`, `*.cts`, `tsconfig.json`): `~/.claude/rules/typescript.md`
- Svelte (`*.svelte`, `*.svelte.ts`, `svelte.config.js`): `~/.claude/rules/svelte.md`, together with `typescript.md`
- SvelteKit (`src/routes/**`, `src/hooks.*.ts`, `src/env.ts`, `src/params.ts`, `src/lib/server/**`): `~/.claude/rules/sveltekit.md`, together with `svelte.md` and `typescript.md`
- Vue (`*.vue`, and a composable, store or router file in a project that depends on `vue`): `~/.claude/rules/vue.md`, together with `typescript.md`
- Nuxt (a project with `nuxt.config.ts`; `app/**`, `server/**`, `shared/**`): `~/.claude/rules/nuxt.md`, together with `vue.md` and `typescript.md`
- Wails (a project with `build/config.yml` and a `frontend/` folder; Go services, `main.go`, `frontend/bindings`): `~/.claude/rules/wails.md`, together with `golang.md`, and `svelte.md` and `typescript.md` for `frontend/`
- Next.js: follow the bundled docs in `node_modules/next/dist/docs/` when the project has them, and the `nextjs-conventions` folder of the programming-conventions repository.
- Infrastructure (Dockerfiles, Compose files, nginx and CI configuration, systemd units, SSH, fail2ban and Docker daemon settings, runbooks, deploy and backup scripts): `~/.claude/rules/infra.md`, together with `bash.md` for scripts
- Bruno API collections (`opencollection.yml`, files under a `bruno/` folder): `~/.claude/rules/bruno.md`
- Comments, in every language above (comments, doc comments, TODOs, test names, test data, log and error messages): `~/.claude/rules/comments.md`
- SDLC (`CHANGELOG.md`, `Keikakusho*.md`, `TICKET-*.md`, decision records in `docs/decisions/`): `~/.claude/rules/sdlc.md`. Read it before you write a commit message, tag, release or plan, even when no such file is open

A project's own documented conventions come first. The rules apply where the project is silent. Generated code is exempt.
