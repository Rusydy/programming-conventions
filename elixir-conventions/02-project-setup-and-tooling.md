# Elixir Project Setup and Tooling

## Summary

This note sets up an Elixir 1.20 project with Mix and asdf. It adds the formatter, Credo and Dialyxir, and wires them into one `mix ci` command that CI runs. The formatter and Mix come with Elixir. Credo and Dialyxir are choices of this set, and the note marks them. Every command and file below ran on a scratch project, as the last section says.

## Rules

### Toolchain

1. **Pin both runtimes in `.tool-versions`.** Elixir 1.20 needs Erlang/OTP 27 to 29 ([compatibility and deprecations](https://elixir.hexdocs.pm/compatibility-and-deprecations.html)). Pin the OTP major in the Elixir version, because the precompiled Elixir build is made for one OTP major:

   ```
   erlang 29.2.1
   elixir 1.20.5-otp-29
   ```

2. **Install with asdf.** Install Erlang first, then Elixir. With asdf 0.16 or newer, `asdf set -u` writes `~/.tool-versions`, and `asdf set` inside a project writes the project's file. The Erlang plugin builds from source. On macOS it needs `openssl@3`: the plugin passes `--with-ssl=/opt/homebrew/opt/openssl@3`, and the build stops at configure when that folder is missing.
3. **Commit `.tool-versions`.** It is the one place that says which runtime the project needs.
4. **Require the minor in `mix.exs`.** `mix new` writes `elixir: "~> 1.20"`. Keep it.

### Creating a project

- Create it with `mix new <name>`. It writes `mix.exs`, `.formatter.exs`, `.gitignore`, `lib/`, `test/test_helper.exs` and a first test. A Phoenix project starts from its own generator ([Phoenix setup](../phoenix-conventions/02-project-setup-and-tooling.md)).
- Add the tools in `mix.exs` as development dependencies that never start with the app:

  ```elixir
  defp deps do
    [
      {:credo, "~> 1.7", only: [:dev, :test], runtime: false},
      {:dialyxir, "~> 1.4", only: [:dev, :test], runtime: false}
    ]
  end
  ```

  The Dialyxir README gives this form for Dialyxir. Credo's installation page was not readable when this note was written, so Credo copies the same form, and it worked.
- Commit `mix.lock`. Run `mix deps.get`, and never edit `deps/` or `_build/`.

### Formatting

- The formatter ships with Elixir. `mix new` writes a `.formatter.exs` that lists the files to format:

  ```elixir
  [
    inputs: ["{mix,.formatter}.exs", "{config,lib,test}/**/*.{ex,exs}"]
  ]
  ```

- Do not set `line_length`. The default is 98 columns: on Elixir 1.20.5 a 98-character call stays on one line and a 99-character call is split. The community style guide says the same.
- CI runs `mix format --check-formatted`. It exits with status 1 when a file is not formatted and writes nothing ([Mix.Tasks.Format](https://mix.hexdocs.pm/Mix.Tasks.Format.html)).
- `:import_deps` in `.formatter.exs` imports the formatter settings that a dependency exports, such as calls written without parentheses ([Mix.Tasks.Format](https://mix.hexdocs.pm/Mix.Tasks.Format.html)). Add a dependency there when its documentation says to.
- Run `mix format --migrate` only in its own commit. The Mix documentation says it changes the syntax tree and recommends a separate commit.

### Credo

- Credo is a static analyser for consistency and readability. It is a choice of this set, and no official guide requires it.
- Create the configuration with `mix credo gen.config`. It writes `.credo.exs` with `strict: false`. The Credo documentation says `strict: true` is the same as the `--strict` switch, and that it turns on the low-priority checks.
- Run it as `mix credo --strict` in CI and in the `ci` alias. On a three-file project it ran 69 checks in 0.01 seconds.
- Fix a finding, or turn the check off in `.credo.exs` with a written reason.

### Dialyzer

- Dialyxir wraps Dialyzer for Mix. It is a choice of this set. Typespecs are input for tools such as Dialyzer, and the compiler does not read them yet ([typespecs](https://elixir.hexdocs.pm/typespecs.html), [gradual set-theoretic types](https://elixir.hexdocs.pm/gradual-set-theoretic-types.html)).
- Keep the analysis tables (PLTs) inside the project, and ignore them in Git, so CI can cache one folder:

  ```elixir
  def project do
    [
      # ...
      dialyzer: [plt_local_path: "priv/plts", plt_core_path: "priv/plts"]
    ]
  end
  ```

  ```
  # .gitignore
  /priv/plts/*.plt
  /priv/plts/*.plt.hash
  ```

  Keep `priv/plts/.gitkeep` so the folder exists on a fresh clone.
- Run `mix dialyzer`. The first run builds the PLTs and takes a while: the full `mix ci` took about 48 seconds on a small project with Erlang and Elixir PLTs built from nothing. Later runs reuse them. A new Erlang or Elixir version rebuilds them.
- A `@spec` that disagrees with the code fails the run. A function that returns `1` under `@spec value() :: String.t()` printed "Success typing: () :: 1, but the spec is () :: String.t()", and the task exited with status 2.
- To skip known warnings, set `ignore_warnings: "dialyzer.ignore-warnings"` in the `dialyzer` options, and use `--list-unused-filters` in CI so stale entries show up.

### One command for CI

- Put the checks in one alias, so a laptop and CI run the same steps, and make the alias run in the test environment:

  ```elixir
  def project do
    [
      # ...
      aliases: aliases()
    ]
  end

  def cli do
    [preferred_envs: [ci: :test]]
  end

  defp aliases do
    [
      ci: [
        "format --check-formatted",
        "compile --warnings-as-errors",
        "credo --strict",
        "dialyzer",
        "test"
      ]
    ]
  end
  ```

- The order goes from cheap to slow: formatting, compile warnings, Credo, Dialyzer and then tests. A failing step stops the rest.
- `compile --warnings-as-errors` turns a compiler warning into a failure. An unused function argument stopped the alias at the compile step with "Compilation failed due to warnings", and Credo, Dialyzer and the tests did not run.
- Before you report a change as done, run `mix ci`.

### Version control files

- Commit: `mix.exs`, `mix.lock`, `.formatter.exs`, `.credo.exs`, `.tool-versions`, `lib/`, `test/` and `priv/plts/.gitkeep`.
- Ignore: `_build/`, `deps/`, `cover/`, `doc/`, `erl_crash.dump`, `*.ez` and the PLT files. `mix new` writes most of these.

## Checked with

All commands ran on 2026-12-30 on macOS, on a scratch project made with `mix new`, with Elixir 1.20.5 on Erlang/OTP 29.2.1, Credo 1.7.19 and Dialyxir 1.4.9 (Erlex 0.2.9, Bunt 1.0.0, Jason 1.4.5, File System 1.1.1 came in as dependencies).

- `mix new`, `mix deps.get`, `mix credo gen.config`, `mix format --check-formatted`, `mix compile --warnings-as-errors`, `mix credo --strict` and `mix dialyzer` ran clean on the new project.
- `mix ci` ran all five steps in order and passed, with the `cli/0` setting that moves it to the test environment.
- `mix format --check-formatted` exited with status 1 on a badly formatted file.
- Dialyzer reported the wrong `@spec` and exited with status 2.
- An unused variable failed `mix ci` at the compile step.
- Not checked: CI caching of the PLTs, `import_deps` with real dependencies, `.credo.exs` with custom checks, and Windows.

## Sources

Pages read on 2026-12-30:

- [Compatibility and deprecations](https://elixir.hexdocs.pm/compatibility-and-deprecations.html): OTP 27 to 29 for Elixir 1.20.
- [Mix.Tasks.Format](https://mix.hexdocs.pm/Mix.Tasks.Format.html): `.formatter.exs` options, `--check-formatted` and `--migrate`.
- [Credo configuration](https://credo.hexdocs.pm/config_file.html): `.credo.exs` and `strict`.
- [Dialyxir README](https://dialyxir.hexdocs.pm/readme.html): the dependency line, `plt_local_path`, `plt_core_path`, `ignore_warnings` and `--list-unused-filters`.
- [Typespecs](https://elixir.hexdocs.pm/typespecs.html) and [gradual set-theoretic types](https://elixir.hexdocs.pm/gradual-set-theoretic-types.html): what typespecs are for.
- The community [Elixir Style Guide](https://github.com/christopheradams/elixir_style_guide): the 98-column limit.
- The hex.pm API: the versions of Credo and Dialyxir.
