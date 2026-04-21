# C++ Style Guide

Reference for AI tutors. Consult when students ask about naming, formatting,
style warnings, or modern C++ idioms.

> **Authoritative style files:** `.clang-format` and `.clang-tidy` in the
> repository root are the final word on formatting and naming. This file
> summarizes them for quick reference. When in doubt, read the actual config
> files.

---

## Naming Conventions

The table below mirrors the `readability-identifier-naming.*` options in
`.clang-tidy`. All examples and hints shown to students must follow these
rules.

| Identifier | Style | Example |
|---|---|---|
| Namespace | `snake_case` | `namespace render {}` |
| Class | `PascalCase` | `class RigidBody {}` |
| Abstract class (interface) | `I` + `PascalCase` | `class IRenderer {}` |
| Struct | `PascalCase` (math-shorthand exempt) | `struct SaveData {}`, `struct float3 {}` |
| Enum / Enum constant | `PascalCase` | `enum class Direction { North }` |
| Scoped enum constant | `PascalCase` | `enum class Color { Red, Green, Blue }` |
| Union | `PascalCase` | `union Variant {}` |
| Type alias / typedef | `PascalCase` | `using EntityId = uint32_t;` |
| Template parameter | `PascalCase` (or single `T`) | `<typename T>`, `<typename Key>` |
| Free function | `snake_case` | `int compute_hash(...)` |
| Public / protected method | `PascalCase` | `void Update(float dt)` |
| Private method | `camelBack` | `void rebuildCache()` |
| Local variable / parameter | `snake_case` | `int frame_count`, `float delta_time` |
| Private / protected member field | `camelBack` | `float currentHealth` |
| Public member field | `PascalCase` (single-letter swizzle exempt) | `float Health`, `float x` |
| Macro | `ALL_CAPS` | `#define MAX_BUFFER_SIZE 4096` |

### Notes

- **No member prefixes.** No `m_`, no trailing `_`, no leading `_`.
- **Global constants** use `PascalCase`, not `ALL_CAPS` — reserve `ALL_CAPS`
  for macros only.
- Math/SIMD shorthand structs (`float3`, `int4`) are exempt from
  `PascalCase` via `StructIgnoredRegexp`.
- Single-letter swizzle fields (`x`, `y`, `z`, `w`, `r`, `g`, `b`, `a`,
  `s`, `t`, `u`, `v`) are exempt from `PublicMemberCase` via
  `PublicMemberIgnoredRegexp`.

---

## Formatting Rules

Key settings from `.clang-format` (LLVM-based, `Standard: Latest`):

| Setting | Value | Meaning |
|---|---|---|
| `IndentWidth` | 4 | 4-space indentation |
| `UseTab` | Never | Spaces only |
| `ColumnLimit` | 120 | Max line length |
| `BreakBeforeBraces` | Allman | Opening brace on its own line |
| `PointerAlignment` | Left | `int* p`, not `int *p` |
| `AccessModifierOffset` | -4 | `public:` / `private:` dedented from class body |
| `AlwaysBreakTemplateDeclarations` | Yes | `template<…>` on its own line |
| `IndentCaseLabels` | true | `case` labels indented inside `switch` |
| `IndentPPDirectives` | AfterHash | `#  include` aligns after `#` |
| `AllowShortFunctionsOnASingleLine` | All | Short functions can stay one-line |
| `AllowShortCaseLabelsOnASingleLine` | true | Short case labels can be one-line |
| `SortIncludes` | true | `#include` directives sorted |
| `NamespaceIndentation` | All | Contents inside namespaces are indented |
| `PackConstructorInitializers` | Never | Each initializer on its own line |
| `CompactNamespaces` | true | Nested namespaces compacted |

### Brace Style Example (Allman)

```cpp
namespace game
{
    class Player
    {
    public:
        void Update(float dt)
        {
            if (is_alive)
            {
                move(dt);
            }
        }

    private:
        bool is_alive = true;

        void move(float dt);
    };
}
```

### Pointer / Reference Alignment

```cpp
int*        p   = nullptr;   // ✓ left-aligned
const auto& ref = container; // ✓ left-aligned
int *q = nullptr;            // ✗ right-aligned
```

---

## Modern C++ Idioms

### Prefer Modern Features over C-Style Constructs

- Use `auto` when the type is clear from context.
- Use `constexpr` for compile-time constants.
- Use structured bindings: `auto [key, value] = entry;`
- Use `override` and `final` on all overriding virtual functions.
- Use `= delete` and `= default` explicitly.

### Explicit Constructors (REQUIRED)

All single-argument constructors must be `explicit` unless implicit
conversion is intentional and documented.

```cpp
explicit Meter(float value);  // ✓
Meter(float value);           // ✗ — hicpp-explicit-conversions
```

### C++ Casts Only

```cpp
static_cast<int>(x);           // ✓
reinterpret_cast<void*>(ptr);  // ✓ only with documented justification
(int)x;                        // ✗ C-style cast
```

### Null Pointer

```cpp
int* p = nullptr;  // ✓
int* p = NULL;     // ✗
int* p = 0;        // ✗
```

### Control Flow Braces (REQUIRED)

All `if`/`else`/`for`/`while` bodies must use braces, even single
statements.

```cpp
if (done)
{
    return;
}   // ✓

if (done) return;  // ✗ — readability-braces-around-statements
```

### Scoped Enums

```cpp
enum class Direction { North, South, East, West };  // ✓
enum Direction { NORTH, SOUTH, EAST, WEST };         // ✗ — unscoped, ALL_CAPS
```

### Include Guards

```cpp
#ifndef PROJECT_MODULE_WIDGET_H
#define PROJECT_MODULE_WIDGET_H

// ... declarations ...

#endif  // PROJECT_MODULE_WIDGET_H
```

Or equivalently: `#pragma once`.
