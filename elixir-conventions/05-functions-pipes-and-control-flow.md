# Elixir Functions, Pipes and Control Flow

## Summary

This note says how to define functions, when to use the pipe operator, how many arguments a function takes, and which control flow form to pick. The formatter and the compiler enforce part of it, Credo enforces more, and two of its checks are off by default, so the note turns them on. The rest is for the reviewer. Every claim marked "checked" ran on Elixir 1.20.5 on the scratch project.

## Rules

### Defining functions

- **Use parentheses when a function has arguments, and none when it has none.** `def some_function(arg1, arg2)` and `def some_function do`. Credo's default checks flagged `def zero()` with "Do not use parentheses when defining a function which has no arguments" (checked).
- **Call a zero-arity function with parentheses.** `zero()` is a call, and a bare `zero` is a variable. On Elixir 1.20.5 a bare call is a compile error: `error: undefined variable "helper"` (checked). The style guide says the compiler only warned from 1.4.
- **Keep the clauses of one function together.** Separating the clauses of `f/1` with another function gives a compiler warning: "clauses with the same name and arity should be grouped together" (checked). With `--warnings-as-errors` in `mix ci`, it fails.
- **Write one-line clauses together and separate multi-line clauses with a blank line.** When one function has more than one multi-line clause, write every clause multi-line ([style guide](https://github.com/christopheradams/elixir_style_guide)).
- **Split a multi-clause function whose clauses do unrelated work.** The official "unrelated multi-clause function" anti-pattern is an `update/1` with one clause for a `Product` and another for an `Animal`, which needs a `@doc` full of conditions. Name them `update_product/1` and `update_animal/1`. Several clauses for one concept are fine ([design anti-patterns](https://elixir.hexdocs.pm/design-anti-patterns.html)).
- **Do not change a function's return type with an option.** Add a second function instead. See [errors and `with`](07-errors-and-with.md).

### Arguments

- **Keep a function to a few arguments.** Credo's `Refactor.FunctionArity` is on by default, and it flagged an arity of 9 with "max is 8" (checked). The official "long parameter list" anti-pattern says to group related arguments in maps or structs, or in a keyword list when they are optional. It also says a function that needs half a dozen unrelated arguments may be doing too much.
- **Put options in a keyword list as the last argument, and omit the brackets.** `some_function(foo, bar, a: "baz", b: "qux")` ([style guide](https://github.com/christopheradams/elixir_style_guide)). How to read the options is in [data and pattern matching](04-data-and-pattern-matching.md#choose-the-structure).

### Pipes

- **Use the pipe to read a chain of calls from left to right.** The Elixir guide says it passes the result on the left as the first argument of the call on the right. `1..10 |> Enum.map(&(&1 * 2)) |> Enum.take(3)` returned `[2, 4, 6]` (checked).
- **Start the chain with a bare value.** Write `some_string |> String.trim() |> String.downcase()`, not `String.trim(some_string) |> String.downcase()`. Credo's `Refactor.PipeChainStart` flagged the second form with "Pipe chain should start with a raw value" (checked).
- **Do not use the pipe for one call.** Write `String.downcase(s)`, not `s |> String.downcase()`. Credo's `Readability.SinglePipe` flagged the single pipe (checked).
- **Both checks are off in the generated `.credo.exs`.** By default Credo reported neither (checked). Move `Credo.Check.Readability.SinglePipe` and `Credo.Check.Refactor.PipeChainStart` from the disabled list to the enabled list. The test used a separate configuration file, so the move in the generated file is not checked.
- **Use parentheses on every call in a pipe.** `mix format` writes them for you: `s |> String.downcase |> String.trim` became `s |> String.downcase() |> String.trim()` (checked).
- **Do not pipe into an anonymous function.** `x |> (fn y -> y + 1 end).()` is flagged by Credo's default checks with "Avoid piping into anonymous function calls" (checked). Name the function.
- **Lay out a long pipe with one call per line, not indented.** On the right of `=`, start the chain on a new line, indented:

  ```elixir
  sanitized_string =
    some_string
    |> String.downcase()
    |> String.trim()
  ```

  The style guide warns that pasting a multi-line pipe into IEx can fail, because IEx runs the first line alone. Wrap the paste in parentheses.

### `Enum` and `Stream`

- **Use `Enum` by default.** Its functions are eager, so every step of a chain builds a list. The Elixir guide shows the intermediate list of 100,000 items that `1..100_000 |> Enum.map(...) |> Enum.filter(...)` makes.
- **Use `Stream` when a large or unbounded input should not be built in full.** The Elixir guide covers streams as the lazy option. The same chain with `Stream.map/2` and `Stream.filter/2` ended in `Enum.to_list/1` returned the same result as the eager one (checked: `[3, 9]` for both on `1..4`).

### Control flow

- **Pick in this order:** clauses with patterns and guards, then `case`, then `cond`, then `if`. This order is a rule of this set. The guide only says to consider `cond` when you nest `if` blocks. Credo's `Refactor.Nesting` flags the nesting ([data and pattern matching](04-data-and-pattern-matching.md#control-flow)).
- **Write a one-line `if` with `do:`.** `if some_condition, do: something()`.
- **Never use `unless` with `else`.** Write the positive case first with `if`. Credo flagged it with "Unless conditions should avoid having an `else` block" (checked).
- **End a `cond` with `true ->` for the clause that always matches.** The style guide prefers `true` over `:else`. Credo did not flag `:else ->` (checked), so a reviewer checks this rule.

## Decisions to review

| Decision | Why | Where to change it |
| --- | --- | --- |
| `SinglePipe` and `PipeChainStart` enabled | Both follow rules of the style guide, and the generated config leaves both off. | `.credo.exs` |
| Control flow order: clauses, `case`, `cond`, `if` | The Elixir guide gives no order. | A review comment |
| `Stream` only for large or unbounded input | The guide shows both and states no threshold. | A review comment |

## Checked with

On 2026-12-30, with Elixir 1.20.5 on Erlang/OTP 29.2.1 and Credo 1.7.19, on the scratch project:

- The formatter added the missing parentheses to a pipe, and left every other sample as written.
- The compiler gave the grouping warning and the undefined-variable error.
- Credo's default strict run flagged the piped anonymous function, `def zero()`, `unless` with `else`, and an arity of 9. It did not flag a single pipe, a pipe that starts with a call, or `:else ->`.
- With `SinglePipe` and `PipeChainStart` enabled, Credo flagged the single pipe, the piped anonymous function and the chain that starts with a call.
- `Enum` and `Stream` chains gave the same results.
- Not checked: the layout of a multi-line pipe under the formatter, the cyclomatic complexity and `ABCSize` limits, anonymous functions and captures, default arguments, and recursion.

## Sources

Pages read on 2026-12-30:

- The community [Elixir Style Guide](https://github.com/christopheradams/elixir_style_guide): the parentheses and expressions sections, licensed CC BY 3.0.
- [Code-related anti-patterns](https://elixir.hexdocs.pm/code-anti-patterns.html): long parameter list.
- [Design-related anti-patterns](https://elixir.hexdocs.pm/design-anti-patterns.html): unrelated multi-clause function and alternative return types.
- [Enumerables and streams](https://elixir.hexdocs.pm/enumerable-and-streams.html): `Enum`, eager and lazy, and the pipe operator.
- Credo 1.7.19: the generated `.credo.exs`, and the `explain` text of the checks named above.
