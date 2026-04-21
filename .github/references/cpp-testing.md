# C++ Testing

Reference for AI tutors. Consult when students ask about writing tests, test
failures, coverage, CI setup, or TDD workflow.

> **Style reminder:** Adapt all code examples to match the project's
> `.clang-format` and `.clang-tidy` conventions before presenting to students.

---

## Framework

Use **GoogleTest** (gtest/gmock) with **CMake/CTest**.

---

## TDD Workflow

Follow the RED → GREEN → REFACTOR loop:

1. **RED:** Write a failing test that captures the new behavior.
2. **GREEN:** Implement the smallest change to make it pass.
3. **REFACTOR:** Clean up while tests stay green.

```cpp
// tests/add_test.cpp — RED
#include <gtest/gtest.h>

int add(int a, int b); // Provided by production code.

TEST(AddTest, AddsTwoNumbers)
{
    EXPECT_EQ(add(2, 3), 5);
}

// src/add.cpp — GREEN
int add(int a, int b)
{
    return a + b;
}

// REFACTOR: simplify/rename once tests pass
```

---

## Code Examples

### Basic Unit Test

```cpp
// tests/calculator_test.cpp
#include <gtest/gtest.h>

int add(int a, int b); // Provided by production code.

TEST(CalculatorTest, AddsTwoNumbers)
{
    EXPECT_EQ(add(2, 3), 5);
}
```

### Test Fixture

```cpp
// tests/user_store_test.cpp
#include <gtest/gtest.h>
#include <memory>
#include <optional>
#include <string>

struct User
{
    std::string Name;
};

class UserStore
{
public:
    explicit UserStore(std::string path);
    void                Seed(std::initializer_list<User> users);
    std::optional<User> Find(const std::string& name);
};

class UserStoreTest : public ::testing::Test
{
protected:
    void SetUp() override
    {
        store = std::make_unique<UserStore>(":memory:");
        store->Seed({{"alice"}, {"bob"}});
    }

    std::unique_ptr<UserStore> store;
};

TEST_F(UserStoreTest, FindsExistingUser)
{
    auto user = store->Find("alice");
    ASSERT_TRUE(user.has_value());
    EXPECT_EQ(user->Name, "alice");
}
```

### Mock with GoogleMock

```cpp
// tests/notifier_test.cpp
#include <gmock/gmock.h>
#include <gtest/gtest.h>
#include <string>

class INotifier
{
public:
    virtual ~INotifier()                            = default;
    virtual void Send(const std::string& message) = 0;
};

class MockNotifier : public INotifier
{
public:
    MOCK_METHOD(void, Send, (const std::string& message), (override));
};

class Service
{
public:
    explicit Service(INotifier& notifier)
        : notifier(notifier)
    {
    }

    void Publish(const std::string& message)
    {
        notifier.Send(message);
    }

private:
    INotifier& notifier;
};

TEST(ServiceTest, SendsNotifications)
{
    MockNotifier notifier;
    Service      service(notifier);

    EXPECT_CALL(notifier, Send("hello")).Times(1);
    service.Publish("hello");
}
```

---

## CMake / CTest Quickstart

```cmake
# CMakeLists.txt (excerpt)
cmake_minimum_required(VERSION 3.20)
project(example LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)
set(GTEST_VERSION v1.17.0)  # Pin to a specific version.
FetchContent_Declare(
    googletest
    URL https://github.com/google/googletest/archive/refs/tags/${GTEST_VERSION}.zip
)
FetchContent_MakeAvailable(googletest)

add_executable(example_tests
    tests/calculator_test.cpp
    src/calculator.cpp
)
target_link_libraries(example_tests GTest::gtest GTest::gmock GTest::gtest_main)

enable_testing()
include(GoogleTest)
gtest_discover_tests(example_tests)
```

### Building and Running

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j
ctest --test-dir build --output-on-failure
```

### Filtering Tests

```bash
# CTest filter
ctest --test-dir build -R "UserStoreTest.*" --output-on-failure

# GoogleTest filter (direct executable)
./build/example_tests --gtest_filter=CalculatorTest.*
./build/example_tests --gtest_filter=UserStoreTest.FindsExistingUser
```

---

## Debugging Failures

1. Re-run the single failing test with a gtest filter.
2. Add scoped logging around the failing assertion.
3. Re-run with sanitizers enabled.
4. Expand to full suite once the root cause is fixed.

---

## Coverage

### CMake Integration (per-target)

```cmake
option(ENABLE_COVERAGE "Enable coverage flags" OFF)

if(ENABLE_COVERAGE)
    if(CMAKE_CXX_COMPILER_ID MATCHES "GNU")
        target_compile_options(example_tests PRIVATE --coverage)
        target_link_options(example_tests PRIVATE --coverage)
    elseif(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
        target_compile_options(example_tests PRIVATE
            -fprofile-instr-generate -fcoverage-mapping)
        target_link_options(example_tests PRIVATE
            -fprofile-instr-generate)
    endif()
endif()
```

### GCC + gcov + lcov

```bash
cmake -S . -B build-cov -DENABLE_COVERAGE=ON
cmake --build build-cov -j
ctest --test-dir build-cov
lcov --capture --directory build-cov --output-file coverage.info
lcov --remove coverage.info '/usr/*' --output-file coverage.info
genhtml coverage.info --output-directory coverage
```

### Clang + llvm-cov

```bash
cmake -S . -B build-llvm -DENABLE_COVERAGE=ON -DCMAKE_CXX_COMPILER=clang++
cmake --build build-llvm -j
LLVM_PROFILE_FILE="build-llvm/default.profraw" ctest --test-dir build-llvm
llvm-profdata merge -sparse build-llvm/default.profraw -o build-llvm/default.profdata
llvm-cov report build-llvm/example_tests -instr-profile=build-llvm/default.profdata
```

---

## Sanitizers

See `cpp-safety.md` for sanitizer CMake integration (ASan, UBSan, TSan).

Always run tests with sanitizers in CI:

```bash
cmake -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined" ..
cmake --build .
ctest --output-on-failure
```

---

## Flaky Test Guardrails

- Never use `sleep` for synchronization — use condition variables or latches.
- Make temp directories unique per test and clean them.
- Avoid real time, network, or filesystem dependencies in unit tests.
- Use deterministic seeds for randomized inputs.

---

## Best Practices Summary

### DO

- Keep tests deterministic and isolated.
- Prefer dependency injection over globals.
- Use `ASSERT_*` for preconditions, `EXPECT_*` for multiple checks.
- Separate unit vs integration tests in CTest labels or directories.
- Use the AAA pattern (Arrange–Act–Assert).

### DON'T

- Don't depend on real time or network in unit tests.
- Don't use sleeps as synchronization.
- Don't over-mock simple value objects.
- Don't use brittle string matching for non-critical logs.

### Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Fixed temp paths | Generate unique temp directories per test and clean them |
| Wall clock time dependency | Inject a clock or use fake time sources |
| Flaky concurrency tests | Use condition variables/latches and bounded waits |
| Hidden global state | Reset in fixtures or remove globals |
| Over-mocking | Prefer fakes for stateful behavior; only mock interactions |
| Missing sanitizer runs | Add ASan/UBSan/TSan builds in CI |
