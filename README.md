# cpp-memory-mastery

> **8 progressively scoped projects for mastering manual memory management, RAII, move semantics, smart pointers, pointer arithmetic, cache locality, and struct alignment under C++17–C++23.**

This roadmap is designed for programmers who already know C++ syntax and want to build the deep systems intuition required for compiler engineering, game engine development, or any performance-critical work. Each project is completable in 1–3 days and forces the concept — you cannot abstract your way around it.

---

## Prerequisites

- Comfortable with C++ syntax (classes, templates basics, STL containers)
- Familiar with compilation: `g++` or `clang++` from the command line
- Linux or macOS strongly recommended (for `valgrind`, `perf`, AddressSanitizer)

```bash
# Toolchain used throughout
clang++ -std=c++20 -fsanitize=address,undefined -Wall -Wextra -O2
valgrind --leak-check=full --track-origins=yes ./program
perf stat -e cache-misses,cache-references ./program
```

---

## Roadmap Overview

| # | Project | Level | Core Concepts |
|---|---------|-------|---------------|
| 01 | [Arena Allocator](#01-arena-allocator) | Foundational | Manual memory, stack vs heap, pointer arithmetic |
| 02 | [RAII File & Lock Wrappers](#02-raii-file--lock-wrappers) | Foundational | RAII, `unique_ptr`, custom deleters |
| 03 | [Move-Only String Class](#03-move-only-string-class) | Intermediate | Move semantics, Rule of Five, rvalue references |
| 04 | [Intrusive Linked List](#04-intrusive-linked-list) | Intermediate | Pointer arithmetic, `offsetof`, struct padding |
| 05 | [Shared Reference Counter](#05-shared-reference-counter) | Intermediate | `shared_ptr`, `weak_ptr`, atomic ref counting |
| 06 | [Cache-Aware Matrix Multiplier](#06-cache-aware-matrix-multiplier) | Intermediate | Cache locality, `alignas`, loop ordering |
| 07 | [Struct Layout Analyzer](#07-struct-layout-analyzer) | Intermediate | Struct padding, `alignof`, `static_assert` |
| 08 | [Pool Allocator with RAII Handles](#08-pool-allocator-with-raii-handles) | Advanced | All concepts combined |

---

## Projects

### 01 — Arena Allocator

**Concepts:** Manual memory management · Stack vs. Heap allocation · Pointer Arithmetic

Build a fixed-size memory arena that hands out chunks from a single `malloc`'d block. Implement `reset()`, `alloc<T>()`, and alignment-aware allocation. No `new`/`delete` allowed anywhere.

**Tasks**
- Allocate a 4MB block with `malloc` at startup
- Write `alloc<T>(size_t n)` that bumps a pointer and returns aligned addresses
- Implement `reset()` that drops everything back to base without freeing
- Measure stack vs heap allocation speed with `std::chrono`
- Add bounds checking with custom assertions

**C++ Features:** `alignof` / `alignas` · `std::byte` · `reinterpret_cast` · placement new

> **Key insight:** You will viscerally understand why bump allocation is O(1) and why cache-adjacent objects are fast to traverse.

---

### 02 — RAII File & Lock Wrappers

**Concepts:** RAII · Smart Pointers (`unique_ptr`) · Manual memory management

Implement `FileHandle` and `MutexGuard` from scratch using RAII principles — no `std::fstream`, no `std::lock_guard`. Then refactor using `std::unique_ptr` with custom deleters.

**Tasks**
- Write `FileHandle` that opens with `fopen` and closes in its destructor
- Write `MutexGuard` wrapping `pthread_mutex_t`
- Demonstrate the double-free bug without RAII, then show RAII fixes it
- Refactor `FileHandle` to use `unique_ptr<FILE, decltype(&fclose)>`
- Test exception-safety: throw inside a guarded scope and confirm cleanup

**C++ Features:** Custom deleters · `= delete` on copy · `noexcept` · `[[nodiscard]]`

> **Key insight:** You'll understand *why* `unique_ptr` exists — it's not magic, it's RAII with move semantics baked in.

---

### 03 — Move-Only String Class

**Concepts:** Move Semantics (rvalue references) · Manual memory management · RAII

Re-implement a heap-allocated string class with the **Rule of Five**. Make it move-only initially, then add copy semantics to see the cost.

**Tasks**
- Implement constructor, destructor, copy constructor, copy assignment, move constructor, move assignment
- Verify with `valgrind` or AddressSanitizer that no leaks occur
- Add a move-only mode with `= delete` on copy operations
- Benchmark `std::vector<YourString>` `push_back` vs `emplace_back`
- Implement `operator+` using move semantics to avoid extra allocation

**C++ Features:** `std::move` · `std::forward` · `noexcept(noexcept(...))` · Rule of Five

> **Key insight:** The moment you see a "moved-from" object and understand its valid-but-unspecified state, move semantics will click permanently.

---

### 04 — Intrusive Linked List

**Concepts:** Pointer Arithmetic · Struct Padding/Alignment · Cache Locality

Build an intrusive doubly-linked list where nodes embed their `next`/`prev` pointers inside the data struct (like the Linux kernel's `list_head`). Use `offsetof()` and pointer arithmetic to navigate.

**Tasks**
- Define `ListNode<T>` using `offsetof` to recover `T*` from a node pointer
- Implement insert, remove, and iteration without any heap allocation per node
- Use `static_assert` with `offsetof` to verify layout assumptions
- Compare cache performance: intrusive list vs `std::list` using `perf` or `rdtsc`
- Add struct padding inspection with `__attribute__((packed))` vs default layout

**C++ Features:** `offsetof` · `std::bit_cast` (C++20) · `alignas` · `static_assert`

> **Key insight:** `offsetof` teaches you that a struct's members are just offsets — a pointer is just a number, and arithmetic on it is geometry.

---

### 05 — Shared Reference Counter

**Concepts:** Smart Pointers (`shared_ptr`, `weak_ptr`) · Manual memory management · RAII

Implement your own `SharedPtr<T>` from scratch: a control block with ref count + weak count, atomic increments, and correct destruction order. Then profile against `std::shared_ptr`.

**Tasks**
- Build `ControlBlock` with `std::atomic<int>` strong and weak counts
- Implement `make_shared`-style single allocation (object + control block together)
- Implement `WeakPtr<T>` that checks if the object is still alive before locking
- Demonstrate the cyclic reference memory leak, then fix it with `weak_ptr`
- Benchmark: raw pointer vs `unique_ptr` vs `shared_ptr` in a tight loop

**C++ Features:** `std::atomic` · `std::enable_shared_from_this` · `std::make_shared` vs `new` · `memory_order`

> **Key insight:** Once you've written the control block yourself, `shared_ptr` is never mysterious again and you'll immediately spot misuse patterns in real codebases.

---

### 06 — Cache-Aware Matrix Multiplier

**Concepts:** Cache Locality · Struct Padding/Alignment · Pointer Arithmetic

Implement NxN matrix multiplication three ways: naive `ijk`, cache-friendly `ikj`, and a tiled/blocked version. Measure L1/L2 cache miss rates.

**Tasks**
- Implement naive row-major matrix multiply and time it
- Swap loop order to `ikj` and measure speedup (typically 3–10× for large N)
- Implement blocked (tiled) multiply with configurable `TILE_SIZE`
- Use `alignas(64)` on matrix data to ensure cache-line alignment
- Add `perf stat` output or manual `rdtsc` cycle counting to quantify cache behavior

**C++ Features:** `alignas(64)` · `std::span` (C++20) · `__builtin_expect` · `restrict`

> **Key insight:** The same algorithm, 10× slower, because of memory access patterns. Cache locality stops being abstract and becomes measurable.

---

### 07 — Struct Layout Analyzer

**Concepts:** Struct Padding/Alignment · Cache Locality · Pointer Arithmetic

Build a compile-time and runtime tool that reports the size, alignment, and padding of arbitrary structs. Use it to redesign data structures for minimum footprint.

**Tasks**
- Write a macro/template that prints `offsetof` each field and total `sizeof`
- Show before/after padding when you reorder fields (large-to-small)
- Use `static_assert` to enforce layout contracts in production code
- Demonstrate `std::is_standard_layout` and `std::is_trivially_copyable`
- Apply `__attribute__((packed))` and measure the misaligned access penalty

**C++ Features:** `offsetof` · `std::is_standard_layout` · `alignof` · `std::bit_cast` (C++20) · `std::byteswap` (C++23)

> **Key insight:** You'll start automatically thinking about field order when writing any struct — a habit with real performance impact in hot data paths.

---

### 08 — Pool Allocator with RAII Handles *(Capstone)*

**Concepts:** All prior concepts combined

Build a typed object pool: a fixed-size free-list allocator that issues RAII handles (like `unique_ptr`) to objects of type `T`. Objects are cache-line aligned. Full C++17–C++23 feature usage.

**Tasks**
- Allocate a pool of N objects of type `T` at startup, all cache-line aligned
- Implement a free-list using a `union` of `T` and a `next` pointer (in-place)
- Return `PoolHandle<T>` (a move-only RAII wrapper) from `acquire()`
- On `PoolHandle` destruction, return the slot to the free-list
- Add `std::optional<PoolHandle<T>>` for fallback when pool is exhausted
- Stress-test with `std::jthread` (C++20) for thread-safety verification

**C++ Features:** `std::jthread` (C++20) · `std::optional` · Concepts (C++20) · `std::construct_at` / `std::destroy_at` · `std::expected` (C++23)

> **Key insight:** This is what game engines, databases, and OS kernels actually do. Every concept you studied earns its place here.

---

## Validation Tools

Use these throughout every project:

```bash
# Memory errors and leaks
clang++ -fsanitize=address,undefined ...
valgrind --leak-check=full --track-origins=yes ./program

# Cache performance
perf stat -e cache-misses,cache-references,instructions ./program

# Struct layout inspection
pahole -C StructName ./program          # requires dwarves package
size ./program                          # section sizes
objdump -d ./program | less             # disassembly
```

---

## Recommended Build Config

```cmake
cmake_minimum_required(VERSION 3.20)
project(cpp-memory-mastery CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_compile_options(
  -Wall -Wextra -Wpedantic
  -fsanitize=address,undefined
  -fno-omit-frame-pointer
  -O2
)

add_link_options(-fsanitize=address,undefined)
```

---

## What Comes Next

These 8 projects give you the memory and performance foundation for:

- **Compiler engineering** — write a lexer, recursive-descent parser, and arena-allocated AST; then target LLVM IR
- **LLVM/Clang contribution** — the codebase uses bump-pointer arenas, intrusive lists, and pool allocators directly
- **Game engine development** — entity-component systems, custom allocators, SIMD-friendly data layout
- **Operating systems** — kernel allocators, slab allocators, page management

To continue after this roadmap, pick up:
- *Effective Modern C++* — Scott Meyers
- *C++ Move Semantics — The Complete Guide* — Nicolai Josuttis
- *Computer Systems: A Programmer's Perspective* (CS:APP) — Bryant & O'Hallaron

---

## Standard Target

| Item | Value |
|------|-------|
| Primary standard | C++20 |
| Stretch features | C++23 (`std::expected`, `std::byteswap`, `std::print`) |
| Compiler minimum | GCC 12+ or Clang 15+ |
| Recommended order | Sequential 01 → 08 |
| Time per project | 1–3 days |

---

*Built as a self-study roadmap toward compiler engineering and systems programming.*
