# Contributing to regex_builder

Thank you for helping improve ModelHike.

## Before you start

- Keep changes focused and deterministic.
- Update documentation, generated files, and tests in the same change as behavior changes.
- Do not commit secrets, local absolute paths, generated caches, or machine-specific output.
- By contributing, you agree that your contributions are provided under the repository's MIT license.

## Development requirements

- Blood (the package manifest pins the exact toolchain; Blood selects it automatically)
- Clang 16 or newer
- macOS 15+ arm64, Linux x86-64-v3, or Linux arm64
- Node.js 20 or newer when running tests that execute the JavaScript conformance harness

## Verification

Resolve locked dependencies once after cloning (or after dependency tags change):

```sh
blood pkg lock
```

Run the package gate before submitting a change:

```sh
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

README and documentation examples are exercised by tests. If you change public API behavior, update the examples and the tests together.

## Generated files

Some repositories commit generated embedding files because Blood has no compile-time filesystem access. Never hand-edit files marked `GENERATED`; update their source inputs and run the documented regeneration command.

## Pull requests

Please include:

1. A clear description of the behavioral change.
2. The verification commands you ran and their results.
3. Documentation or changelog notes when the public surface changes.
4. regenerated artifacts and digest-pinning tests when source assets changed.
