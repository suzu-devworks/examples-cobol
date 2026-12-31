# Coding Conventions

This document defines the minimum coding rules for COBOL programs in this repository.

## Scope

- These conventions apply to all COBOL source files and COPYBOOKs in this repository.

## File Format and Encoding

- Source files must use fixed-format COBOL.
- File encoding must be UTF-8.
- Line endings must be LF.

## Naming Conventions

- Program names must use only lowercase letters, digits, and underscores (`_`).
- Variable names must use only uppercase letters, digits, and hyphens (`-`).
- Name paragraphs descriptively in uppercase with hyphens, such as `INITIALIZE-PROCESS` and `READ-IN1-FILE`.

Program names intentionally avoid hyphens because GnuCOBOL transpiles
COBOL to C, and hyphens can cause issues in C-generated identifiers.

- Avoid using the following terms as identifiers:
  - `CHECK`: I’m not sure what will happen if I check it

## File Extensions

- COBOL source files must use the `.cbl` extension.
- Shared COBOL libraries must use the `.cbl` extension.
- COPYBOOK files must use the `.cpy` extension.

## Data Definitions and COPYBOOKs

- Group related working-storage data into meaningful level-`01` groups, such as `WS-ARGS`, `WS-COUNTERS`,
  and `WS-IN1-REC`, rather than standalone level-77 items.
- Prefer this working-storage order: arguments, input definitions, output definitions, then other working storage.
- Outside COPYBOOKs:
  - Start groups at level `01`.
  - Use `05`, `10`, `15`, and so on for nested fields.
  - Use `88` for condition names when appropriate.
- In COPYBOOKs:
  - Start data definitions at level `03`, then use `05`, `10`, `15`, and so on for nested fields.
  - Define the enclosing level-`01` group at the use site, not inside the COPYBOOK.
  - Set record length and padding at the use site, not inside a shared COPYBOOK.
- Reuse COPYBOOKs for shared record layouts and constants. Use `COPY ... REPLACING` with placeholders such as
  `==:PREFIX:==` when names or prefixes need to differ.
- Replace prefixes in shared file-status and error-information definitions so each file retains its own status.
- For sorting, grouping, and matching, document key positions, field lengths, and required input ordering.
- Use one-based positions when describing them to users.

## Program Structure

- Use an entry-point sequence that initializes, processes, and terminates, for example:

  ```cobol
         PROCEDURE DIVISION.
             PERFORM INITIALIZE-PROCESS
             PERFORM MAIN-PROCESS
             PERFORM TERMINATE-PROCESS
             STOP RUN.
  ```

- Define paragraphs in initialization, termination, then main-processing order.
- Keep related initialization and termination paragraphs near their parent paragraphs.
- Keep file-specific I/O paragraphs at the end, ordered `OPEN`, `CLOSE`, `READ`, and `WRITE` for each file
  as applicable.
- In initialization:
  - Validate arguments.
  - Prepare the environment and open files.
  - Display a start message with the program ID when appropriate.
- In termination:
  - Close files and clean up.
  - Display an end message.
  - Report input and output record counts when processing files.
- Keep paragraphs focused and reasonably short. Extract deeply nested processing when it improves clarity,
  retaining enough context at call sites to explain loops.

## Arguments and File I/O

- Specify argument order, required and optional values, defaults, ranges, and usage.
- Validate argument count and values before processing.
- Select file organization based on the required format. For fixed-length text records,
  `ORGANIZATION IS LINE SEQUENTIAL` is a common choice, with each line corresponding to a record.
- Use a separate `FILE STATUS` for each file. Check it immediately after `OPEN`, `READ`, `WRITE`, and `CLOSE`.
- Name success and EOF states with level-88 conditions.
- On a file error, report the file and status and pass them to common error handling.
- Check `FILE STATUS` immediately after each `READ`. Choose one EOF control-flow convention rather than
  maintaining duplicate EOF state:
  - Use the file-status EOF condition, or one flag set from it, when EOF must remain distinct from input data,
    especially when malformed records must be reported.
  - Use a sentinel when it is outside the valid key domain and the algorithm can use it directly as an ordered
    boundary:
    - Ascending matching can set an exhausted input key to `HIGH-VALUES`; descending matching needs the
      opposite sentinel.
    - If malformed input equal to the sentinel must be reported rather than treated as EOF, use file status
      or a flag instead.
- When EOF is detected from `FILE STATUS`, overwrite a stale input record with `HIGH-VALUES`.
- For `SELECT OPTIONAL` with `OPEN EXTEND`, recognize the success status for a newly created file as well as
  ordinary success.

## Program Behavior

- Executable programs must return zero on success and nonzero on failure; do not assume a more specific mapping.
- Failures must be distinguishable to callers; a success message does not replace error handling.
- Report failures clearly and do not display a success message after failure.
- Define whether skipped invalid records affect the final status.
- When integrating with external programs or C libraries, verify calling conventions, data types, sizes,
  buffer boundaries, string termination, and link settings.
- Document required dependencies.

## Build and Verification

- Use the existing module build configuration and shared build rules.
- After changes, build the affected module and verify representative inputs and outputs, including record
  contents and counts where applicable. Test empty input, boundaries, invalid input, and failure status
  when relevant.
