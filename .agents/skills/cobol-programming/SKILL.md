---
name: cobol-programming
description: |
  Implement, change, and review COBOL programs against repository conventions and verified behavior.
  Follow documented coding and build workflows, and check representative inputs, outputs, and exit statuses.
  Use when implementing a COBOL program, changing or reviewing existing COBOL code, or working on GnuCOBOL
  batch jobs that read, write, sort, group, match, separate, or transform records.
---

# COBOL Programming

Use this skill for COBOL work. Treat it as a workflow, not as a substitute for the request or repository
conventions. Follow coding conventions and folder structure when documented in higher-level instructions, such
as `AGENTS.md` or project documentation. Do not assume existing examples are correct for the current request;
verify their behavior before reusing it.

## Workflow and Placement

1. Find applicable repository instructions and conventions before editing.
2. Establish the program's purpose and inputs/outputs.
   - Confirm argument order and defaults.
   - Define success and failure conditions.
3. Determine the file location:
   - Honor a requested location if it is compatible with repository instructions.
   - Otherwise, follow the documented folder structure; if none exists, choose an existing category by purpose.
   - If no category fits, consider the build structure before proposing a new one.
   - Ask when a requested location conflicts with instructions or multiple placements are reasonable.
4. Find similar programs, relevant COPYBOOKs, and the module's build configuration.
   - Verify that the examples fit the requirements.
5. Choose the program structure and data definitions.
   - Confirm record lengths, field positions, and input ordering across programs that exchange records.
   - Use the processing decisions below where applicable.
6. Prepare small fixed inputs and expected outputs before making or reviewing changes.
7. Build the affected module and run the cases.
   - For behavior changes, compare before and after when a baseline is available.
8. Review changed or added code against related examples and conventions.

## Processing decisions

- Sorting, grouping, or matching:
  - Confirm key fields and positions, and whether duplicate keys are valid.
  - Confirm sort direction and input ordering when required.
  - For matching, decide what to emit for missing matches and duplicates.
- Separating records: confirm which conditions select each output and how unmatched records are handled.
- Transforming records: check field positions and widths to avoid silent truncation or incorrect padding.
- File I/O:
  - Distinguish EOF from malformed data when required.
  - Do not use a sentinel that could be confused with valid or reportable input.
  - Ensure file failures are detected and stop or otherwise affect processing as intended.
- Invalid records:
  - Decide whether they stop processing or may be skipped.
  - Define their effect on output and final status.
  - Do not report success after failure.
- C libraries:
  - Confirm calling conventions, data types, and buffer sizes.
  - Confirm string termination and link settings.

## Verification checklist

- [ ] Build the affected module using the documented workflow or a target from its build configuration.
- [ ] Locate the output using the module's build configuration.
- [ ] Run fixed inputs; compare output contents, record counts, and exit statuses with expectations.
- [ ] Cover relevant empty, boundary, invalid, and failure cases.
- [ ] For matching, check missing and duplicate matches; for ordered output, check key order.
- [ ] Verify argument validation, file operations, and failure paths, including skipped invalid records.
- [ ] Check linking when C libraries are used.
- [ ] Investigate nonfatal warnings and their effects; do not change build or toolchain settings to suppress
      harmless warnings.
- [ ] Review style, paragraph division, and reuse against related examples and conventions.
- [ ] Fix issues and rerun affected checks.
- [ ] Report commands run, results, and checks not run. Do not claim unrun checks passed.
