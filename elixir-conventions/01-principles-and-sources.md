# Elixir Principles and Sources of Truth

## Summary

These principles apply to every Elixir project. They put the language's documented behaviour, its formatter and its compiler warnings ahead of local style. Elixir has no official style guide, so the official naming conventions and the official anti-pattern catalogue come first, and the community style guide and Credo fill the gaps. The Phoenix set builds on this one.

## Rules

### Principles

1. **Let the formatter decide.** Run `mix format` and `mix format --check-formatted` in CI. Never argue about layout that the formatter produces ([project setup and tooling](02-project-setup-and-tooling.md#formatting)).
2. **Follow the official naming rules.** snake_case for functions, variables and atoms, CamelCase for modules, `?` for booleans, `is_` for guard-safe checks and `!` for raising variants ([naming and layout](03-project-layout-and-naming.md)).
3. **Match precisely and let the unexpected crash.** Match `{:ok, value}` and `{:error, reason}` by name, use `map.key` for required keys, and avoid a catch-all `_` branch that hides a bad value ([data and pattern matching](04-data-and-pattern-matching.md)).
4. **Return tuples, reserve exceptions.** A function that can fail in normal use returns `{:ok, _}` or `{:error, _}`. A bang variant raises and is built on the tuple version ([errors and `with`](07-errors-and-with.md)).
5. **Model data with structs and atoms.** Use a struct for structured domain data and an atom for a state. Avoid booleans that overlap and primitives that carry structure ([structs, types and specs](06-structs-types-and-specs.md)).
6. **Use a process only for a runtime reason.** Concurrency, shared state and isolation are runtime reasons. Organising code is not one. Every long-running process sits under a supervisor ([processes, OTP and supervision](08-processes-otp-and-supervision.md)).
7. **Document the public API, not the obvious.** `@moduledoc` and `@doc` for public modules and functions, `@moduledoc false` for internals, and no comment that repeats the code ([documentation and comments](09-documentation-and-comments.md)).
8. **Test with ExUnit and doctests.** Write `async: true` tests unless a test touches global state, and mock only behaviours ([testing](10-testing.md)).
9. **Pass options, do not read global config in a library.** An application reads `config/runtime.exs`. A library takes its options as arguments ([dependencies, config and security](11-dependencies-config-and-security.md)).
10. **Wait for a second use case.** Do not add a macro, a behaviour or a protocol before a second implementation needs it.

### Order of precedence

When two sources disagree, the lower number wins.

1. The documented behaviour of Elixir, Erlang/OTP and Mix, and their release notes.
2. The official naming conventions and the official anti-pattern catalogue.
3. The notes in this folder.
4. The community [Elixir Style Guide](https://github.com/christopheradams/elixir_style_guide).
5. The checks of Credo and the warnings of the compiler and Dialyzer that the notes name.

### Applying the notes

- **New code** follows every note in this folder.
- **Existing code:** apply the notes to the lines you write or change, and leave the rest alone unless someone asks for a clean-up.
- **Mechanical changes** (formatter runs, `mix format --migrate`, dependency bumps) go in their own commits. The Mix documentation says `--migrate` changes the syntax tree, so review it on its own.
- **Generated code** is exempt: `_build/`, `deps/`, and the files that `mix phx.gen.*` write until you edit them.
- **Shared and team repositories:** when a repository documents its own conventions, follow those first, and apply these notes where it is silent.

### Decisions to review

These choices were made while writing the notes, because the sources disagree or leave the choice open. Each can be reversed in the place named.

| Decision | Why | Where to change it |
| --- | --- | --- |
| Credo in strict mode in CI | The Credo configuration page says `strict` defaults to false and turns on the low-priority checks, like `mix credo --strict`. Strict mode teaches the most and catches the style drift that the formatter cannot. | [setup](02-project-setup-and-tooling.md#credo) |
| Dialyxir in CI | The typespecs page says tools such as Dialyzer use typespecs to find type inconsistencies, and the compiler does not read them yet. Dialyzer catches `@spec` that disagrees with the code. Drop it when the compiler's typed signatures replace it. This is a choice, not an official rule. | [setup](02-project-setup-and-tooling.md#dialyzer) |
| Lines up to the formatter default, no custom `line_length` | The community guide says to limit lines to 98 characters. Checked with Elixir 1.20.5: the formatter keeps a 98-character call on one line and splits a 99-character one, so 98 is its default. A custom width splits the community from this set for no gain. | [setup](02-project-setup-and-tooling.md#formatting) |
| No `def name` / `defp do_name` pairs | The community guide advises against the pattern, because the private name says nothing. Name the private function for what it does. | [naming and layout](03-project-layout-and-naming.md) |
| `Req` as the HTTP client | The Req documentation describes a batteries-included client with retry, redirects and a `Req.Test` helper. No source read compares it with HTTPoison or Tesla, so this is a choice, not a ruling. | [Phoenix: external services](../phoenix-conventions/09-http-clients-and-external-services.md) |

### Version policy

- **Elixir:** run 1.20.x. On 2026-12-30 the documentation shows 1.20.5, and the compatibility table gives 1.20 bug-fix and security support. Elixir 1.19 and older get security patches only.
- **Erlang/OTP:** Elixir 1.20 needs OTP 27 and supports 27 to 29. Install the newest OTP that Elixir 1.20 supports, and pin both in `.tool-versions` for asdf.
- **Tools on 2026-12-30:** Credo 1.7.19 (MIT), Dialyxir 1.4.9 (Apache-2.0), Mox 1.3.2 (Apache-2.0) and Req 0.7.5 (Apache-2.0), read from the hex.pm API. Each has tens of millions of downloads.
- **Types:** Elixir is adding a gradual, set-theoretic type system to the compiler. The current milestone infers types from existing code and needs no source changes. User-written type signatures are planned for a later milestone. Keep writing `@spec` until the compiler reads signatures.
- **Upgrades:** move one tool at a time, in its own pull request, and read the release notes first. A new Erlang or Elixir version forces Dialyzer to rebuild its PLT.

### Working with coding agents

- **Agent rule:** a condensed digest of these notes will live in `agent-rules/rules/elixir.md`. Install it as a user-level Claude Code rule, as [agent-rules](../agent-rules/README.md) describes. The digest is a manual copy, so update it in the same change whenever a note here changes.
- **Loading the digest:** the rule's `paths` field names `*.ex`, `*.exs` and `mix.exs`. It loads next to `comments.md`.
- Tell agents to run `mix format --check-formatted`, `mix credo --strict`, `mix dialyzer` and `mix test` before they report Elixir changes as done, and to read the installed Elixir version before they use an API.

## Sources and raw notes

Pages read on 2026-12-30:

- [Naming conventions](https://elixir.hexdocs.pm/naming-conventions.html): casing, file names, underscore, `?`, `!`, `is_`, `size` against `length`, and `get`, `fetch` and `fetch!`.
- [Code-related anti-patterns](https://elixir.hexdocs.pm/code-anti-patterns.html): comment overuse, complex `else` in `with`, dynamic atom creation, long parameter lists, non-assertive map access, matching and truthiness, and structs with 32 or more fields.
- [Design-related anti-patterns](https://elixir.hexdocs.pm/design-anti-patterns.html): alternative return types, boolean obsession, exceptions for control flow, primitive obsession, unrelated multi-clause functions, and application config in libraries.
- [Process-related anti-patterns](https://elixir.hexdocs.pm/process-anti-patterns.html): code organisation by process, scattered process interfaces, sending unnecessary data and unsupervised processes.
- [Writing documentation](https://elixir.hexdocs.pm/writing-documentation.html): `@moduledoc`, `@doc`, `@doc false`, doctests, `:since` and `@deprecated`.
- [Typespecs](https://elixir.hexdocs.pm/typespecs.html): `@spec`, `@type`, `@typep`, `@opaque`, `String.t()` and `no_return()`.
- [Compatibility and deprecations](https://elixir.hexdocs.pm/compatibility-and-deprecations.html): the support table and the minimum OTP.
- [Gradual set-theoretic types](https://elixir.hexdocs.pm/gradual-set-theoretic-types.html): the milestones of the type system.
- [Mix.Tasks.Format](https://mix.hexdocs.pm/Mix.Tasks.Format.html) (Mix 1.20.5): `.formatter.exs` options and `--check-formatted`.
- [Credo configuration](https://credo.hexdocs.pm/config_file.html) and [overview](https://credo.hexdocs.pm/overview.html) (Credo 1.7.19): `.credo.exs`, `strict` and the check groups.
- [Dialyxir](https://dialyxir.hexdocs.pm/readme.html) (1.4.9), [ExUnit](https://ex-unit.hexdocs.pm/ExUnit.html) and [ExUnit.Case](https://ex-unit.hexdocs.pm/ExUnit.Case.html) (1.20.5), [Mox](https://mox.hexdocs.pm/Mox.html) (1.3.2) and [Req](https://req.hexdocs.pm/Req.html) (0.7.5).
- The community [Elixir Style Guide](https://github.com/christopheradams/elixir_style_guide), licensed CC BY 3.0: formatting, expressions, naming, module attribute order, documentation and testing.
- The ElixirForum thread [The Elixir Style Guide](https://forum.elixirforum.com/t/the-elixir-style-guide/2534/14): why there is no official guide. It is old, so the situation may have changed.

Checked on 2026-12-30:

- Every URL above returns HTTP 200. I read the Markdown source of the Elixir pages, the Mix.Tasks.Format page, the Credo configuration page, the Dialyxir README, the ExUnit and ExUnit.Case pages, the Req page, the Mox page and the community style guide, and compared each rule in this note with its page. The rules on naming, `!`, `?` and `is_`, atoms and the atom limit, structs with 32 fields, `with`, booleans, exceptions, primitives, library configuration, the three process anti-patterns, `@moduledoc false`, `String.t()`, `no_return()`, the OTP range and Elixir 1.20 support, `--check-formatted`, `--migrate`, Credo `strict`, Mox behaviours and `async`, the 98-column limit, and the `defp do_name` advice all match.
- Elixir 1.20.5 on OTP 29 is installed, and the 98-column default was run against it.

Not yet done:

- The Phoenix, Ecto and Oban pages are not part of this set.
- Req, Dialyxir in CI and Credo in strict mode are choices. No source calls them the best practice.
- No example in this set has run beyond the line-length test. A note gains a "checked with" line only after its examples run.
