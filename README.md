# regex_builder

A declarative regular-expression builder for Blood, built on top of Blood's first-party `pkg/regex`.

Write readable, composable patterns with scoped trailing closures instead of fragile raw regex strings — with automatic metacharacter escaping, minimal precedence grouping, deferred typed validation, automatic linear/PCRE engine routing, and zero-allocation warm linear search paths.

---

## Why `regex_builder`?

- **Readable Style 1 DSL:** Scoped trailing closures (`build { p => ... }`, `choice { c => ... }`, `char_class { cc => ... }`) keep nested patterns structured one step per line with zero closure heap overhead.
- **Safe composition:** Literals and character classes are auto-escaped; `Pat` tracks precedence (`Atom`, `Quantified`, `Seq`, `Alt`) and only inserts `(?:...)` when needed; `p.add(fragment)` borrows reusable `Pat` values without moves or clones.
- **Automatic engine selection:** Compiles to `pkg/regex`'s linear-time DFA/PikeVM (`Matcher`) by default and routes automatically to bounded PCRE (`PcreMatcher`) only when PCRE constructs (lookarounds, atomic groups, backreferences, possessive quantifiers, `\G`/`\Z`/`\K`/`\X`) are used.
- **Production-ready matching:** Span-only zero-allocation hot loops with reusable `Scratch`, raw `[u8]` byte-slice APIs, fallible PCRE `try_*` budget exhaustion reporting, unified `$1`/`${name}` template replacement, linear character-class set operations (`&&`, `--`, `~~`), and POSIX ERE/BRE dialect support.

---

## Installation

Add the package with Blood:

```sh
blood pkg add github:modelhike/regex_builder@v0.1.0
```

Or declare it directly in `package.blood`:

```blood
Package {
    name: "my_app"
    deps: [
        Dep { name: "regex_builder", source: .Git { url: "https://github.com/modelhike/regex_builder.git", tag: "v0.1.0" } }
    ]
}
```

Then run `blood pkg lock`. `regex_builder` depends only on Blood's first-party `pkg/regex` (locked in `package.lock`).

---

## Quick Start

```blood
let word = regex_builder.build { p =>
    p.capture_named("word") { q =>
        q.one_or_more { r => r.word() }
    }
}

let rx = word.compile()?
let m = rx.first_match("hello world") ?? return assert false

assert m.text("hello world") == "hello"
assert m.named("word", "hello world") == .Some("hello")

// Literal replacement vs. template expansion are intentionally distinct:
assert rx.replace_all("hello world", r"<$0>") == "<$0> <$0>"
assert rx.replace_all_template("hello world", r"<$word>") == "<hello> <world>"
```

Composing reusable fragments, named captures, and negative lookahead:

```blood
let ident = regex_builder.build { p =>
    p.char_class { cc =>
        cc.any_of("_")
        cc.range('a', 'z')
        cc.range('A', 'Z')
    }
    p.zero_or_more { q => q.word() }
}

let tag = regex_builder.build { p =>
    p.lit("#")
    p.capture_named("name") { q => q.add(ident) }
    p.neg_lookahead_lit("//")
}.compile_whole()?
```

---

## Key Capabilities

### Character-Class Set Operations (Linear Engine)

```blood
let consonants = regex_builder.char_class { cc =>
    cc.range('a', 'z')
    cc.intersect_negated { sub => sub.any_of("aeiou") }
}
assert consonants.pattern() == "[a-z&&[^aeiou]]"
```

Supports `nested` / `nested_negated`, `intersect` / `intersect_negated` (`&&`), `subtract` / `subtract_negated` (`--`), and `symmetric_diff` / `symmetric_diff_negated` (`~~`). Combining class set operations with `Engine.Pcre` or PCRE-only syntax fails cleanly with `BuildError.IncompatibleEngine`.

### Zero-Allocation Hot Loops (`Scratch` + Spans)

```blood
let scratch = rx.scratch()
let spans = Vec.new<regex_builder.Span>()
rx.find_all_spans_into("one two", mut scratch, mut spans)
assert spans.len() == 2
assert spans[0] == regex_builder.Span { lo: 0, hi: 3 }
assert spans[1] == regex_builder.Span { lo: 4, hi: 7 }
```

Once warmed, linear `is_match*`, `is_whole_match*`, `is_prefix_match*`, `find_span_bytes_at_scratch`, and `find_all_spans_bytes_into` execute with **0 heap allocations**.

### Raw Byte-Slice Matching (`[u8]`)

Every primary search operation has a `_bytes` form (`is_match_bytes`, `find_span_bytes*`, `find_all_spans_bytes*`, `first_match_bytes*`, `whole_match_bytes`, `prefix_match_bytes`, `find_all_bytes`, `Match.bytes`, `Match.group_bytes`, `Match.named_bytes`). With `Options { unicode: false }`, byte patterns safely scan raw non-UTF-8 buffers.

### Fallible PCRE Budget API

Non-fallible PCRE searches treat budget exhaustion like a miss. Use the `try_*` API or `scratch.budget_exceeded()` to distinguish runaway backtracking explicitly:

```blood
try {
    let hit = rx.try_find_span(input)?
} catch {
    .MatchLimitExceeded => {
        // bounded backtracking stopped a pathological search
    },
    e => fail e,
}
```

### Options & Dialects

```blood
let rx = pattern.compile_with(regex_builder.Options {
    engine: .Auto,           // .Auto | .Linear | .Pcre
    case_insensitive: false,
    multi_line: false,
    dot_all: false,
    unicode: true,           // false for raw non-UTF-8 byte matching
    ucp: false,              // Unicode POSIX classes on linear engine
    word: false,             // whole-word boundaries on linear engine
    crlf: false,             // CRLF line semantics on PCRE engine
    longest: false,          // leftmost-longest spans on linear engine
    dialect: .Default,       // .Default | .PosixEre | .PosixBre
})?
```

### Template Replacement

Unified across both linear and PCRE matches: `expand_template`, `expand_template_into`, `replace_first_template`, and `replace_all_template` support `$$`, `$0`, `$&`, `$1`..`$N`, `${1}`, `$name`, and `${name}` (unmatched optional groups expand to `""`).

---

## Documentation

Detailed guides live under [`docs/`](docs/):

- **[API Reference](docs/api-reference.md)** — Complete public types, methods, signatures, and `BuildError` variants.
- **[Practical Guides & Recipes](docs/guides.md)** — Fragment reuse, negative-lookahead delimiters, prefix tokenizers, class set operations, replacement tiers, raw bytes, and a regex-syntax cheat sheet.
- **[Engines, Precedence, Dialects & Validation](docs/engines-and-dialects.md)** — Auto linear/PCRE routing, escaping and minimal grouping rules, POSIX ERE/BRE caveats, and deferred `BuildError` validation.
- **[Performance & Allocation Guide](docs/performance.md)** — Zero-allocation DFA hot loops, `Scratch` reuse, `compile_whole` vs `whole_match`, capture-name avoidance, and PCRE budget guards.

---

## Project layout

[REPO.md](.repo/REPO.md) maps the package files, examples, documentation, and module responsibilities.

---

## Verification

Run inside the package directory:

```sh
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

`blood-lint.json` suppresses only advisory lints originating inside the read-only locked upstream `pkg/regex` dependency; `regex_builder`'s own sources have zero lint findings.

---

## Contributing and security

See [CONTRIBUTING.md](.github/CONTRIBUTING.md), [SECURITY.md](.github/SECURITY.md), and [CODE_OF_CONDUCT.md](.github/CODE_OF_CONDUCT.md). Third-party attribution is in [CREDITS.md](CREDITS.md).

## License

This package is licensed under the [MIT License](LICENSE).
