# C++ Safety

Reference for AI tutors. Consult when students have memory bugs, undefined
behavior, segfaults, or ask about safe coding practices, sanitizers, or
static analysis.

> **Style reminder:** All code examples shown to students must follow the
> project's `.clang-format` and `.clang-tidy` conventions.

---

## Memory Safety

### Rules

- Never use raw `new`/`delete` — use smart pointers.
- Never use C-style arrays — use `std::array` or `std::vector`.
- Never use `malloc`/`free` — use C++ allocation.
- `reinterpret_cast` only when bit-manipulation is necessary **and**
  documented with a justification comment.
- No magic numbers at non-local scope — use named `constexpr` constants.

### Smart Pointer Summary

```cpp
auto widget = std::make_unique<Widget>("config");  // exclusive ownership
auto cache  = std::make_shared<Cache>(1024);        // shared ownership

// Raw pointer = non-owning observer
void render(const Widget* w)
{
    if (w)
    {
        w->Draw();
    }
}

render(widget.get());
```

---

## Buffer Overflows

- Use `std::string` over `char*`.
- Use `.at()` for bounds-checked access when safety matters.
- Never use `strcpy`, `strcat`, `sprintf` — use `std::string` or
  `std::format` (C++20).

```cpp
// ✗ Dangerous
char buf[64];
strcpy(buf, user_input);             // buffer overflow risk

// ✓ Safe
std::string buf = user_input;        // handles its own memory
auto msg = std::format("Hello, {}", name);  // C++20
```

---

## Undefined Behavior

Common sources and how to avoid them:

| UB Source | Prevention |
|-----------|------------|
| Uninitialized variables | Always initialize at declaration |
| Signed integer overflow | Check bounds or use unsigned where appropriate |
| Null/dangling pointer dereference | Check before use; use smart pointers |
| Out-of-bounds access | Use `.at()` or range-check manually |
| Use after free | RAII and smart pointers eliminate this |
| Data races | Use mutexes / atomics (see concurrency in core guidelines) |

### Always Initialize

```cpp
int count = 0;              // ✓
std::string name;           // ✓ — default-constructed to empty
int count;                  // ✗ — indeterminate value
```

---

## Sanitizers

Sanitizers are runtime tools that detect bugs the compiler can't catch
statically. Run them in debug/CI builds.

### AddressSanitizer (ASan)

Detects: heap/stack buffer overflows, use-after-free, double-free, memory
leaks.

```bash
cmake -DCMAKE_CXX_FLAGS="-fsanitize=address -fno-omit-frame-pointer" ..
cmake --build .
ctest --output-on-failure
```

### UndefinedBehaviorSanitizer (UBSan)

Detects: signed overflow, null dereference, misaligned access, shift errors.

```bash
cmake -DCMAKE_CXX_FLAGS="-fsanitize=undefined -fno-omit-frame-pointer" ..
```

### ThreadSanitizer (TSan)

Detects: data races, lock-order inversions.

```bash
cmake -DCMAKE_CXX_FLAGS="-fsanitize=thread" ..
```

> **Note:** ASan and TSan cannot be used together. Run them as separate CI
> configurations.

### CMake Integration

```cmake
option(ENABLE_ASAN  "Enable AddressSanitizer"           OFF)
option(ENABLE_UBSAN "Enable UndefinedBehaviorSanitizer"  OFF)
option(ENABLE_TSAN  "Enable ThreadSanitizer"             OFF)

if(ENABLE_ASAN)
    add_compile_options(-fsanitize=address -fno-omit-frame-pointer)
    add_link_options(-fsanitize=address)
endif()
if(ENABLE_UBSAN)
    add_compile_options(-fsanitize=undefined -fno-omit-frame-pointer)
    add_link_options(-fsanitize=undefined)
endif()
if(ENABLE_TSAN)
    add_compile_options(-fsanitize=thread)
    add_link_options(-fsanitize=thread)
endif()
```

---

## Static Analysis with clang-tidy

The project ships a `.clang-tidy` configuration. It enforces naming
conventions, modern C++ practices, and common safety checks.

### Running Locally

```bash
clang-tidy --config-file=.clang-tidy src/file.cpp
```

### Reading Diagnostics

When a student sees a clang-tidy warning, help them understand **why** the
rule exists, not just how to silence it. For example:

- `cppcoreguidelines-avoid-c-arrays` → Explain `std::array` vs C arrays.
- `hicpp-explicit-conversions` → Explain implicit conversion dangers.
- `readability-identifier-naming` → Point them to the naming table in
  `cpp-style-guide.md`.

---

## Suppression Guide

Suppressions are for genuine edge cases — **not** for avoiding fixes.

### Rules

1. **Always name the specific check** — never bare `// NOLINT`.
2. **Always explain why** in the same or preceding comment.
3. **Use the narrowest scope possible.**

### Forms

```cpp
// Single line
int r = rand(); // NOLINT(cert-msc50-cpp) — seeded deterministically in main()

// Next line
// NOLINTNEXTLINE(cppcoreguidelines-avoid-c-arrays) — fixed-size SIMD layout required
float data[4];

// Block
// NOLINTBEGIN(cppcoreguidelines-pro-bounds-pointer-arithmetic)
for (auto* p = begin; p != end; ++p)
{
    process(*p);
}
// NOLINTEND(cppcoreguidelines-pro-bounds-pointer-arithmetic)
```

---

## Security Checklist (Pre-Commit)

- [ ] No hardcoded secrets (API keys, passwords, tokens)
- [ ] All user inputs validated
- [ ] No C-style string functions (`strcpy`, `sprintf`, etc.)
- [ ] No raw `new`/`delete`
- [ ] No uninitialized variables
- [ ] Sanitizers pass in CI
- [ ] clang-tidy passes without new suppressions
