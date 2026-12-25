# API Reference

Complete public API of the `regex_builder` package, matching `blood map --sig`.

All symbols live in `namespace regex_builder`. From another package, qualify free functions and types with `regex_builder.` (for example, `regex_builder.build`, `regex_builder.Options`).

---

## Contents

- [Entrypoints & Helpers](#entrypoints--helpers)
- [Core Types](#core-types)
- [Pat](#pat)
- [Builder](#builder)
- [ChoiceBuilder](#choicebuilder)
- [ClassBuilder](#classbuilder)
- [Regex](#regex)
- [Match](#match)
- [Scratch](#scratch)
- [BuildError](#builderror)

---

## Entrypoints & Helpers

| Function | Signature | Description |
|---|---|---|
| `build` | `pub fn build(body: (mut Builder) -> ()) -> Pat` | Builds a sequence pattern using a scoped trailing-closure `Builder`. |
| `choice` | `pub fn choice(body: (mut ChoiceBuilder) -> ()) -> Pat` | Builds an alternation using a scoped trailing-closure `ChoiceBuilder`. |
| `choice_of` | `pub fn choice_of(pats: [Pat]) -> Pat` | Builds an alternation from existing `Pat` fragments. |
| `choice_of_literals` | `pub fn choice_of_literals(lits: [str]) -> Pat` | Builds an alternation from escaped literal strings. |
| `char_class` | `pub fn char_class(body: (mut ClassBuilder) -> ()) -> Pat` | Builds a positive custom character class `[...]`. |
| `negated_char_class` | `pub fn negated_char_class(body: (mut ClassBuilder) -> ()) -> Pat` | Builds a negated custom character class `[^...]`. |
| `lit` | `pub fn lit(text: str) -> Pat` | Returns an escaped literal pattern fragment. |
| `raw` | `pub fn raw(pattern: str) -> Pat` | Inserts raw regex syntax verbatim (with alternation and class-set metadata detection). |
| `escape_literal` | `pub fn escape_literal(text: str) -> str` | Escapes every regex metacharacter in `text`. |

---

## Core Types

### `Prec`

Precedence of a finished `Pat`, used internally to insert minimal `(?:...)` grouping:

```blood
@derive(Copy, Eq)
pub enum Prec {
    Atom,       // Single unquantified atom; safe to quantify directly
    Quantified, // Already-quantified atom or zero-width assertion; safe in a sequence
    Seq,        // Concatenation or empty fragment; grouped before quantification
    Alt,        // Alternation; grouped inside sequences and quantifiers
}
```

### `QuantMode`

```blood
@derive(Copy, Eq)
pub enum QuantMode {
    Eager,      // Greedy (default): longest match first
    Reluctant,  // Lazy (`?` suffix): shortest match first
    Possessive, // Possessive (`+` suffix): no backtracking; requires PCRE
}
```

### `Engine`

```blood
@derive(Copy, Eq)
pub enum Engine {
    Auto,   // Linear DFA/PikeVM unless pattern requires PCRE-only syntax
    Linear, // Require pkg/regex's linear-time Matcher
    Pcre,   // Require pkg/regex's bounded-backtracking PcreMatcher
}
```

### `Dialect`

```blood
@derive(Copy, Eq)
pub enum Dialect {
    Default,  // Default pkg/regex syntax
    PosixEre, // POSIX.1-2017 Extended Regular Expressions (linear only)
    PosixBre, // POSIX.1-2017 Basic Regular Expressions (linear only)
}
```

### `Options`

```blood
@derive(Copy, Eq)
pub struct Options {
    pub engine: Engine = .Auto,
    pub case_insensitive: bool = false,
    pub multi_line: bool = false,
    pub dot_all: bool = false,
    pub unicode: bool = true,
    pub ucp: bool = false,
    pub word: bool = false,
    pub crlf: bool = false,
    pub longest: bool = false,
    pub dialect: Dialect = .Default,
}
```

### `Span`

Half-open byte range `[lo, hi)` into a haystack:

```blood
@derive(Copy, Eq)
pub struct Span {
    pub lo: u64,
    pub hi: u64,
}
```

---

## `Pat`

Immutable pattern fragment carrying its rendered regex source, precedence, engine metadata, and any deferred construction error.

| Method | Signature | Description |
|---|---|---|
| `as_str` | `pub fn Pat.as_str(p: Pat) -> view str` | Borrows the rendered pattern text. |
| `pattern` | `pub fn Pat.pattern(p: Pat) -> str` | Returns an owned copy of the rendered pattern text. |
| `requires_pcre` | `pub fn Pat.requires_pcre(p: Pat) -> bool` | Whether the fragment uses syntax requiring the PCRE backend. |
| `is_empty` | `pub fn Pat.is_empty(p: Pat) -> bool` | Whether the rendered pattern text is empty. |
| `validate` | `pub fn Pat.validate(p: Pat) fails { BuildError }` | Fails with the first deferred construction error, if any. |
| `whole` | `pub fn Pat.whole(p: Pat) -> Pat` | Returns `\A(?:...)\z`-anchored copy of `p`. |
| `prefix` | `pub fn Pat.prefix(p: Pat) -> Pat` | Returns `\A(?:...)`-anchored copy of `p`. |
| `compile` | `pub fn Pat.compile(p: Pat) -> Regex fails { BuildError }` | Compiles for unanchored leftmost-first search with default `Options`. |
| `compile_with` | `pub fn Pat.compile_with(p: Pat, options: Options) -> Regex fails { BuildError }` | Compiles for unanchored search with custom `Options`. |
| `compile_whole` | `pub fn Pat.compile_whole(p: Pat) -> Regex fails { BuildError }` | Compiles anchored to the complete input (dialect-aware). |
| `compile_whole_with` | `pub fn Pat.compile_whole_with(p: Pat, options: Options) -> Regex fails { BuildError }` | Compiles whole-input anchored with custom `Options`. |
| `compile_prefix` | `pub fn Pat.compile_prefix(p: Pat) -> Regex fails { BuildError }` | Compiles anchored to input start (dialect-aware). |
| `compile_prefix_with` | `pub fn Pat.compile_prefix_with(p: Pat, options: Options) -> Regex fails { BuildError }` | Compiles prefix-anchored with custom `Options`. |

---

## `Builder`

Mutable builder passed to `build { p => ... }` and nested scopes.

### Literals, Composition & Grouping

| Method | Signature | Rendered Syntax |
|---|---|---|
| `lit` | `Builder.lit(mut p: Builder, text: str)` | Escaped literal text |
| `add` | `Builder.add(mut p: Builder, pat: Pat)` | Appends borrowed `Pat` (wraps top-level alternations) |
| `raw` | `Builder.raw(mut p: Builder, pattern: str)` | Raw regex text verbatim |
| `group` | `Builder.group(mut p: Builder, body: (mut Builder) -> ())` | `(?:...)` |
| `atomic` | `Builder.atomic(mut p: Builder, body: (mut Builder) -> ())` | `(?>...)` *(PCRE)* |

### Character Classes & Shorthands

| Method | Signature | Rendered Syntax |
|---|---|---|
| `any` | `Builder.any(mut p: Builder)` | `[\s\S]` (matches any scalar including `\n`) |
| `any_non_newline` | `Builder.any_non_newline(mut p: Builder)` | `.` |
| `whitespace` | `Builder.whitespace(mut p: Builder)` | `\s` |
| `non_whitespace` | `Builder.non_whitespace(mut p: Builder)` | `\S` |
| `horizontal_whitespace` | `Builder.horizontal_whitespace(mut p: Builder)` | `[ \t]` |
| `whitespaces` | `Builder.whitespaces(mut p: Builder)` | `\s*` |
| `whitespaces1` | `Builder.whitespaces1(mut p: Builder)` | `\s+` |
| `digit` | `Builder.digit(mut p: Builder)` | `\d` |
| `non_digit` | `Builder.non_digit(mut p: Builder)` | `\D` |
| `word` | `Builder.word(mut p: Builder)` | `\w` |
| `non_word` | `Builder.non_word(mut p: Builder)` | `\W` |
| `hex_digit` | `Builder.hex_digit(mut p: Builder)` | `[0-9A-Fa-f]` |
| `newline` | `Builder.newline(mut p: Builder)` | `(?:\r\n\|[\n\r])` |
| `grapheme` | `Builder.grapheme(mut p: Builder)` | `\X` *(PCRE)* |
| `unicode_prop` | `Builder.unicode_prop(mut p: Builder, prop: str)` | `\p{prop}` |
| `not_unicode_prop` | `Builder.not_unicode_prop(mut p: Builder, prop: str)` | `\P{prop}` |
| `any_of` | `Builder.any_of(mut p: Builder, chars: str)` | `[escaped...]` |
| `none_of` | `Builder.none_of(mut p: Builder, chars: str)` | `[^escaped...]` |
| `range` | `Builder.range(mut p: Builder, lo: u32, hi: u32)` | `[lo-hi]` |
| `char_class` | `Builder.char_class(mut p: Builder, body: (mut ClassBuilder) -> ())` | `[...]` |
| `negated_char_class` | `Builder.negated_char_class(mut p: Builder, body: (mut ClassBuilder) -> ())` | `[^...]` |

### Quantifiers

| Method | Signature | Rendered Syntax |
|---|---|---|
| `optional` | `Builder.optional(mut p: Builder, body: (mut Builder) -> ())` | `X?` |
| `optional_mode` | `Builder.optional_mode(mut p: Builder, mode: QuantMode, body: (mut Builder) -> ())` | `X?` / `X??` / `X?+` |
| `optional_lit` | `Builder.optional_lit(mut p: Builder, text: str)` | Escaped literal + `?` |
| `optional_pat` | `Builder.optional_pat(mut p: Builder, pat: Pat)` | `pat?` |
| `zero_or_more` | `Builder.zero_or_more(mut p: Builder, body: (mut Builder) -> ())` | `X*` |
| `zero_or_more_mode` | `Builder.zero_or_more_mode(mut p: Builder, mode: QuantMode, body: (mut Builder) -> ())` | `X*` / `X*?` / `X*+` |
| `zero_or_more_reluctant` | `Builder.zero_or_more_reluctant(mut p: Builder, body: (mut Builder) -> ())` | `X*?` |
| `zero_or_more_pat` | `Builder.zero_or_more_pat(mut p: Builder, pat: Pat)` | `pat*` |
| `one_or_more` | `Builder.one_or_more(mut p: Builder, body: (mut Builder) -> ())` | `X+` |
| `one_or_more_mode` | `Builder.one_or_more_mode(mut p: Builder, mode: QuantMode, body: (mut Builder) -> ())` | `X+` / `X+?` / `X++` |
| `one_or_more_reluctant` | `Builder.one_or_more_reluctant(mut p: Builder, body: (mut Builder) -> ())` | `X+?` |
| `one_or_more_pat` | `Builder.one_or_more_pat(mut p: Builder, pat: Pat)` | `pat+` |
| `repeat_exact` | `Builder.repeat_exact(mut p: Builder, count: u64, body: (mut Builder) -> ())` | `X{count}` |
| `repeat_at_least` | `Builder.repeat_at_least(mut p: Builder, min: u64, body: (mut Builder) -> ())` | `X{min,}` |
| `repeat_at_least_mode` | `Builder.repeat_at_least_mode(mut p: Builder, min: u64, mode: QuantMode, body: (mut Builder) -> ())` | `X{min,}` / `?` / `+` |
| `repeat_between` | `Builder.repeat_between(mut p: Builder, min: u64, max: u64, body: (mut Builder) -> ())` | `X{min,max}` |
| `repeat_between_mode` | `Builder.repeat_between_mode(mut p: Builder, min: u64, max: u64, mode: QuantMode, body: (mut Builder) -> ())` | `X{min,max}` / `?` / `+` |

### Alternation & Captures

| Method | Signature | Rendered Syntax |
|---|---|---|
| `choice` | `Builder.choice(mut p: Builder, body: (mut ChoiceBuilder) -> ())` | `a\|b\|...` |
| `choice_of` | `Builder.choice_of(mut p: Builder, pats: [Pat])` | `p0\|p1\|...` |
| `choice_of_literals` | `Builder.choice_of_literals(mut p: Builder, lits: [str])` | `esc0\|esc1\|...` |
| `capture` | `Builder.capture(mut p: Builder, body: (mut Builder) -> ())` | `(...)` |
| `capture_pat` | `Builder.capture_pat(mut p: Builder, pat: Pat)` | `(pat)` |
| `capture_named` | `Builder.capture_named(mut p: Builder, name: str, body: (mut Builder) -> ())` | `(?P<name>...)` |
| `capture_named_pat` | `Builder.capture_named_pat(mut p: Builder, name: str, pat: Pat)` | `(?P<name>pat)` |

### Lookarounds, Anchors, Backreferences & Scoped Flags

| Method | Signature | Rendered Syntax |
|---|---|---|
| `lookahead` | `Builder.lookahead(mut p: Builder, body: (mut Builder) -> ())` | `(?=...)` *(PCRE)* |
| `neg_lookahead` | `Builder.neg_lookahead(mut p: Builder, body: (mut Builder) -> ())` | `(?!...)` *(PCRE)* |
| `neg_lookahead_lit` | `Builder.neg_lookahead_lit(mut p: Builder, text: str)` | `(?!escaped)` *(PCRE)* |
| `lookbehind` | `Builder.lookbehind(mut p: Builder, body: (mut Builder) -> ())` | `(?<=...)` *(PCRE)* |
| `neg_lookbehind` | `Builder.neg_lookbehind(mut p: Builder, body: (mut Builder) -> ())` | `(?<!...)` *(PCRE)* |
| `start_of_input` | `Builder.start_of_input(mut p: Builder)` | `\A` |
| `end_of_input` | `Builder.end_of_input(mut p: Builder)` | `\z` |
| `start_of_line` | `Builder.start_of_line(mut p: Builder)` | `^` |
| `end_of_line` | `Builder.end_of_line(mut p: Builder)` | `$` |
| `word_boundary` | `Builder.word_boundary(mut p: Builder)` | `\b` |
| `non_word_boundary` | `Builder.non_word_boundary(mut p: Builder)` | `\B` |
| `start_of_match` | `Builder.start_of_match(mut p: Builder)` | `\G` *(PCRE)* |
| `end_of_input_before_newline` | `Builder.end_of_input_before_newline(mut p: Builder)` | `\Z` *(PCRE)* |
| `reset_match_start` | `Builder.reset_match_start(mut p: Builder)` | `\K` *(PCRE)* |
| `backref` | `Builder.backref(mut p: Builder, index: u64)` | `\index` *(PCRE)* |
| `backref_named` | `Builder.backref_named(mut p: Builder, name: str)` | `(?P=name)` *(PCRE)* |
| `case_insensitive` | `Builder.case_insensitive(mut p: Builder, body: (mut Builder) -> ())` | `(?i:...)` |
| `case_sensitive` | `Builder.case_sensitive(mut p: Builder, body: (mut Builder) -> ())` | `(?-i:...)` |
| `dot_all` | `Builder.dot_all(mut p: Builder, body: (mut Builder) -> ())` | `(?s:...)` |
| `multiline` | `Builder.multiline(mut p: Builder, body: (mut Builder) -> ())` | `(?m:...)` |
| `flags` | `Builder.flags(mut p: Builder, flags: str, body: (mut Builder) -> ())` | `(?flags:...)` |

---

## `ChoiceBuilder`

Mutable builder passed to `choice { c => ... }` and `p.choice { c => ... }`.

| Method | Signature | Description |
|---|---|---|
| `alt` | `ChoiceBuilder.alt(mut c: ChoiceBuilder, body: (mut Builder) -> ())` | Adds a branch built by `body`. |
| `lit` | `ChoiceBuilder.lit(mut c: ChoiceBuilder, text: str)` | Adds an escaped literal branch. |
| `add` | `ChoiceBuilder.add(mut c: ChoiceBuilder, pat: Pat)` | Adds an existing `Pat` branch. |

---

## `ClassBuilder`

Mutable builder passed to `char_class { cc => ... }`, `negated_char_class { cc => ... }`, and nested class scopes.

| Method | Signature | Rendered Syntax |
|---|---|---|
| `any_of` | `ClassBuilder.any_of(mut cc: ClassBuilder, chars: str)` | Escaped class characters |
| `range` | `ClassBuilder.range(mut cc: ClassBuilder, lo: u32, hi: u32)` | `lo-hi` |
| `whitespace` | `ClassBuilder.whitespace(mut cc: ClassBuilder)` | `\s` |
| `non_whitespace` | `ClassBuilder.non_whitespace(mut cc: ClassBuilder)` | `\S` |
| `digit` | `ClassBuilder.digit(mut cc: ClassBuilder)` | `\d` |
| `non_digit` | `ClassBuilder.non_digit(mut cc: ClassBuilder)` | `\D` |
| `word` | `ClassBuilder.word(mut cc: ClassBuilder)` | `\w` |
| `non_word` | `ClassBuilder.non_word(mut cc: ClassBuilder)` | `\W` |
| `unicode_prop` | `ClassBuilder.unicode_prop(mut cc: ClassBuilder, prop: str)` | `\p{prop}` |
| `not_unicode_prop` | `ClassBuilder.not_unicode_prop(mut cc: ClassBuilder, prop: str)` | `\P{prop}` |
| `nested` | `ClassBuilder.nested(mut cc: ClassBuilder, body: (mut ClassBuilder) -> ())` | `[...]` *(linear)* |
| `nested_negated` | `ClassBuilder.nested_negated(mut cc: ClassBuilder, body: (mut ClassBuilder) -> ())` | `[^...]` *(linear)* |
| `intersect` | `ClassBuilder.intersect(mut cc: ClassBuilder, body: (mut ClassBuilder) -> ())` | `&&[...]` *(linear)* |
| `intersect_negated` | `ClassBuilder.intersect_negated(mut cc: ClassBuilder, body: (mut ClassBuilder) -> ())` | `&&[^...]` *(linear)* |
| `subtract` | `ClassBuilder.subtract(mut cc: ClassBuilder, body: (mut ClassBuilder) -> ())` | `--[...]` *(linear)* |
| `subtract_negated` | `ClassBuilder.subtract_negated(mut cc: ClassBuilder, body: (mut ClassBuilder) -> ())` | `--[^...]` *(linear)* |
| `symmetric_diff` | `ClassBuilder.symmetric_diff(mut cc: ClassBuilder, body: (mut ClassBuilder) -> ())` | `~~[...]` *(linear)* |
| `symmetric_diff_negated` | `ClassBuilder.symmetric_diff_negated(mut cc: ClassBuilder, body: (mut ClassBuilder) -> ())` | `~~[^...]` *(linear)* |

---

## `Regex`

Compiled regular expression wrapping either `regex.Matcher` (linear) or `regex.PcreMatcher` (bounded PCRE).

### Inspection & Scratch

| Method | Signature |
|---|---|
| `pattern` | `pub fn Regex.pattern(r: Regex) -> view str` |
| `is_pcre` | `pub fn Regex.is_pcre(r: Regex) -> bool` |
| `capture_names` | `pub fn Regex.capture_names(r: Regex) -> [str]` |
| `capture_index` | `pub fn Regex.capture_index(r: Regex, name: str) -> Option<u64>` |
| `scratch` | `pub fn Regex.scratch(r: Regex) -> Scratch` |

### Boolean Predicates (Fast Paths)

| Method | Signature |
|---|---|
| `is_match` | `pub fn Regex.is_match(r: Regex, hay: str) -> bool` |
| `is_match_scratch` | `pub fn Regex.is_match_scratch(r: Regex, hay: str, mut scratch: Scratch) -> bool` |
| `is_match_bytes` | `pub fn Regex.is_match_bytes(r: Regex, bytes: [u8]) -> bool` |
| `is_match_bytes_scratch` | `pub fn Regex.is_match_bytes_scratch(r: Regex, bytes: [u8], mut scratch: Scratch) -> bool` |
| `is_whole_match` | `pub fn Regex.is_whole_match(r: Regex, hay: str) -> bool` |
| `is_whole_match_bytes` | `pub fn Regex.is_whole_match_bytes(r: Regex, bytes: [u8]) -> bool` |
| `is_prefix_match` | `pub fn Regex.is_prefix_match(r: Regex, hay: str) -> bool` |
| `is_prefix_match_bytes` | `pub fn Regex.is_prefix_match_bytes(r: Regex, bytes: [u8]) -> bool` |

### Span-Only Searches (Zero-Alloc Warm Linear Paths)

| Method | Signature |
|---|---|
| `find_span` | `pub fn Regex.find_span(r: Regex, hay: str) -> Option<Span>` |
| `find_span_at` | `pub fn Regex.find_span_at(r: Regex, hay: str, from: u64) -> Option<Span>` |
| `find_span_at_scratch` | `pub fn Regex.find_span_at_scratch(r: Regex, hay: str, from: u64, mut scratch: Scratch) -> Option<Span>` |
| `find_span_bytes` | `pub fn Regex.find_span_bytes(r: Regex, bytes: [u8]) -> Option<Span>` |
| `find_span_bytes_at` | `pub fn Regex.find_span_bytes_at(r: Regex, bytes: [u8], from: u64) -> Option<Span>` |
| `find_span_bytes_at_scratch` | `pub fn Regex.find_span_bytes_at_scratch(r: Regex, bytes: [u8], from: u64, mut scratch: Scratch) -> Option<Span>` |
| `find_all_spans` | `pub fn Regex.find_all_spans(r: Regex, hay: str) -> Vec<Span>` |
| `find_all_spans_bytes` | `pub fn Regex.find_all_spans_bytes(r: Regex, bytes: [u8]) -> Vec<Span>` |
| `find_all_spans_into` | `pub fn Regex.find_all_spans_into(r: Regex, hay: str, mut scratch: Scratch, mut out: Vec<Span>)` |
| `find_all_spans_bytes_into` | `pub fn Regex.find_all_spans_bytes_into(r: Regex, bytes: [u8], mut scratch: Scratch, mut out: Vec<Span>)` |

### Capture-Bearing Searches (`Match`)

| Method | Signature |
|---|---|
| `first_match` | `pub fn Regex.first_match(r: Regex, hay: str) -> Option<Match>` |
| `first_match_at` | `pub fn Regex.first_match_at(r: Regex, hay: str, from: u64) -> Option<Match>` |
| `first_match_at_scratch` | `pub fn Regex.first_match_at_scratch(r: Regex, hay: str, from: u64, mut scratch: Scratch) -> Option<Match>` |
| `first_match_bytes` | `pub fn Regex.first_match_bytes(r: Regex, bytes: [u8]) -> Option<Match>` |
| `first_match_bytes_at` | `pub fn Regex.first_match_bytes_at(r: Regex, bytes: [u8], from: u64) -> Option<Match>` |
| `first_match_bytes_at_scratch` | `pub fn Regex.first_match_bytes_at_scratch(r: Regex, bytes: [u8], from: u64, mut scratch: Scratch) -> Option<Match>` |
| `whole_match` | `pub fn Regex.whole_match(r: Regex, hay: str) -> Option<Match>` |
| `whole_match_bytes` | `pub fn Regex.whole_match_bytes(r: Regex, bytes: [u8]) -> Option<Match>` |
| `prefix_match` | `pub fn Regex.prefix_match(r: Regex, hay: str) -> Option<Match>` |
| `prefix_match_bytes` | `pub fn Regex.prefix_match_bytes(r: Regex, bytes: [u8]) -> Option<Match>` |
| `find_all` | `pub fn Regex.find_all(r: Regex, hay: str) -> Vec<Match>` |
| `find_all_scratch` | `pub fn Regex.find_all_scratch(r: Regex, hay: str, mut scratch: Scratch) -> Vec<Match>` |
| `find_all_bytes` | `pub fn Regex.find_all_bytes(r: Regex, bytes: [u8]) -> Vec<Match>` |
| `named_span` | `pub fn Regex.named_span(r: Regex, m: Match, name: str) -> Option<Span>` |
| `named` | `pub fn Regex.named(r: Regex, m: Match, name: str, hay: str) -> Option<view str> from { hay }` |
| `named_bytes` | `pub fn Regex.named_bytes(r: Regex, m: Match, name: str, hay: [u8]) -> Option<[u8]> from { hay }` |

### Fallible PCRE Budget-Aware Searches

Fail with `BuildError.MatchLimitExceeded` when bounded PCRE backtracking exhausts its step budget:

| Method | Signature |
|---|---|
| `try_is_match` | `pub fn Regex.try_is_match(r: Regex, hay: str) -> bool fails { BuildError }` |
| `try_is_match_bytes` | `pub fn Regex.try_is_match_bytes(r: Regex, bytes: [u8]) -> bool fails { BuildError }` |
| `try_find_span` | `pub fn Regex.try_find_span(r: Regex, hay: str) -> Option<Span> fails { BuildError }` |
| `try_find_span_at` | `pub fn Regex.try_find_span_at(r: Regex, hay: str, from: u64) -> Option<Span> fails { BuildError }` |
| `try_find_span_bytes_at_scratch` | `pub fn Regex.try_find_span_bytes_at_scratch(r: Regex, bytes: [u8], from: u64, mut scratch: Scratch) -> Option<Span> fails { BuildError }` |
| `try_first_match` | `pub fn Regex.try_first_match(r: Regex, hay: str) -> Option<Match> fails { BuildError }` |
| `try_first_match_at` | `pub fn Regex.try_first_match_at(r: Regex, hay: str, from: u64) -> Option<Match> fails { BuildError }` |
| `try_first_match_at_scratch` | `pub fn Regex.try_first_match_at_scratch(r: Regex, hay: str, from: u64, mut scratch: Scratch) -> Option<Match> fails { BuildError }` |
| `try_whole_match` | `pub fn Regex.try_whole_match(r: Regex, hay: str) -> Option<Match> fails { BuildError }` |
| `try_prefix_match` | `pub fn Regex.try_prefix_match(r: Regex, hay: str) -> Option<Match> fails { BuildError }` |
| `try_find_all` | `pub fn Regex.try_find_all(r: Regex, hay: str) -> Vec<Match> fails { BuildError }` |

### Replacement, Template Expansion & Splitting

| Method | Signature |
|---|---|
| `replace_first` | `pub fn Regex.replace_first(r: Regex, hay: str, replacement: str) -> str` |
| `replace_all` | `pub fn Regex.replace_all(r: Regex, hay: str, replacement: str) -> str` |
| `replace_all_with` | `pub fn Regex.replace_all_with(r: Regex, hay: str, f: (Match, str) -> str) -> str` |
| `expand_template` | `pub fn Regex.expand_template(r: Regex, template: str, hay: str, m: Match) -> str` |
| `expand_template_into` | `pub fn Regex.expand_template_into(r: Regex, template: str, hay: str, m: Match, mut out: std.bytes.Bytes)` |
| `replace_first_template` | `pub fn Regex.replace_first_template(r: Regex, hay: str, template: str) -> str` |
| `replace_all_template` | `pub fn Regex.replace_all_template(r: Regex, hay: str, template: str) -> str` |
| `split` | `pub fn Regex.split(r: Regex, hay: str) -> Vec<str>` |

---

## `Match`

Normalized match result across linear and PCRE engines. Group `0` is always the full match; capture groups are 1-indexed.

| Method | Signature | Description |
|---|---|---|
| `span` | `pub fn Match.span(m: Match) -> Span` | Full match span (group `0`). |
| `text` | `pub fn Match.text(m: Match, hay: str) -> view str from { hay }` | Zero-copy borrowed slice of the full match. |
| `text_owned` | `pub fn Match.text_owned(m: Match, hay: str) -> str` | Owned copy of the full match. |
| `bytes` | `pub fn Match.bytes(m: Match, hay: [u8]) -> [u8] from { hay }` | Zero-copy borrowed byte slice of the full match. |
| `group_count` | `pub fn Match.group_count(m: Match) -> u64` | Total groups including group `0`. |
| `group_span` | `pub fn Match.group_span(m: Match, idx: u64) -> Option<Span>` | Span of group `idx`, or `.None` if out of range / unmatched. |
| `group` | `pub fn Match.group(m: Match, idx: u64, hay: str) -> Option<view str> from { hay }` | Zero-copy borrowed slice of group `idx`. |
| `group_owned` | `pub fn Match.group_owned(m: Match, idx: u64, hay: str) -> Option<str>` | Owned copy of group `idx`. |
| `group_bytes` | `pub fn Match.group_bytes(m: Match, idx: u64, hay: [u8]) -> Option<[u8]> from { hay }` | Zero-copy borrowed byte slice of group `idx`. |
| `named_span` | `pub fn Match.named_span(m: Match, name: str) -> Option<Span>` | Span of the first group named `name`. |
| `named` | `pub fn Match.named(m: Match, name: str, hay: str) -> Option<view str> from { hay }` | Zero-copy borrowed slice of the named group. |
| `named_owned` | `pub fn Match.named_owned(m: Match, name: str, hay: str) -> Option<str>` | Owned copy of the named group. |
| `named_bytes` | `pub fn Match.named_bytes(m: Match, name: str, hay: [u8]) -> Option<[u8]> from { hay }` | Zero-copy borrowed byte slice of the named group. |

---

## `Scratch`

Reusable per-thread / per-loop engine workspace created by `Regex.scratch()`.

| Method | Signature | Description |
|---|---|---|
| `budget_exceeded` | `pub fn Scratch.budget_exceeded(s: Scratch) -> bool` | Returns `true` if the most recent non-fallible PCRE scratch operation stopped due to step-budget exhaustion. Always `false` for linear scratch. |

---

## `BuildError`

```blood
@derive(Eq)
pub enum BuildError {
    Refused { from: u64, to: u64, why: str },
    InvalidRepeat { min: u64, max: u64 },
    InvalidRange { lo: u32, hi: u32 },
    InvalidScalar { code: u32 },
    EmptyChoice,
    EmptyClass,
    InvalidGroupName { name: str },
    InvalidBackref { index: u64 },
    InvalidFlags { flags: str },
    InvalidProperty { name: str },
    IncompatibleEngine { why: str },
    MatchLimitExceeded,
}
```
