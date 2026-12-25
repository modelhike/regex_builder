# Engines, Precedence, Dialects & Validation

How `regex_builder` chooses between `pkg/regex`'s two engines, handles precedence and escaping, supports POSIX dialects, and surfaces errors.

---

## 1. Dual-Engine Routing (`Engine`)

Blood's `pkg/regex` ships two matchers:

1. **Linear engine (`regex.Matcher`)** — DFA / SIMD prefilters + PikeVM fallback. Guaranteed linear time in input length, no catastrophic backtracking, supports zero-allocation warm span searches and character-class set operations (`&&`, `--`, `~~`).
2. **PCRE engine (`regex.PcreMatcher`)** — Bounded-backtracking matcher supporting PCRE constructs with an internal step budget that prevents runaway execution.

`Options.engine` controls selection:

- **`.Auto` (default):** Compiles on the linear engine unless the pattern requires PCRE semantics (`Pat.requires_pcre()` or `regex.needs_pcre(pattern)`), or the linear engine refuses PCRE-only syntax from a `raw(...)` fragment.
- **`.Linear`:** Forces `regex.Matcher`. Fails with `BuildError.Refused` if the pattern contains syntax the linear engine cannot compile.
- **`.Pcre`:** Forces `regex.PcreMatcher`. Fails with `BuildError.IncompatibleEngine` if combined with linear-only features (character-class set operations or POSIX dialects).

### Which constructs require PCRE?

The following builder methods mark `requires_pcre() == true`:

- Lookarounds: `lookahead`, `neg_lookahead`, `neg_lookahead_lit`, `lookbehind`, `neg_lookbehind`
- Atomic groups: `atomic` (`(?>...)`)
- Possessive quantifiers: any `*_mode(.Possessive, ...)`
- Backreferences: `backref`, `backref_named`
- PCRE anchors / escapes: `start_of_match` (`\G`), `end_of_input_before_newline` (`\Z`), `reset_match_start` (`\K`), `grapheme` (`\X`)

Check `pat.requires_pcre()` before compiling or `rx.is_pcre()` after compiling.

---

## 2. Automatic Escaping & Minimal Precedence Grouping

### Literal escaping

`lit(text)` and `escape_literal(text)` escape every regex metacharacter:
`\ . + * ? ( ) | [ ] { } ^ $`.

### Character-class escaping

`any_of`, `none_of`, `range`, and `ClassBuilder` escape every character-class and set-operator metacharacter used by `pkg/regex`:
`\ ] [ - ^ & ~`.

### Precedence (`Prec`)

Every `Pat` tracks its precedence (`Atom`, `Quantified`, `Seq`, `Alt`):

- Single-scalar literals (e.g., `lit("a")`), character classes, groups, and captures are `.Atom` and quantify directly (`a+`, `[a-z]*`) without extra parentheses.
- Multi-scalar literals (`lit("ab")`) and sequences are `.Seq`, so quantifying them emits `(?:ab)+`.
- Alternations (`a|b`) are `.Alt`, so both concatenation (`(?:a|b)c`) and quantification (`(?:a|b)+`) wrap them automatically.
- Already-quantified atoms (`a+`) are `.Quantified`, so nested quantifiers wrap cleanly (`(?:a+)+`) instead of producing invalid or possessive syntax.
- `raw(pattern)` scans for unescaped top-level `|` outside character classes so alternations in raw fragments are still wrapped safely when composed.

---

## 3. Character-Class Set Operations

`ClassBuilder` supports `pkg/regex`'s linear nested-class set operators (evaluated left-to-right):

- `nested` (`[...]`) / `nested_negated` (`[^...]`)
- `intersect` (`&&[...]`) / `intersect_negated` (`&&[^...]`)
- `subtract` (`--[...]`) / `subtract_negated` (`--[^...]`)
- `symmetric_diff` (`~~[...]`) / `symmetric_diff_negated` (`~~[^...]`)

`Pat` propagates a `has_class_set_ops` flag, and `compile_internal` also scans raw fragments for unescaped `&&[`, `--[`, and `~~[` inside `[...]`. Because PCRE interprets those characters literally inside character classes instead of as set operations, combining class set operations with `Engine.Pcre` or PCRE-only constructs fails explicitly with `BuildError.IncompatibleEngine` rather than silently miscompiling.

---

## 4. Compilation Options & POSIX Dialects

| `Options` field | Default | Applies to | Notes |
|---|---|---|---|
| `engine` | `.Auto` | Both | `.Auto`, `.Linear`, or `.Pcre` |
| `case_insensitive` | `false` | Default dialect & PCRE | Emits `(?i:...)` for linear default dialect; passed via `PcreOptions` for PCRE |
| `multi_line` | `false` | Default dialect & PCRE | Makes `^` / `$` match line boundaries |
| `dot_all` | `false` | Default dialect & PCRE | Makes `.` match `\n` |
| `unicode` | `true` | Linear & default dialect | Set `false` for raw byte (`[u8]`) matching on non-UTF-8 data |
| `ucp` | `false` | Linear | Interprets POSIX bracket classes (e.g., `[[:alpha:]]`) as Unicode properties |
| `word` | `false` | Linear | Wraps the linear pattern in whole-word boundary semantics |
| `crlf` | `false` | PCRE | Enables CRLF-aware line handling in `PcreOptions` |
| `longest` | `false` | Linear | Requests POSIX leftmost-longest match spans |
| `dialect` | `.Default` | Linear | `.Default`, `.PosixEre`, or `.PosixBre` |

### POSIX ERE & BRE Caveats

- POSIX dialects are supported **only on the linear engine**. Combining `.PosixEre` or `.PosixBre` with `Engine.Pcre` or PCRE-only syntax fails with `BuildError.IncompatibleEngine`.
- POSIX grammar does not allow `(?...)` inline flag or non-capturing groups:
  - `compile_whole_with` / `compile_prefix_with` anchor POSIX patterns using native `^($src)$` / `^($src)` (ERE) or `^\($src\)$` / `^\($src\)` (BRE) and automatically strip the synthetic outer anchor group so your capture indices stay 1-based.
  - `case_insensitive`, `multi_line`, and `dot_all` cannot be expressed as inline flags in POSIX syntax and are not applied to POSIX linear compilations.

---

## 5. Deferred Validation & `BuildError`

Builder calls never panic or force `?` at every line inside `{ p => ... }`. Instead, the first invalid operation is recorded on `Pat`, propagated through composition, and reported by `pat.validate()?` or any `compile*` call.

| `BuildError` variant | Cause |
|---|---|
| `Refused { from, to, why }` | Underlying `pkg/regex` compiler rejected the pattern at byte range `[from, to)`. |
| `InvalidRepeat { min, max }` | `repeat_between` / `repeat_between_mode` called with `min > max`. |
| `InvalidRange { lo, hi }` | `range(lo, hi)` called with `lo > hi`. |
| `InvalidScalar { code }` | `range` endpoint is `> 0x10ffff` or a UTF-16 surrogate (`0xd800..=0xdfff`). |
| `EmptyChoice` | `choice`, `choice_of`, or `choice_of_literals` given zero branches. |
| `EmptyClass` | `any_of("")`, `none_of("")`, `char_class`, or `negated_char_class` given zero members. |
| `InvalidGroupName { name }` | Capture or backreference name is empty or not an ASCII identifier (`[A-Za-z_][A-Za-z0-9_]*`). |
| `InvalidBackref { index }` | `backref(0)` (numbered backreferences start at `1`). |
| `InvalidFlags { flags }` | `flags(...)` received empty flags, more than one `-`, or unsupported flag letters (allowed: `i m s u x U R` and one `-`). |
| `InvalidProperty { name }` | `unicode_prop("")` or `not_unicode_prop("")` called with an empty property name. |
| `IncompatibleEngine { why }` | Linear-only features (class set ops or POSIX dialect) combined with PCRE. |
| `MatchLimitExceeded` | PCRE bounded-backtracking step budget exhausted during a `try_*` search. |
