# Elixir Data and Pattern Matching

## Summary

This note says which data structure to use for key-value data, how to read a key, how to match, and how to treat a value that is not the one you planned for. The rule behind all of it is the official "assertive" style: write code that crashes on an unplanned value, because a supervisor restarts the failed process, instead of code that returns a wrong value. The compiler enforces some of these rules, Credo enforces two, and a reviewer enforces the rest. The note says which is which. Every claim marked "checked" ran on Elixir 1.20.5 on the scratch project.

## Rules

### Choose the structure

| Need | Use | Why |
| --- | --- | --- |
| Key-value data | A map | The Elixir guide calls maps the "go to" structure for key-value pairs. Maps accept any key and match on a subset of keys. |
| Optional arguments to a function | A keyword list, as the last argument | A keyword list has atom keys, keeps the order you wrote, and may repeat a key. The guide says they are mostly used as optional arguments. |
| Structured domain data | A struct | See [structs, types and specs](06-structs-types-and-specs.md). |
| A state or a name | An atom | Atoms are for identifying a resource or expressing a state or result. |

Sources: [keywords and maps](https://elixir.hexdocs.pm/keywords-and-maps.html) and [code-related anti-patterns](https://elixir.hexdocs.pm/code-anti-patterns.html).

### Read a key

| Notation | Key exists | Key missing | Use it for |
| --- | --- | --- | --- |
| `map.key` | Returns the value | Raises `KeyError` | A key that must be there: a struct, or a map with known atom keys |
| `map[:key]` | Returns the value | Returns `nil` | An optional key, or any `Access` data structure |

- **Use `map.key` for a key that must exist.** If you write `map[:key]` and the key is always there, you tell the reader and the compiler that it may be missing, and a missing key spreads as `nil` through the program instead of failing at the read. This is the official "non-assertive map access" anti-pattern.
- Checked: `%{a: 1}.a` returns `1`, a missing key through `.` raises `KeyError`, and `m[:zzz]` returns `nil`.
- Credo does not flag `point[:x]` on a key that always exists (checked). A reviewer checks this rule.

### Match precisely

- **Match the exact shapes you expect, and let anything else crash.** Write `{:ok, value}` and `{:error, reason}` as separate clauses, not a catch-all `_` that returns a default. The official "non-assertive pattern matching" anti-pattern is code that returns a wrong value for an input it did not plan for. The example on that page splits a query string with `Enum.at/2` and returns `"institution"` for `"university=institution=UFMG"`.
- Checked, with the error each one raises:
  - `{:ok, v} = {:error, :x}` raises `MatchError`.
  - `case {:error, :x} do {:ok, v} -> v end` raises `CaseClauseError`.
  - `%{b: b} = %{a: 1}` raises `MatchError`.
  - Calling a function that matches `%User{}` with a plain map raises `FunctionClauseError`.
- **A map pattern matches a subset.** `%{a: a} = %{a: 1, b: 2}` matches. A pattern on a key that the map lacks does not.
- **Do not match on a keyword list.** A list pattern needs the same number of items in the same order, and optional arguments may be missing. Checked: `[a: a] = [a: 1, b: 2]` raises `MatchError`. Read a keyword list with `Keyword.get/3` or `Keyword.fetch/2`.
- **Use `^` to match against a value you already have.** Checked: after `x = 1`, `^x = 2` raises `MatchError`.
- **Match a struct by name in the function head.** `def name(%User{name: name})` accepts a `User` and refuses a plain map with the same field (checked).

### Extract only what the clause needs

- In a function with several clauses or several arguments, extract in the head only the values that the pattern or guard uses. Take the rest in the body ([complex extractions in clauses](https://elixir.hexdocs.pm/code-anti-patterns.html)):

  ```elixir
  def drive(%User{age: age} = user) when age >= 18 do
    %User{name: name} = user
    "#{name} can drive"
  end

  def drive(%User{age: age} = user) when age < 18 do
    %User{name: name} = user
    "#{name} cannot drive"
  end
  ```

  The page says a small function that extracts both in the head is not an anti-pattern. Apply the rule when the function grows. This code compiled and returned `"Ani can drive"` (checked).
- Guards allow only guard-safe expressions. `when String.length(x) > 1` is a compile error: "cannot invoke remote function String.length/1 inside a guard" (checked). Use `byte_size/1`, a type check such as `is_binary/1`, or move the test into the body.

### Booleans and truthiness

- **Use `and`, `or` and `not` when the operands are booleans.** They assert that the left side is a boolean. `&&`, `||` and `!` accept any value. This is the official "non-assertive truthiness" anti-pattern, and the page says to use `and`, `or` and `not` for every call into Erlang code, because Erlang returns `:undefined` and `:error` where Elixir returns `nil`.
- Checked: `nil and true` and `1 and true` raise `BadBooleanError`, and `nil && true` returns `nil`.
- Credo did not flag `is_binary(name) && is_integer(age)` (checked). A reviewer checks this rule.

### Atoms

- **Never turn untrusted text into an atom with `String.to_atom/1`.** The VM never garbage-collects atoms, and it caps them at 1,048,576 (checked with `:erlang.system_info(:atom_limit)`). Map the strings to atoms by hand, or use `String.to_existing_atom/1`. Checked: it raised `ArgumentError` for an atom that does not exist, and `String.to_atom/1` made the new atom.
- **Turn on Credo's `Credo.Check.Warning.UnsafeToAtom`.** It is in the disabled list of the generated `.credo.exs`, so by default Credo did not flag `String.to_atom(s)` (checked). With the check enabled in a separate configuration file, Credo reported one warning for it. Move the check to the enabled list.

### Control flow

- Prefer clauses with patterns and guards, then `case`, then `cond`, then `if`. The Elixir guide says that if you nest several `if` blocks, consider `cond`.
- Credo's `Refactor.Nesting` is on by default. A function with three nested `if` blocks was flagged in the default run (checked).

## Decisions to review

| Decision | Why | Where to change it |
| --- | --- | --- |
| `Credo.Check.Warning.UnsafeToAtom` enabled | The generated config leaves it off, and the official anti-pattern page names the risk. | `.credo.exs` |
| Order "clauses, `case`, `cond`, `if`" | The guide says only to consider `cond` for nested `if`. The rest of the order is this set's choice. | A review comment |

## Checked with

On 2026-12-30, with Elixir 1.20.5 on Erlang/OTP 29.2.1 and Credo 1.7.19, on the scratch project:

- Every error named above came from running the code.
- Credo's default strict run flagged only the nested `if`. It did not flag `point[:x]` or `&&` on booleans.
- `Credo.Check.Warning.UnsafeToAtom` flagged `String.to_atom/1` when enabled.
- Not checked: Dialyzer on this code, and map update syntax, `Map.fetch!/2` and `Access` on nested data.

## Sources

Pages read on 2026-12-30:

- [Keyword lists and maps](https://elixir.hexdocs.pm/keywords-and-maps.html) and [Pattern matching](https://elixir.hexdocs.pm/pattern-matching.html): the match operator, subset matching on maps and keyword lists.
- [case, cond, and if](https://elixir.hexdocs.pm/case-cond-and-if.html): nested `if` and `cond`.
- [Code-related anti-patterns](https://elixir.hexdocs.pm/code-anti-patterns.html): complex extractions in clauses, dynamic atom creation, non-assertive map access, matching and truthiness.
- Credo 1.7.19: the generated `.credo.exs` and the source of the checks above.
