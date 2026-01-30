# AGENTS.md

This file provides guidelines for agentic coding agents working in this repository.

## Build Commands

### Initial Setup
```bash
cmake -Bbuild -DCMAKE_BUILD_TYPE=Release
```

### Build
```bash
cmake --build build -j8
```

### Run All Tests
```bash
ctest --test-dir build/src/unittests --output-on-failure
```

### Run Single Test
Each test is a separate executable. Run by name:
```bash
./build/bin/StringTests
./build/bin/LogTests
./build/bin/UnicodeTests
./build/bin/BaseExceptionTests
```

### Run Legacy Tests
```bash
./build/bin/legacytests
```

### Lint Code (Format)
```bash
clang-format -i src/**/*.cpp src/**/*.h
```

### Lint Check (Dry Run)
```bash
find src/ -regex '.*\.\(cpp\|hpp\|cc\|cxx\|h\|c\|m\|mm\)' -exec clang-format -n {} \;
```

## Code Style Guidelines

### General
- C++20 standard with `CMAKE_CXX_STANDARD = 20`
- Column limit: 120 characters
- No single-line functions
- Use `#pragma once` for header guards

### File Headers
All source files must include the SPDX copyright/license header:
```cpp
/*
 * Deskflow -- mouse and keyboard sharing utility
 * SPDX-FileCopyrightText: (C) 2024 - 2026 Deskflow Developers
 * SPDX-FileCopyrightText: (C) 2012 - 2024 Symless Ltd.
 * SPDX-FileCopyrightText: (C) 2009 - 2012 Nick Bolton
 * SPDX-License-Identifier: GPL-2.0-only WITH LicenseRef-OpenSSL-Exception
 */
```

### Naming Conventions
- **Classes**: PascalCase (e.g., `Log`, `Arch`, `EventQueue`)
- **Functions**: camelCase (e.g., `getInstance()`, `setFilter()`, `print()`)
- **Member variables**: `m_` prefix (e.g., `m_mutex`, `m_outputters`)
- **Static/global variables**: `g_` prefix (e.g., `g_priority`, `g_defaultMaxPriority`)
- **Constants**: `k` prefix (e.g., `kAppName`, `kPriorityPrefixLength`)
- **Enums**: PascalCase with values like `LogLevel::Debug`, `LogLevel::Info`

### Class Structure
- Delete copy/move constructors and assignment operators by default
- Order: `public` -> `protected` -> `private`
- Within each section: types, constants, constructors, destructor, operators, methods, data

### Include Order
1. Corresponding header (for .cpp files)
2. Project headers (e.g., `#include "base/Log.h"`)
3. Standard library (`<cstdint>`, `<vector>`, etc.)
4. Qt headers (`<QString>`, `<QDateTime>`, etc.)

### Qt Specifics
- Use `Q_SIGNAL`, `Q_SLOT`, `Q_EMIT` instead of `signals`, `slots`, `emit` keywords
- Use `QString` for strings in Qt code
- Use `Q_OBJECT` macro in QObject-derived classes
- Tests use `QTEST_MAIN()` and `QCOMPARE()`

### Error Handling
- Use `BaseException` hierarchy for exceptional conditions
- Override `what()` via `getWhat()` for exception messages
- Use `assert()` for programming errors (debug builds)
- Use `LOG_ERR()`, `LOG_WARN()` for runtime issues
- Use `throw std::invalid_argument()` for invalid function arguments

### Logging
Use the LOG_* macros with double parentheses:
```cpp
LOG_ERR(("Failed to open file: %s", qPrintable(filename)));
LOGC(condition, (LOG_WARN("Warning: %s", message)));
```

Log levels (in priority order): `FATAL`, `ERROR`, `WARNING`, `NOTE`, `INFO`, `DEBUG`, `DEBUG1`, `DEBUG2`

### Mutex/Locking
- Use `std::mutex` with `std::scoped_lock` for RAII locking
- Prefix member mutex with `m_` (e.g., `m_mutex`)
- Use `ArchMutexLock` for architecture-specific mutexes

### Testing
- Test files: `*Tests.cpp` and `*Tests.h` in `src/unittests/<module>/`
- Test class inherits from `QObject`
- Test slots: `initTestCase()`, `cleanupTestCase()`, and test functions
- Use `QCOMPARE()` for assertions
- Test names follow pattern: `void testName()`

### Code Formatting
- Braces: Opening brace on new line for classes/functions, same line for control statements
- Constructor initializers: One per line, aligned on current line
- Pointer/reference asterisks: With type name (`Log*`, not `Log *`)

### Copyright/Licensing
- All files must have SPDX copyright headers
- Run `fsfe/reuse-action` for REUSE compliance check
- License: GPL-2.0-only with OpenSSL exception
