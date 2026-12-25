# Performance & Allocation Guide

`regex_builder` is designed to match `pkg/regex`'s speed in hot loops while keeping ergonomic capture and replacement APIs.

---

## 1. Choose the Right Search Tier

| What you need | Fastest API | Allocation profile (warm linear DFA) |
|---|---|---|
| Yes/no match test | `is_match`, `is_match_bytes`, `is_whole_match`, `is_prefix_match` | **0 heap allocations** |
| Match byte span only | `find_span_at_scratch`, `find_span_bytes_at_scratch` | **0 heap allocations** |
| All match spans | `find_all_spans_into`, `find_all_spans_bytes_into` | **0 heap allocations** (reuses `Scratch` and `Vec<Span>`) |
| Captures (read-only) | `first_match`, `m.text(hay)`, `m.group(1, hay)`, `r.named(m, "k", hay)` | Allocates group span vector; borrows `view str` / `[u8]` with zero string copies |
| Captures (owned) | `m.text_owned(hay)`, `m.group_owned(1, hay)`, `m.named_owned("k", hay)` | Single pass copy per extracted string |

Verified in `src/perf_and_advanced_tests.blood` using `std.perf.heap_allocs()`: warm loops calling `is_match`, `is_match_bytes`, `is_whole_match`, `is_whole_match_bytes`, `is_prefix_match`, `is_prefix_match_bytes`, `find_span_bytes_at_scratch`, `find_all_spans_bytes_into`, and unanchored `whole_match` rejection perform **0 heap allocations**.

---

## 2. Reuse `Scratch` and Output Buffers in Loops

Create one `Scratch` (and `Vec<Span>` if collecting all matches) before the loop and reuse both across every input:

```blood
let scratch = rx.scratch()
let spans = Vec.new<regex_builder.Span>()

for line in lines {
    rx.find_all_spans_into(line, mut scratch, mut spans)
    for sp in spans {
        let token = line[sp.lo..sp.hi]
        // process token with zero heap allocations
    }
}
```

- `find_all_spans_into` and `find_all_spans_bytes_into` clear `out` and reuse its backing capacity.
- Passing a `Scratch` created from a different backend (e.g. a linear `Scratch` to a PCRE `Regex`, or vice versa) is safe: the method falls back to its standard non-scratch path and preserves error semantics on `try_*` calls.

---

## 3. Prefer `compile_whole()` and `compile_prefix()` When Anchoring Is Known

- `pat.compile_whole()?` compiles `\A(?:...)\z` once at compile time, so `whole_match` and `is_whole_match` execute directly on the compiled matcher with zero fallback work.
- Calling `whole_match` on an **unanchored** `Regex` works accurately even for ordered alternations like `a|ab` on `"ab"`:
  - First it checks `first_match_at(hay, 0)` — if the match already spans `[0, hay.len())`, it returns immediately.
  - On the linear backend, it checks `regex.matches_bytes` before doing any fallback: non-matches return `.None` immediately with **0 allocations**, and captureless matches return directly without recompiling.
  - Only an unanchored regex that *does* match the full input via a different branch *and* has capture groups falls back to compiling an exact anchored copy. Using `compile_whole()` eliminates that case completely.

---

## 4. Named Captures & `Regex.named` vs `Match.named`

- `Regex` records `has_names` at compile time. Patterns without named captures never clone a capture-name vector into `Match`.
- For patterns with named captures, `m.named("foo", hay)` works directly on `Match`, and `rx.named(m, "foo", hay)` / `rx.capture_index("foo")` let you resolve capture indices once before a loop and index by integer (`m.group(idx, hay)`) inside the loop:

```blood
let name_idx = rx.capture_index("name") ?? 0
for m in rx.find_all_scratch(input, mut scratch) {
    let val = m.group(name_idx, input)
}
```

---

## 5. Replacement & Splitting Efficiency

- `replace_first`, `replace_all`, and `split` run **span-only** searches using a single reused `Scratch`, avoiding capture vectors and `Match` allocation entirely.
- Only `replace_first_template`, `replace_all_template`, and `replace_all_with` collect captures (since templates and callbacks inspect groups).
- `expand_template_into` appends directly into a caller-supplied `std.bytes.Bytes` buffer so repeated template rendering can reuse one output buffer.

---

## 6. Guarding Against Pathological Backtracking (PCRE)

Patterns using only linear constructs run in guaranteed `O(n)` time and never hit backtracking limits.

When a pattern uses PCRE constructs (lookarounds, backreferences, atomic groups, possessive quantifiers):

- Use **atomic groups** (`p.atomic { ... }`) or **possessive quantifiers** (`QuantMode.Possessive`) where appropriate to prune dead backtracking branches.
- On untrusted input, call the fallible `try_*` APIs (`try_is_match`, `try_find_span`, `try_first_match`, `try_whole_match`, `try_prefix_match`, `try_find_all`) to catch `BuildError.MatchLimitExceeded`, or inspect `scratch.budget_exceeded()` after non-fallible scratch calls so budget exhaustion is never mistaken for an ordinary miss.

---

## 7. Known Upstream Constraints

- Capture-bearing linear raw-byte searches (`first_match_bytes*`, `find_all_bytes`) use upstream `pkg/regex`'s eager raw capture path for correctness on arbitrary non-UTF-8 bytes; use `find_span_bytes_at_scratch` / `find_all_spans_bytes_into` for zero-allocation raw-byte scanning.
