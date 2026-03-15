Clang is used in envhub-app for linting & formatting.

### Linting
Checks code smell such as unused variables, implicit conversions, etc. The settings are specified in `.clang-tidy`.

### Formatting
Arranges code to a standard look for readability. The settings are specified in `.clang-format`.

A pre-commit hook was added for formatting. It automatically formats staged changes before commit. The hook can be enabled with `git config core.hooksPath tools/git-hooks`.