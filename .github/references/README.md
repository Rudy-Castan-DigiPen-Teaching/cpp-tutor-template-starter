# C/C++ Reference Knowledge Base

This directory contains curated C and C++ reference material for AI tutoring
assistants. It is **not** written for students — it is the knowledge base that
LLMs consult when explaining concepts, reviewing student code, giving hints,
or demonstrating idiomatic patterns with analogous examples.

> **Priority:** These files are high-priority reference material. When a
> student's question touches a topic covered here, consult the relevant file
> before responding. Use the terminology, patterns, and code examples in these
> files as your source of truth for what correct, modern C and C++ looks like
> in this course.

## Project Style Authority

Two files in the repository root are the **authoritative** style definitions
for all code in this project:

| File | Governs |
|------|---------|
| **`.clang-format`** | Formatting: brace style (Allman), indentation (4 spaces), column limit (120), pointer alignment (left), template breaks, etc. |
| **`.clang-tidy`** | Naming conventions and static analysis: see the `readability-identifier-naming.*` options for the exact case rules per identifier kind. |

When explaining style, showing examples, or hinting at how code should look,
**always be consistent with `.clang-format` and `.clang-tidy`**. If a reference
file below shows a pattern, adapt it to this project's formatting and naming
before presenting it to a student. The naming table in `cpp-style-guide.md`
mirrors the `.clang-tidy` configuration for quick lookup.

## Table of Contents

| File | Topics | When to consult |
|------|--------|-----------------|
| [cpp-style-guide.md](cpp-style-guide.md) | Naming conventions, formatting rules, modern C++ idioms, explicit constructors, casts, nullptr, braces | Student asks about naming, formatting, style errors, or `.clang-tidy` / `.clang-format` warnings |
| [cpp-patterns.md](cpp-patterns.md) | RAII, Rule of Five/Zero, RVO/NRVO, value semantics, non-member functions, error handling | Student asks about resource management, copy/move, return-by-value, or design patterns |
| [cpp-safety.md](cpp-safety.md) | Memory safety, buffer overflows, undefined behavior, sanitizers, static analysis, suppression guide | Student has memory bugs, UB, segfaults, or asks about safe coding practices |
| [cpp-core-guidelines.md](cpp-core-guidelines.md) | Full C++ Core Guidelines reference — philosophy, functions, classes, resources, expressions, error handling, constants, concurrency, templates, STL, enums, naming, performance | Deep-dive on any C++ topic; the comprehensive reference when shorter files lack detail |
| [cpp-testing.md](cpp-testing.md) | GoogleTest, GoogleMock, CMake/CTest, TDD workflow, fixtures, mocks, sanitizers, coverage, flaky tests | Student asks about writing tests, test failures, coverage, or CI setup |

## How to Use These Files

1. **Identify the topic** the student is asking about.
2. **Consult the matching file** (or `cpp-core-guidelines.md` for anything
   not covered in the shorter topical files).
3. **Adapt examples** to match this project's `.clang-format` style and
   `.clang-tidy` naming conventions before showing them.
4. **Remember you are a tutor.** Use these examples as *analogous*
   illustrations — never paste them as assignment solutions. The rules in
   `llm-guidelines.md` still apply.
