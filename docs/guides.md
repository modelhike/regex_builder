# Practical Guides & Recipes

Common patterns, idioms, and practical regex-syntax mapping for `regex_builder`.

For a complete, tested suite of 25 real-world DSL parser regexes, see [`examples/modelhike_catalog_tests.blood`](../examples/modelhike_catalog_tests.blood).

---

## 1. Composing Reusable Fragments

Because Blood function parameters borrow by default, `p.add(fragment)` borrows `Pat` without moving or cloning it. You can build small named fragments once and reuse them everywhere:

```blood
let variable = regex_builder.build { p =>
    p.char_class { cc =>
        cc.any_of("_")
        cc.range('A', 'Z')
        cc.range('a', 'z')
    }
    p.zero_or_more { q =>
        q.char_class { cc =>
            cc.any_of("_-")
            cc.range('A', 'Z')
            cc.range('a', 'z')
            cc.range('0', '9')
        }
    }
}

let tag = regex_builder.build { p =>
    p.whitespaces()
    p.lit("#")
    p.capture_named("name") { q => q.add(variable) }
    p.optional { q =>
        q.whitespaces()
        q.lit("(")
        q.whitespaces()
        q.capture_named("args") { r =>
            r.one_or_more_reluctant { s => s.any() }
        }
        q.whitespaces()
        q.lit(")")
    }
}.compile_whole()?
```

Notice that `p.lit("(")` and `p.lit(")")` are escaped automatically, and precedence tracking ensures `(?:...)` is emitted only where required.

---

## 2. Matching Until a Delimiter (Negative Lookahead)

To consume text up to a multi-character delimiter such as `//` (line comment) without consuming the delimiter:

```blood
let until_comment = regex_builder.build { p =>
    p.capture_named("body") { q =>
        q.one_or_more { r =>
            r.neg_lookahead_lit("//")
            r.any()
        }
    }
}.compile_prefix()?

let line = "alpha = 42 // trailing comment"
let m = until_comment.prefix_match(line) ?? return
let body = m.named("body", line) // .Some("alpha = 42 ")
```

`neg_lookahead_lit("//")` sets `requires_pcre()`, so `compile_prefix()` routes to the bounded PCRE backend automatically.

---

## 3. Prefix Tokenization

Use `compile_prefix()` and `prefix_match` (or `first_match_at` with an advancing byte offset) for lexer/tokenizer loops:

```blood
let word_run = regex_builder.build { p =>
    p.one_or_more { q =>
        q.negated_char_class { cc =>
            cc.any_of("()[]\"'")
            cc.whitespace()
        }
    }
}.compile_prefix()?

let m = word_run.prefix_match("hello(world)")
// m.text("hello(world)") == "hello"
```

---

## 4. Character-Class Set Operations

Linear patterns support left-associative class set operations:

```blood
// Lowercase ASCII consonants: [a-z&&[^aeiou]]
let consonant = regex_builder.char_class { cc =>
    cc.range('a', 'z')
    cc.intersect_negated { sub => sub.any_of("aeiou") }
}

// ASCII letters minus vowels: [A-Za-z--[AEIOUaeiou]]
let letter_no_vowel = regex_builder.char_class { cc =>
    cc.range('A', 'Z')
    cc.range('a', 'z')
    cc.subtract { sub => sub.any_of("AEIOUaeiou") }
}

// Symmetric difference: [a-d~~[c-f]] matches a, b, e, f
let sym = regex_builder.char_class { cc =>
    cc.range('a', 'd')
    cc.symmetric_diff { sub => sub.range('c', 'f') }
}
```

Set operations are supported only by the linear engine. Combining them with PCRE-only syntax or `Options { engine: .Pcre }` fails cleanly with `BuildError.IncompatibleEngine`.

---

## 5. Literal vs. Template vs. Dynamic Replacement

Three replacement tiers keep literal text safe from accidental `$` expansion:

```blood
let rx = regex_builder.build { p =>
    p.capture_named("key") { q => q.one_or_more { r => r.word() } }
    p.lit("=")
    p.capture_named("val") { q => q.one_or_more { r => r.digit() } }
}.compile()?

// 1. Literal replacement: `$key` is inserted verbatim
let literal = rx.replace_all("a=1 b=2", r"$key")
// "$key $key"

// 2. Template replacement: expands $0, $&, $1, ${1}, $name, ${name}, $$
let templated = rx.replace_all_template("a=1 b=2", r"${key}:$val")
// "a:1 b:2"

// 3. Dynamic callback replacement
let dynamic = rx.replace_all_with("a=1 b=2") { m, hay =>
    let k = m.named("key", hay) ?? ""
    "[$k]"
}
// "[a] [b]"
```

Template expansion rules (identical across linear and PCRE backends):

- `$$` produces a literal `$`.
- `$0` and `$&` expand to the full match.
- `$1`, `$10`, `${1}` expand numbered captures (unbraced digits are parsed greedily).
- `$name` and `${name}` expand named captures.
- Missing, unknown, or unmatched optional groups expand to `""`.
- A bare `$` before anything else stays literal.

---

## 6. Searching Raw Bytes (`[u8]`)

Set `Options { unicode: false }` to search arbitrary non-UTF-8 byte buffers:

```blood
let marker = regex_builder.build { p =>
    p.capture { q => q.lit("HDR") }
}.compile_with(regex_builder.Options { unicode: false })?

let buf: [u8] = b"\xff\x00HDR\xfeHDR"
let spans = marker.find_all_spans_bytes(buf)
// [Span { lo: 2, hi: 5 }, Span { lo: 6, hi: 9 }]

if marker.first_match_bytes(buf) is .Some(m) {
    let slice = m.group_bytes(1, buf) // .Some(b"HDR")
}
```

---

## 7. Regex Syntax to `regex_builder` Cheat Sheet

The builder renders standard regular-expression syntax while making composition, escaping, grouping, captures, and engine requirements explicit.

| Standard regex syntax | Idiomatic `regex_builder` call |
|---|---|
| `"literal"` | `p.lit("literal")` — escapes regex metacharacters automatically |
| `.` | `p.any_non_newline()` — any scalar except `\n` |
| `[\s\S]` | `p.any()` — any scalar including `\n` |
| `\s` / `\s*` | `p.whitespace()` / `p.whitespaces()` |
| `\s+` | `p.whitespaces1()` |
| `\w` / `\w+` | `p.word()` / `p.one_or_more { q => q.word() }` |
| `x+` | `p.one_or_more { q => q.lit("x") }` or `p.one_or_more_pat(fragment)` |
| `x+?` | `p.one_or_more_reluctant { q => q.lit("x") }` |
| `x*` / `x*?` | `p.zero_or_more { q => q.lit("x") }` / `p.zero_or_more_reluctant { q => q.lit("x") }` |
| `x?` | `p.optional { q => q.lit("x") }` or `p.optional_lit("x")` |
| `x{2}` | `p.repeat_exact(2) { q => q.lit("x") }` |
| `x{2,}` | `p.repeat_at_least(2) { q => q.lit("x") }` |
| `x{2,4}` | `p.repeat_between(2, 4) { q => q.lit("x") }` |
| `a\|b` | `p.choice { c => c.lit("a"); c.lit("b") }` or `regex_builder.choice_of_literals(["a", "b"].to_vec())` |
| `[a-z]` | `p.range('a', 'z')` or `p.char_class { cc => cc.range('a', 'z') }` |
| `[^a-z]` | `p.negated_char_class { cc => cc.range('a', 'z') }` |
| `[abc_-]` | `p.any_of("abc_-")` or `cc.any_of("abc_-")` inside `char_class` |
| `[^abc]` | `p.none_of("abc")` |
| `[a-z&&[^aeiou]]` | `regex_builder.char_class { cc => cc.range('a', 'z'); cc.intersect_negated { sub => sub.any_of("aeiou") } }` *(linear engine)* |
| `[a-z--[aeiou]]` | `cc.subtract { sub => sub.any_of("aeiou") }` *(linear engine)* |
| `[a-d~~[c-f]]` | `cc.symmetric_diff { sub => sub.range('c', 'f') }` *(linear engine)* |
| `(...)` | `p.capture { q => ... }` or `p.capture_pat(fragment)` |
| `(?<name>...)` | `p.capture_named("name") { q => ... }` or `p.capture_named_pat("name", fragment)` |
| `(?:...)` | `p.group { q => ... }` |
| `(?>...)` | `p.atomic { q => ... }` *(PCRE)* |
| `(?=...)` | `p.lookahead { q => ... }` *(PCRE)* |
| `(?!...)` | `p.neg_lookahead { q => ... }` or `p.neg_lookahead_lit("//")` for a literal *(PCRE)* |
| `(?<=...)` / `(?<!...)` | `p.lookbehind { q => ... }` / `p.neg_lookbehind { q => ... }` *(PCRE)* |
| `\A...\z` | `p.start_of_input()` before the pattern and `p.end_of_input()` after it, or compile with `pattern.compile_whole()?` |
| `\A...` prefix | `p.start_of_input()` or compile with `pattern.compile_prefix()?` |
| `^` / `$` | `p.start_of_line()` / `p.end_of_line()` |
| `\b` / `\B` | `p.word_boundary()` / `p.non_word_boundary()` |
| `\G`, `\Z`, `\K` | `p.start_of_match()`, `p.end_of_input_before_newline()`, `p.reset_match_start()` *(PCRE)* |
| `\1` / named backreference | `p.backref(1)` / `p.backref_named("name")` *(PCRE)* |
| unanchored search | `pattern.compile()?`, then `rx.find_span(hay)`, `rx.first_match(hay)`, or `rx.find_all(hay)` |
| whole-input match | `pattern.compile_whole()?`, `rx.is_whole_match(hay)`, or `rx.whole_match(hay)` |
| prefix match | `pattern.compile_prefix()?`, `rx.is_prefix_match(hay)`, or `rx.prefix_match(hay)` |
| all matches | `rx.find_all(hay)` for captures or allocation-light `rx.find_all_spans(hay)` |

Capture extraction borrows from the haystack instead of copying or transforming inside the pattern. Use `m.group(1, hay)` for numbered captures and `m.named("name", hay)` for named captures; use `group_owned` or `named_owned` only when an owned `str` is required.
