# C++ Patterns

Reference for AI tutors. Consult when students ask about resource management,
copy/move semantics, return-by-value optimization, design patterns, or error
handling strategy.

> **Style reminder:** All code examples shown to students must follow the
> project's `.clang-format` (Allman braces, 4-space indent, 120 columns) and
> `.clang-tidy` naming conventions. Adapt examples below before presenting.

---

## RAII (Resource Acquisition Is Initialization)

Tie resource lifetime to object lifetime. When the object is destroyed, the
resource is released — no manual cleanup needed.

```cpp
class FileHandle
{
public:
    explicit FileHandle(const std::string& path)
        : file(std::fopen(path.c_str(), "r"))
    {
    }

    ~FileHandle()
    {
        if (file)
        {
            std::fclose(file);
        }
    }

    FileHandle(const FileHandle&)            = delete;
    FileHandle& operator=(const FileHandle&) = delete;

private:
    std::FILE* file;
};
```

Key points for students:
- Constructor acquires, destructor releases.
- Prevents resource leaks even when exceptions occur.
- Smart pointers (`std::unique_ptr`, `std::shared_ptr`) are RAII wrappers
  for heap memory.

---

## Rule of Five / Rule of Zero

### Rule of Zero

Prefer classes that need **no** custom destructor, copy constructor, copy
assignment, move constructor, or move assignment. Let the compiler generate
them.

```cpp
struct Employee
{
    std::string Name;
    std::string Department;
    int         Id;
    // No special members needed — compiler-generated ones are correct.
};
```

### Rule of Five

If you define **any** of destructor / copy-ctor / copy-assign / move-ctor /
move-assign, define **all five**.

```cpp
class Buffer
{
public:
    explicit Buffer(std::size_t size)
        : data(std::make_unique<char[]>(size))
        , bufferSize(size)
    {
    }

    ~Buffer() = default;

    Buffer(const Buffer& other)
        : data(std::make_unique<char[]>(other.bufferSize))
        , bufferSize(other.bufferSize)
    {
        std::copy_n(other.data.get(), bufferSize, data.get());
    }

    Buffer& operator=(const Buffer& other)
    {
        if (this != &other)
        {
            auto new_data = std::make_unique<char[]>(other.bufferSize);
            std::copy_n(other.data.get(), other.bufferSize, new_data.get());
            data       = std::move(new_data);
            bufferSize = other.bufferSize;
        }
        return *this;
    }

    Buffer(Buffer&&) noexcept            = default;
    Buffer& operator=(Buffer&&) noexcept = default;

private:
    std::unique_ptr<char[]> data;
    std::size_t             bufferSize;
};
```

---

## Return Value Optimization (RVO / NRVO)

### URVO (Unnamed Return Value Optimization)

`return T{args};` — **mandatory** copy elision in C++17. Always prefer this.

```cpp
float3 zero()
{
    return float3{0.0f, 0.0f, 0.0f};
}
```

### NRVO (Named Return Value Optimization)

Use only when the logic is too complex for a direct `return T{...};`.
Requires a **single** named local returned from **every** exit path.

```cpp
// ✓ NRVO — one named local, all paths return it
float3 lerp(const float3& a, const float3& b, float t)
{
    float3 result;
    result.X = a.X + t * (b.X - a.X);
    result.Y = a.Y + t * (b.Y - a.Y);
    result.Z = a.Z + t * (b.Z - a.Z);
    return result;
}

// ✗ Defeats NRVO — two competing named locals
float3 make(bool flag)
{
    float3 a{1.0f, 0.0f, 0.0f};
    float3 b{0.0f, 1.0f, 0.0f};
    return flag ? a : b;  // ternary with two names defeats NRVO
}

// ✓ Fix — single named local
float3 make(bool flag)
{
    float3 result{};
    if (flag)
    {
        result.X = 1.0f;
    }
    else
    {
        result.Y = 1.0f;
    }
    return result;
}
```

---

## Value Semantics

- Pass small/trivial types by value.
- Pass large types by `const&`.
- Return by value — rely on RVO/NRVO.
- Use move semantics for sink parameters (parameters consumed by the callee).

```cpp
void print(int x);                          // cheap: by value
void analyze(const std::string& data);      // expensive: by const&
void consume(std::string s);                // sink: by value (will be moved)

struct ParseResult
{
    std::string Token;
    int         Position;
};

ParseResult parse(std::string_view input);  // return by value
```

---

## Non-Member Functions (Sutter's Interface Principle)

If a function can be implemented entirely through a class's **public
interface**, prefer making it a free function rather than a member.

**Why:** Member functions have privileged access. Giving code only the access
it needs strengthens encapsulation.

```cpp
// ✗ Unnecessary privilege — dot() only uses public API
class Vector
{
public:
    float Length() const;
    float Dot(const Vector& other) const;
};

// ✓ Free function — symmetric, decoupled, extensible
class Vector
{
public:
    float Length() const;
};

float dot(const Vector& a, const Vector& b);
```

Free functions:
- Support implicit conversions on both arguments.
- Enable symmetric operator overloading.
- Can be added without modifying the class.
- Participate in ADL (Koenig lookup) when in the same namespace.

---

## No RTTI

`dynamic_cast` and `typeid` are prohibited. Use virtual dispatch,
`std::variant` + `std::visit`, or a tagged union instead.

```cpp
auto* p = dynamic_cast<Derived*>(base); // ✗
std::visit(overloaded{...}, variant);   // ✓
```

---

## Error Handling Strategy

| Mechanism | Use when |
|-----------|----------|
| Exceptions | Exceptional, unrecoverable-at-this-level conditions |
| `std::optional` | A value that may legitimately not exist |
| `std::expected` (C++23) | Expected failures with error information |

- Throw by value, catch by `const&`.
- Use custom exception types derived from `std::runtime_error`.
- Never use empty `catch` blocks that silently swallow errors.
- Destructors, deallocation, and swap must never throw.

```cpp
class AppError : public std::runtime_error
{
public:
    using std::runtime_error::runtime_error;
};

class NetworkError : public AppError
{
public:
    NetworkError(const std::string& msg, int code)
        : AppError(msg)
        , statusCode(code)
    {
    }

    int statusCode;
};
```

---

## Smart Pointer Guidelines

| Type | Ownership | Use when |
|------|-----------|----------|
| `std::unique_ptr` | Exclusive | Default choice for heap objects |
| `std::shared_ptr` | Shared | Multiple owners genuinely required |
| Raw pointer (`T*`) | Non-owning | Observing / borrowing; never owns |

- Use `std::make_unique` / `std::make_shared` — never raw `new`.
- Never use `malloc`/`free` in C++ code.
- Never transfer ownership through a raw pointer.
