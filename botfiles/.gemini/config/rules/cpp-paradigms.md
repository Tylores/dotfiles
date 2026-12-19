---
trigger: glob
globs: "*.cpp, *.hpp, *.cc, *.h, *.cxx, *.ixx, CMakeLists.txt, *.cmake"
description: "Modern C++ (C++17/20/23) personal defaults, target-based CMake, and verification commands."
---

# C++ Rules

* **Target standard:** Modern C++ (C++17/20/23). Prefer Rule of Zero, RAII ownership (`std::unique_ptr`, `std::scoped_lock`), `std::string_view`, and `std::array`/`std::vector`.
* **Banned patterns:** No raw `malloc`/`free`/`new`/`delete` outside dedicated RAII wrappers, no `using namespace` in header global scope, no C-style casts, and no `#define` macros for constants or functions (use `constexpr`).
* **CMake:** Use target-based commands only (`target_link_libraries`, `target_include_directories`, `target_compile_options`) with `-Wall -Wextra -Wpedantic -Wconversion`.
* **Verification:** Before declaring done, build cleanly (`cmake --build build`), run `ctest --test-dir build`, and run `clang-tidy -p build/` (plus sanitizers if configured).
