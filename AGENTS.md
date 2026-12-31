# AGENTS

## Objectives

- Existing implementations are retained as a record of the learning process.
- Improvements may be made if better approaches are identified.

## Project Structure

Place COBOL programs in category directories under `src/`. Each category may contain multiple executable
programs and its own `Makefile`.

```text
.
|-- docs/                    # Coding conventions and integration scenario documentation
|-- input/                   # Sample CSV inputs
|-- output/                  # Generated reports (contents ignored by Git)
|-- scripts/
|   `-- integration/         # Integration scenario runner
|       `-- tests/           # Integration scenario tests
|-- src/                     # COBOL application sources and shared code
|   |-- <categories>/        # COBOL programs grouped by category
|   |-- _build-rules/        # Shared Makefile rules
|   |-- copies/              # Shared copybooks
|   `-- shared/              # Common COBOL libraries
|-- state/                   # Persistent integration data (contents ignored by Git)
`-- work/                    # Per-run integration work files (contents ignored by Git)
```

## Architecture

- Since gnuCOBOL transpiles to C programs, C language rules and conventions take precedence.

## Design Principles

- Source code, comments, and documentation must all be written in English.
- Maintain existing conventions.
- Prioritize simple implementations.
- Prioritize the use of modern language features if they improve readability or maintainability.

## Workflow

- Keep diffs minimal to ensure they are reviewable.
- For complex, ambiguous, or high-impact tasks, align on the approach before making significant changes.
- Do not add or update dependencies without prior confirmation.
- Always seek approval before making breaking changes.
- Verify changes after editing.

## Boundaries

- Do not create pull requests or perform operations on the remote repository unless instructed to do so.
remove them after work is complete.
- Do not leave temporary or generated files in the repository unless they are intended as project artifacts.

## References

- Read [docs/coding-conventions.md](./docs/coding-conventions.md) before changing source code.

Please refer to relevant instructions or skill information regarding language-specific rules, documentation, tests,
 or repository-specific workflows.
