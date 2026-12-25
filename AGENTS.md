# regex_builder agent notes

Package-local working notes for agents. Keep this file current when package structure, commands, public API guarantees, or test workflows change.

## Scope

`regex_builder` is a reusable declarative regular-expression builder for Blood, layered only on Blood's first-party `pkg/regex`. It is deliberately independent of ModelHike: do not add dependencies on `modelhike`, `modelhike_blueprints`, or `modelhike_cli`.

## Commands

Run normal Blood commands from this package directory:

```sh
# inner loop
blood test
blood test src/builder_tests.blood
blood test -k '<test-name-substring>' src/perf_and_advanced_tests.blood

# finish gate
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

When this checkout is a member of the ModelHike monorepo workspace, run workspace commands through `../../scripts/workspace` (for example `../../scripts/workspace test regex_builder`) so sibling dependencies resolve locally during development.

## Source map

| Path | Responsibility |
|---|---|
| `src/types.blood` | `Pat`, precedence, quantifier modes, engines, dialects, options, spans, and `BuildError` |
| `src/escape.blood` | Literal/class escaping, precedence helpers, and deferred validation helpers |
| `src/builder.blood` | Scoped trailing-closure builders for sequences, alternation, and character classes |
| `src/compile.blood` | Compilation, engine routing, matching, capture, replacement, split, byte-slice, and scratch APIs |
| `src/builder_tests.blood` | Core construction, rendering, validation, and matching tests |
| `src/perf_and_advanced_tests.blood` | Zero-allocation, PCRE-budget, byte-slice, template, documentation, and README tests |
| `examples/modelhike_catalog_tests.blood` | Real-world ModelHike regex catalog regression tests |
| `docs/` | API reference, recipes, engine/dialect semantics, and performance guidance |
| `.repo/REPO.md` | Package file tree, examples, documentation, and module responsibilities |

## Behavioral invariants

- **Automatic escaping is mandatory.** Literal and character-class input must escape regex metacharacters; only explicit `raw(...)` fragments pass regex syntax through.
- **Minimal precedence grouping.** `Pat` precedence controls exactly when `(?:...)` is inserted. Do not add redundant grouping or drop required grouping around alternation/quantified fragments.
- **Engine routing is explicit and deterministic.** `.Auto` uses the linear engine unless PCRE-only semantics are required. Linear-only features (character-class set operations and POSIX dialects) combined with PCRE must fail with `BuildError.IncompatibleEngine`, never silently compile differently.
- **Validation is deferred.** Builder calls record the first invalid operation; `validate`/`compile*` surface it. Do not introduce throwing or trapping behavior inside builder closure composition.
- **Hot paths stay allocation-free.** Warm linear boolean and span-only searches using `Scratch`/reused output vectors are pinned at zero heap allocations by tests. Treat allocation regressions as behavioral regressions.
- **PCRE budget exhaustion is observable.** Fallible `try_*` searches must preserve `BuildError.MatchLimitExceeded`; scratch-based non-fallible searches must preserve `budget_exceeded()` reporting.
- **Byte-slice behavior matters.** With `unicode: false`, raw `[u8]` APIs must safely scan non-UTF-8 input.
- **Ordered alternation and exact-match semantics are pinned.** Changes around `compile_whole`, `whole_match`, or prefix matching need targeted tests, including alternations such as `a|ab`.

## Documentation and lint notes

- README and `docs/` examples are exercised by tests; update examples, docs, and tests together rather than letting them drift.
- `blood-lint.json` contains intentional lint allowances. Do not broaden it to hide new warnings in package-owned code.
