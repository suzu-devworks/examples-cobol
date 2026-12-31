# Agent Instructions

## General Rules

- Write all repository content in English, including source code, comments, and documentation.
- Do not make unrelated changes. If the requested work is unclear or the scope is likely to expand, explain
  what you plan to do and ask for confirmation before proceeding.
- When changing COBOL code, follow the [coding conventions](./docs/coding-conventions.md). Since GnuCOBOL
  transpiles to C, follow C rules and conventions where they affect interoperability.

## Project Structure

- When creating new COBOL programs, place them in category directories under `src/`. Each category may
  contain multiple executable programs and has its own `Makefile`.
