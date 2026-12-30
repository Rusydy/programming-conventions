# Elixir Project Layout and Naming

## Summary

This note says where files go in a Mix project, how a file is named after its module, how names are cased and spelled, and in which order the parts of a module appear. The official naming conventions come first and the community style guide fills the gaps. The compiler enforces almost none of this, so the note records which rule Credo checks and which rule only a reviewer can check. Every claim marked "checked" ran on the scratch project of [the setup note](02-project-setup-and-tooling.md).

## Rules

### Project layout

- A Mix project has `lib/` for code and `test/` for tests. `mix new probe` writes `lib/probe.ex`, `test/probe_test.exs` and `test/test_helper.exs`.
- The application name is lowercase snake_case, and the root module is its CamelCase form. `mix new MyApp` is refused: the application name must start with a lowercase ASCII letter, followed by lowercase letters, digits or underscores (checked).
- Give every module the root module as its prefix: `Probe.Parser`, not `Parser`. This also keeps the modules of a library out of other libraries' names ([namespace trespassing](https://elixir.hexdocs.pm/code-anti-patterns.html)).
- Do not repeat a fragment in a module name. `Todo.Item`, not `Todo.Todo` ([Elixir Style Guide](https://github.com/christopheradams/elixir_style_guide)).
- Do not put code in `_build/` or `deps/`, and do not commit either.

### Files and modules

- **One module per file.** The style guide allows an exception for a module that only another module uses, such as a module in a test.
- **The file name is the snake_case of the module name, and each level of nesting is a directory.** `Probe.Parser.XMLParser` lives in `lib/probe/parser/xml_parser.ex`. The Elixir documentation calls this a convention only, because any file name compiles to the same code.
- **Let `Macro.underscore/1` give the name.** `Macro.underscore("Probe.Parser.XMLParser")` returns `"probe/parser/xml_parser"` (checked).
- **Acronyms keep their capitals in the module and become one lowercase word in the file.** `Macro.camelize("xml_parser")` returns `"XmlParser"`, so the conversion does not round-trip. Write the module name by hand and the file name from `Macro.underscore/1`.
- **The compiler does not check the file name.** A module `Probe.Parser.XMLParser` saved in `lib/wrong_file.ex` compiled and ran (checked). Credo has no check for it either, so a reviewer checks it.
- **Test files end in `_test.exs`.** `mix test` skipped a file called `parser_tests.exs` and ran only the other tests (checked). Credo's default checks flag it with "Test files that `use ExUnit.Case` should end with `_test.exs`" (checked).
- **Test files mirror `lib/`.** The test for `lib/probe/parser.ex` is `test/probe/parser_test.exs`. This is a rule of this set. The Elixir documentation does not state it.

### Casing

| Thing | Style | Example |
| --- | --- | --- |
| Variable, function, module attribute | snake_case | `some_map`, `@max_retries` |
| Atom | snake_case | `:not_found` |
| Module | CamelCase, acronyms in capitals | `Probe.Parser`, `SomeXML` |
| File and directory | snake_case | `xml_parser.ex` |
| Exception module | CamelCase with a trailing `Error` | `Probe.ParseError` |

Sources: [naming conventions](https://elixir.hexdocs.pm/naming-conventions.html) and the style guide, which lists `SomeXML` as preferred over `SomeXml`.

- Credo's default checks flag a function called `someFunction` ("should be written in snake_case") and a module called `Some_Module` ("should be written in PascalCase") (checked).
- Credo did not flag `SomeXml`. Acronym capitals are a rule for the reviewer.
- Write an atom with a space or a capital, such as `:"some atom"` or `:SomeAtom`, only when an outside system dictates it.

### Function names

- **A function that returns a boolean ends in `?`.** `cool?/1`, `String.contains?/2`.
- **A check that is valid in a guard starts with `is_` and has no `?`.** `is_list/1`, and a `defguard is_cool(var)`. Never combine the two: `is_cool?` is wrong. Credo's default checks flag it: "Predicate function names should not start with 'is', and should end in a question mark" (checked).
- **A trailing `!` marks a function that raises instead of returning `{:ok, _}` or `{:error, _}`.** `File.read/1` returns a tuple and `File.read!/1` returns the value or raises. Write the tuple version first and build the bang version on it ([errors and `with`](07-errors-and-with.md)).
- **`size` means constant time and `length` means linear time.** `map_size/1` and `tuple_size/1` against `length/1` and `String.length/1`. Use the words the same way in your own names.
- **For key-value data, `get` returns a default, `fetch` returns `{:ok, value}` or `:error`, and `fetch!` raises.** Keep these meanings when you write a lookup.
- **A value you do not use goes to `_` or `_name`.** `{:ok, _contents} = File.read("README.md")`. A function whose name starts with `_` is never imported by default, and a name in the `__foo__` form is reserved for compile-time metadata, so do not invent one.
- **A private function does not share the name of a public function, and the `def name` and `defp do_name` pair is discouraged.** Name the private function for what it does differently:

  ```elixir
  def sum(list), do: sum_total(list, 0)

  defp sum_total([], total), do: total
  defp sum_total([head | tail], total), do: sum_total(tail, head + total)
  ```

  Credo did not flag a `sum/1` and `do_sum/2` pair (checked), so a reviewer checks this rule.

### Order of the parts of a module

Order the parts as the style guide says, with a blank line between groups and the terms in each group sorted alphabetically:

1. `@moduledoc`
2. `@behaviour`
3. `use`
4. `import`
5. `require`
6. `alias`
7. other module attributes
8. `defstruct`
9. `@type`
10. `@callback`, `@macrocallback` and `@optional_callbacks`
11. macros, guards and functions

```elixir
defmodule Probe.Layout do
  @moduledoc false

  use GenServer

  import Enum

  require Logger

  alias Probe.Parser.XMLParser

  @attr 1

  def init(state), do: {:ok, state, XMLParser, @attr, count([]), Logger}
end
```

- Use `__MODULE__` when a module names itself, so a rename does not break it. Set `alias __MODULE__, as: Name` if a shorter name reads better.
- Credo's `StrictModuleLayout` check enforces an order, but it is off by default, and its own default order puts `alias` before `require`. The style guide puts `require` before `alias`. Checked: with the check enabled and its default order, a module in the style guide's order was flagged twice. With `order: ~w/moduledoc behaviour use import require alias module_attribute public_fun private_fun/a` it passed.
- Enable the check with that `order` in `.credo.exs`, so Credo and the style guide agree. Move the check from the `disabled` list to the `enabled` list and give it the `order` parameter. The test used a separate configuration file, so the move in the generated `.credo.exs` is not checked.

## Decisions to review

| Decision | Why | Where to change it |
| --- | --- | --- |
| Style guide order for module parts, with Credo's `StrictModuleLayout` set to match | The style guide and Credo's default disagree on `alias` and `require`. The style guide is the document readers know, so Credo follows it. | `.credo.exs`, the `order` parameter |
| Tests mirror `lib/` | It makes the test for a module easy to find. No official page says so. | [testing](10-testing.md) |
| No `defp do_name` pairs | The style guide discourages them. Credo does not check them. | A review comment |

## Checked with

On 2026-12-30, on the scratch project of the setup note, with Elixir 1.20.5 on Erlang/OTP 29.2.1 and Credo 1.7.19:

- `mix new MyApp` was refused with the application name rule above.
- A module saved under the wrong file name compiled and ran.
- `mix test` ignored `parser_tests.exs`, and Credo warned about it.
- Credo flagged `someFunction`, `Some_Module` and `is_cool?`. It did not flag `SomeXml` or the `do_sum` pair.
- `Macro.underscore/1` and `Macro.camelize/1` gave the results above.
- `StrictModuleLayout` flagged the style guide's order under Credo's default order, and passed it under the changed `order`.
- Not checked: the underscore-function import example from the naming page (my test file failed for a different reason), umbrella projects, and the generated `.credo.exs` after the move.

## Sources

Pages read on 2026-12-30:

- [Naming conventions](https://elixir.hexdocs.pm/naming-conventions.html): casing, file names, underscore, `?`, `is_`, `!`, `size` and `length`, and `get` and `fetch`.
- [Code-related anti-patterns](https://elixir.hexdocs.pm/code-anti-patterns.html): namespace trespassing.
- The community [Elixir Style Guide](https://github.com/christopheradams/elixir_style_guide): the naming, modules and exceptions sections, licensed CC BY 3.0.
- Credo 1.7.19: the `explain` text and the source of `Credo.Check.Readability.StrictModuleLayout`.
