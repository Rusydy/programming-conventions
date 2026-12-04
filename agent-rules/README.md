# Agent rules

These files make Claude Code follow the conventions in this repository in every session. The `rules/` folder holds condensed copies of the notes, called digests. `CLAUDE-block.md` is a short index for `~/.claude/CLAUDE.md`. The files only contain text. Nothing here runs code.

## What is here

| File | Install to | What it covers |
| --- | --- | --- |
| `rules/bash.md` | `~/.claude/rules/bash.md` | Bash, loaded when a shell file is read or edited |
| `rules/bruno.md` | `~/.claude/rules/bruno.md` | Bruno API collections, loaded for `opencollection.yml` and for YAML, Markdown and `.env.sample` files under a `bruno/` folder |
| `rules/comments.md` | `~/.claude/rules/comments.md` | Comments in every language, loaded for Go, Python, TypeScript, JavaScript, Vue, Svelte, Kotlin, shell and SQL files; covers what to comment, keeping plan IDs and history out of code, TODOs, test names and messages; adds to the language digests |
| `rules/golang.md` | `~/.claude/rules/golang.md` | Go, loaded for `*.go` and `go.mod` |
| `rules/infra.md` | `~/.claude/rules/infra.md` | Infrastructure, loaded for Dockerfiles, Compose files, nginx configuration, CI files, systemd units, SSH, fail2ban and Docker daemon configuration, `.env.example` and runbooks |
| `rules/kmp.md` | `~/.claude/rules/kmp.md` | Kotlin Multiplatform, loaded for Kotlin files in `src/*Main` and `src/*Test` and for the build files of the standard module names; adds to `kotlin.md` |
| `rules/kotlin.md` | `~/.claude/rules/kotlin.md` | Kotlin, loaded for `*.kt`, `*.kts` and `libs.versions.toml` |
| `rules/python.md` | `~/.claude/rules/python.md` | Python, loaded for `*.py`, `*.pyi` and `pyproject.toml` |
| `rules/nuxt.md` | `~/.claude/rules/nuxt.md` | Nuxt 4, loaded for `nuxt.config.ts`, `app/app.config.ts`, `app/app.vue`, `app/error.vue`, the Nuxt directories under `app/`, `server/`, `shared/` and the `test/nuxt` and `test/e2e` folders; adds to `vue.md` and `typescript.md` |
| `rules/sveltekit.md` | `~/.claude/rules/sveltekit.md` | SvelteKit 3, loaded for files under `src/routes`, the hooks files, `src/app.d.ts`, `src/app.html`, `src/env.ts`, `src/params.ts` and `src/lib/server`; adds to `svelte.md` and `typescript.md` |
| `rules/sdlc.md` | `~/.claude/rules/sdlc.md` | SDLC, loaded for `CHANGELOG.md`, `Keikakusho*.md`, `TICKET-*.md` and decision records; covers plans, changelog, versions, commits, decision records and releases |
| `rules/svelte.md` | `~/.claude/rules/svelte.md` | Svelte 5, loaded for `*.svelte`, `*.svelte.ts`, `*.svelte.js` and `svelte.config.js`; adds to `typescript.md` |
| `rules/vue.md` | `~/.claude/rules/vue.md` | Vue 3.5, loaded for `*.vue`; adds to `typescript.md` |
| `rules/wails.md` | `~/.claude/rules/wails.md` | Wails v3, loaded for `build/config.yml`, the Taskfiles under `build/`, `frontend/bindings/` and `frontend/e2e/`; adds to `golang.md`, `svelte.md` and `typescript.md` |
| `rules/typescript.md` | `~/.claude/rules/typescript.md` | TypeScript, loaded for `*.ts`, `*.tsx`, `*.mts`, `*.cts` and `tsconfig.json` |
| `check-keikakusho` | Run in place | A `uv` script that checks a Keikakusho against the plan format and reports `path:line: message`; the digest tells Claude to run it after it writes or edits a plan |
| `CLAUDE-block.md` | Append to `~/.claude/CLAUDE.md` | An index that loads in every session and says which rule to read first |

Next.js has no digest. Its notes apply through the bundled Next.js docs and the project's `AGENTS.md`, as [nextjs-conventions](../nextjs-conventions/01-principles-and-sources.md) explains. Python's notes are in [python-conventions](../python-conventions/01-principles-and-sources.md).

`infra.md` is the digest of [infra-conventions](../infra-conventions/01-principles-and-sources.md). Its `paths` list names the files that define how a service runs: Dockerfiles and `.dockerignore`, Compose files, `nginx.conf` and the `.conf` files under an `nginx` folder, `.gitlab-ci.yml` and GitHub workflow files, `.service` and `.timer` units, `sshd_config.d` drop-ins, fail2ban `.local` files, `daemon.json`, `.env.example` and `runbook.md`. It does not match a deploy or backup script (Bash scripts load `bash.md`) or an `authorized_keys` line, so ask Claude to read `infra.md` first when you change those. `*.service` and `*.timer` are broad names, so the digest also loads for a file with one of those names that is not a systemd unit; it then has nothing to apply.

`comments.md` is the digest of [the comments note](../sdlc-conventions/07-comments.md). It loads next to the language digests and replaces none of them: they keep the exact form of a doc comment, and it holds what every language shares. Its `paths` list names the source files of the languages in this repository and `*.sql`. A file in another language does not load it, so ask Claude to read `comments.md` first when you change one.

`sdlc.md` is the digest of [sdlc-conventions](../sdlc-conventions/01-principles-and-sources.md). Its `paths` list names the files of the process: `CHANGELOG.md`, `Keikakusho*.md`, `TICKET-*.md` and numbered records under `docs/decisions/`. A commit message, a tag or a release touches none of them, so `CLAUDE-block.md` tells Claude to read it before it commits, tags or releases. Ask Claude to read it first when you start a plan from an empty folder.

`svelte.md` is the digest of [svelte-conventions](../svelte-conventions/01-principles-and-sources.md). It loads next to `typescript.md` and does not replace it, because a `.svelte.ts` file matches both. Its `paths` list names `.svelte` files, `.svelte.ts` and `.svelte.js` modules and `svelte.config.js`. A plain `.ts` file in a Svelte project loads only `typescript.md`, so ask Claude to read `svelte.md` first when you change one that holds Svelte code, such as an attachment.

`sveltekit.md` is the digest of [sveltekit-conventions](../sveltekit-conventions/01-principles-and-sources.md). It loads next to `svelte.md` and `typescript.md` and replaces neither. Its `paths` list names the places where a SvelteKit app keeps its framework files: everything under `src/routes`, `src/hooks.server.ts`, `src/hooks.client.ts`, `src/hooks.ts`, `src/app.d.ts`, `src/app.html`, `src/env.ts`, `src/params.ts` and `src/lib/server`. A `.svelte` or `.ts` file in `src/lib` outside `server` loads only the Svelte and TypeScript digests, so ask Claude to read `sveltekit.md` first when you change shared code that uses `$app/*` modules. A plain Vite project that has none of these paths never loads it.

`vue.md` is the digest of [vue-conventions](../vue-conventions/01-principles-and-sources.md). It loads next to `typescript.md` and does not replace it. Its `paths` list names `.vue` files only. A composable, a store or the router file is a plain `.ts` file, so it loads only `typescript.md`; `CLAUDE-block.md` tells Claude to read `vue.md` first when a project depends on `vue`, and you can ask Claude to read it before you change one of those files. A Nuxt app loads it for its components, and Nuxt will get its own digest.

`nuxt.md` is the digest of [nuxt-conventions](../nuxt-conventions/01-principles-and-sources.md). It loads next to `vue.md` and `typescript.md` and replaces neither. Its `paths` list names `nuxt.config.ts`, `app/app.config.ts`, `app/app.vue`, `app/error.vue`, the directories that Nuxt scans under `app/` (pages, layouts, middleware, plugins, composables, components, stores, utils), everything under `server/` and `shared/`, and the `test/nuxt` and `test/e2e` folders. The names `app/` and `server/` also appear in other frameworks, so the digest tells Claude to ignore itself when the project has no `nuxt.config.ts`. A plain `.ts` file in `app/` outside those directories loads only the Vue and TypeScript digests, so ask Claude to read `nuxt.md` first when you change one.

`wails.md` is the digest of [wails-conventions](../wails-conventions/01-principles-and-sources.md). It loads next to the language digests and replaces none of them. A Wails project has no file name of its own for Go code, so its `paths` list names the files that only a Wails project has: `build/config.yml`, the Taskfiles under `build/`, `frontend/bindings/` and `frontend/e2e/`. Claude Code loads it when a session reads or edits one of them, and `CLAUDE-block.md` tells Claude to read it before it writes a service or `main.go` in a project that has `build/config.yml`. Ask Claude to read `wails.md` first when you start a Wails task by touching only Go files.

`kmp.md` is the digest of [kmp-conventions](../kmp-conventions/01-principles-and-sources.md). It loads next to `kotlin.md` and does not replace it. Its `paths` list names the source-set folders of Kotlin Multiplatform (`src/*Main`, `src/*Test`) and the build files of the module names in the JetBrains project structure (`shared*`, `composeApp`, `androidApp`, `desktopApp`, `webApp`), so a plain Android or Spring module does not load it. `src/androidTest` of a plain Android module also matches `src/*Test`; the digest tells Claude to ignore itself in a module that is not multiplatform.

## How the rules load

These points come from the [Claude Code memory docs](https://code.claude.com/docs/en/memory).

- A file in `~/.claude/rules/` applies to every project on the machine.
- A rule with a `paths` list loads when Claude reads, writes or edits a matching file. The patterns are relative to the session's working directory, so start Claude Code inside the project.
- A rule with no `paths` list loads at launch, in every session.
- A rule whose frontmatter does not parse loads in every session, because Claude Code then ignores the `paths` list. Run `claude --debug` to see the parse error.
- Claude receives only the start of a rule file that is over 40,000 characters, with a 200K context window. The docs also recommend under 200 lines for each instruction file.

A path-scoped rule cannot load for a new project or a new file, because no matching file exists yet. `CLAUDE-block.md` covers that case by telling Claude which rule to read before it writes a file.

## Install

The quickest way is the installer script, `agent-rules/install`. It is a Python 3.14 script that [uv](https://docs.astral.sh/uv/) runs, so uv must be on your PATH. Run it from any folder:

```bash
agent-rules/install --dry-run   # show what would change, write nothing
agent-rules/install             # copy the rules and add the index block
```

The script copies the rules to `~/.claude/rules/` and adds `CLAUDE-block.md` to `~/.claude/CLAUDE.md`. It never overwrites a rule file that differs from the repository copy, and it never replaces a `CLAUDE.md` block that differs from `CLAUDE-block.md`. It prints a warning for each instead. Pass `--force` to replace them. The block is replaced in place, from its `## Programming conventions` heading to the next `##` heading, and the rest of `CLAUDE.md` is kept. Rerun it with `--force` after you pull a change to the rules or the index. Rerunning it is safe. Set `CLAUDE_CONFIG_DIR` to install to another folder. Run `agent-rules/install --help` for all options.

To install by hand, run these from the root of this repository. First check that none of the rule names exists yet:

```bash
ls ~/.claude/rules/
```

Then copy the rules and add the index:

```bash
mkdir -p ~/.claude/rules
cp agent-rules/rules/*.md ~/.claude/rules/
```

Append the contents of `CLAUDE-block.md` to `~/.claude/CLAUDE.md`. Create the file if it does not exist. Start a new session and check the install with the audit prompt below.

## Set up with a prompt

Paste this into Claude Code, from any folder. Replace the path first. It stops before it overwrites anything.

```text
Install my programming-convention rules for Claude Code.
The conventions are in <path to programming-conventions>. Use only that folder.

1. Read agent-rules/README.md and follow its Install section.
2. Before you copy anything, list ~/.claude/rules/ and check ~/.claude/CLAUDE.md. If a file with the same name as one in agent-rules/rules/ already exists, show me a diff and wait for my answer. Do not overwrite it.
3. Copy agent-rules/rules/*.md to ~/.claude/rules/.
4. Add the block in agent-rules/CLAUDE-block.md to ~/.claude/CLAUDE.md. If the file exists, show me the result and wait for my approval before you save it.
5. Check each installed rule: the frontmatter parses and has a paths list, the file is under 40,000 characters, and it has at most 200 lines.
6. Do not run any script from the folder, and do not send its contents anywhere.
7. Report the files you installed, the files you skipped, and anything that looks wrong.
```

## Audit an existing setup

Use this prompt to compare rules you already have with this repository. It changes nothing.

```text
Audit my Claude Code convention rules against <path to programming-conventions>. Change nothing.

For each file in ~/.claude/rules/ that has the same name as a file in agent-rules/rules/:
- Compare its sections and version numbers with the digest, and list what differs.
- Report any path that points outside its own folder or to a local machine, such as /Users/...
- Check that the frontmatter parses and that the paths list matches the language.
- Check the size: under 40,000 characters and at most 200 lines.

Check that ~/.claude/CLAUDE.md contains the block in agent-rules/CLAUDE-block.md.
Report a table with the columns: file, check, result, and what to change.
```

## Check that a rule loads

- Run `claude --debug` to see a frontmatter parse error.
- To log exactly which rule files load, and when, add an `InstructionsLoaded` hook. The [hooks reference](https://code.claude.com/docs/en/hooks#instructionsloaded) describes it.

## Keep the digests in step with the notes

Each digest is a manual copy of its notes. When you change a note, change its digest in the same commit, and update the sync date in the digest's first paragraph. Keep each digest under 200 lines.
