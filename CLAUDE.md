# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Project Overview

This is a C++ learning repository created for Spring 2026. The project is a collaborative effort to learn C++ alongside Jeremy, who is enrolled in a C++ course. The focus is on educational exercises, course material, and hands-on practice.

**Current state:** Early inception. Only a README exists. No source code, build system, or tests have been added yet.

## Intended Repository Structure

As the project grows, organize code as follows:

```
my-cpp-learning/
├── CLAUDE.md               # This file
├── README.md               # Project overview
├── .gitignore              # C++ build artifact exclusions
├── CMakeLists.txt          # Build system (CMake preferred)
├── src/                    # Source files (.cpp)
├── include/                # Header files (.h / .hpp)
├── exercises/              # Standalone exercises per topic
│   ├── basics/
│   ├── oop/
│   ├── templates/
│   └── stl/
├── projects/               # Larger mini-projects
└── tests/                  # Unit tests (Google Test or Catch2)
```

## Build System

**Preferred: CMake**

When a build system is introduced, use CMake with a minimum version of 3.16 and target C++17.

Typical workflow:
```bash
mkdir build && cd build
cmake ..
make
```

If a Makefile is used instead, the standard targets should be:
- `make` or `make all` — build everything
- `make clean` — remove build artifacts
- `make test` — run tests

## C++ Conventions

### Language Standard
- Default to **C++17** unless a specific exercise requires an earlier/later standard.
- Avoid C++20 features unless explicitly learning them.

### Code Style
- Indent with **4 spaces** (no tabs).
- Opening braces on the **same line** as the control statement (K&R / Stroustrup style).
- Use `snake_case` for variables and functions; `PascalCase` for classes and structs.
- Keep lines under **100 characters**.
- Prefer `#pragma once` over include guards.

```cpp
// Good
class StudentRecord {
public:
    void print_record() const;

private:
    std::string name_;
    int grade_;
};

// Good
void print_record() {
    if (condition) {
        do_something();
    }
}
```

### Includes
- Standard library headers before project headers.
- Always include what you use — do not rely on transitive includes.

```cpp
#include <iostream>
#include <string>
#include <vector>

#include "my_header.h"
```

### Memory Management
- Prefer **RAII** and smart pointers (`std::unique_ptr`, `std::shared_ptr`) over raw `new`/`delete`.
- Avoid raw owning pointers. Raw non-owning pointers (observers) are acceptable.

### Naming
| Entity       | Convention     | Example              |
|--------------|---------------|----------------------|
| Variable     | snake_case     | `student_count`      |
| Function     | snake_case     | `calculate_average`  |
| Class/Struct | PascalCase     | `StudentRecord`      |
| Constant     | UPPER_SNAKE    | `MAX_STUDENTS`       |
| Namespace    | snake_case     | `course_utils`       |
| File (src)   | snake_case.cpp | `student_record.cpp` |
| File (hdr)   | snake_case.h   | `student_record.h`   |

## Git Workflow

### Branch Naming
- Feature/exercise branches: `feature/<topic>` (e.g., `feature/oop-basics`)
- Fix branches: `fix/<description>`
- Claude-created branches follow the pattern: `claude/<task-id>`

### Commit Messages
Write short, imperative commit messages:
```
Add exercise for inheritance and virtual functions
Fix off-by-one error in array iteration example
Set up CMake build for oop chapter
```

### What to Ignore
A `.gitignore` should exclude at minimum:
```
# Build artifacts
build/
*.o
*.out
*.exe
a.out

# IDE files
.vscode/
.idea/
*.user

# OS files
.DS_Store
Thumbs.db
```

## Working with Exercises

Each exercise should:
1. Be self-contained in its own file or subdirectory.
2. Include a comment at the top describing the topic and learning goal.
3. Compile cleanly with no warnings (`-Wall -Wextra -Wpedantic`).
4. Have a `main()` that demonstrates the concept with simple output.

Example header comment:
```cpp
// Topic: Polymorphism and Virtual Functions
// Goal: Demonstrate runtime dispatch through a base class pointer
// Standard: C++17
```

## Compiler Flags

Always compile with warnings enabled during development:
```bash
g++ -std=c++17 -Wall -Wextra -Wpedantic -o output source.cpp
```

Or with Clang:
```bash
clang++ -std=c++17 -Wall -Wextra -Wpedantic -o output source.cpp
```

## Testing

If tests are added, prefer **Google Test** or **Catch2**. Run tests before committing any exercise that includes a test file.

## Key Reminders for AI Assistants

- This is a **learning repository** — prioritize clarity and readability over cleverness.
- Add explanatory comments when introducing a new concept.
- Do not over-engineer. Exercises should be focused and minimal.
- When adding new files, respect the directory structure above.
- Always ensure code compiles without warnings.
- Avoid third-party libraries unless the exercise specifically requires one.
- When unsure about the learner's current topic, check the `exercises/` directory for context.
