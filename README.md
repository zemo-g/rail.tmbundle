# rail.tmbundle

TextMate / Sublime Text grammar for the [Rail programming language](https://github.com/zemo-g/rail).

Rail is a self-hosting programming language. Its compiler is written in Rail, compiles itself to a ~640KB ARM64 binary, and produces byte-identical output (fixed point). Zero C dependencies.

## Syntax highlights

- `--` line comments
- `let ... = ... in` bindings (or newline-delimited)
- Pattern matching with `match ... | ... -> ...`
- Algebraic data types: `type Option = | Some x | None`
- Lambda expressions: `\x -> x + 1`
- Float arithmetic with native unboxed f64
- Function application by juxtaposition (like Haskell)

## Scope

`source.rail`

## File extension

`.rail`

## Derivation

The grammar is derived directly from the Rail compiler's tokenizer and parser (`tools/compile.rail` in the Rail repo). Specifically:

- Keyword list: `tools/compile.rail:15` (`kw_list`)
- Grammar rules: `grammar/rail.ebnf`
- Builtin function names: `tools/compile.rail:835-927` (dispatch tables)

## License

MIT — same as the Rail compiler (which is BSL 1.1 for the compiler but MIT for tooling like this grammar).
