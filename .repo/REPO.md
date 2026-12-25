# regex_builder package layout

This file maps the package files, examples, documentation, and module responsibilities for `regex_builder`.

```text
regex_builder/
├── package.blood                     # Library manifest (depends on pkg/regex)
├── AGENTS.md                         # Package-local agent notes
├── .github/                          # GitHub community files (contributing, security, code of conduct)
├── .repo/                            # CHANGELOG.md and this package layout file
├── package.lock                      # Locked pkg/regex dependency hash
├── src/
│   ├── types.blood                   # Pat, Prec, QuantMode, Engine, Dialect, Options, Span, BuildError
│   ├── escape.blood                  # Literal & class escaping, precedence helpers, validation
│   ├── builder.blood                 # Style 1 Builder, ChoiceBuilder, ClassBuilder & entrypoints
│   ├── compile.blood                 # Regex, Match, Scratch, linear/PCRE compilation & search APIs
│   ├── builder_tests.blood           # Core unit tests
│   └── perf_and_advanced_tests.blood # Zero-alloc, PCRE budget, byte-slice, template & README tests
├── examples/
│   └── modelhike_catalog_tests.blood # 25 real-world ModelHike DSL regex examples (run by blood test)
└── docs/
    ├── api-reference.md
    ├── guides.md
    ├── engines-and-dialects.md
    └── performance.md
```
