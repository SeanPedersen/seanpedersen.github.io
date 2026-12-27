---
date: '2026-12-26'
icon: "/images/icons/cpp.svg"
---
# C++

Just some notes on how to write fast, modern C++ and keep the build fast too. C++ gives you direct control over memory layout and CPU instructions, and most performance libraries offer a C or C++ interface. The price is a huge language, slow compilers and memory bugs that [Rust](/posts/rust) rules out by default. Modern C++ (C++20 and C++23) and good tools remove a lot of that pain.

## General Tips

- Keep functions pure (no side effects) if possible
- Use early returns in functions to avoid deep nesting
- Let objects own their resources ([RAII](https://en.wikipedia.org/wiki/Resource_acquisition_is_initialization)): use `std::vector` and `std::unique_ptr`, not raw `new` / `delete`
- Pass views, not copies: [std::span](https://en.cppreference.com/w/cpp/container/span) for arrays and `std::string_view` for text. A view must never outlive its data.
- Use [std::expected](https://en.cppreference.com/w/cpp/utility/expected) (C++23) for errors the caller should handle
- Use [std::mdspan](https://en.cppreference.com/w/cpp/container/mdspan) (C++23) for matrices instead of manual index math
- Use `constexpr` to compute tables at compile time
- Turn on warnings: `-Wall -Wextra`
- Read the [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)

```cpp
#include <charconv>
#include <expected>
#include <string_view>
#include <system_error>

std::expected<int, std::errc> parse_port(std::string_view text) {
  int port = 0;
  const auto [end, error] = std::from_chars(text.data(), text.data() + text.size(), port);
  if (error != std::errc{}) return std::unexpected(error);
  if (end != text.data() + text.size()) return std::unexpected(std::errc::invalid_argument);
  if (port < 1 || port > 65535) return std::unexpected(std::errc::result_out_of_range);
  return port;
}
```

## Tooling

- Build: [CMake](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html) (use presets) with [Ninja](https://ninja-build.org/)
- Compiler cache: [ccache](https://ccache.dev/)
- Linker: [mold](https://github.com/rui314/mold)
- Packages: [CPM.cmake](https://github.com/cpm-cmake/CPM.cmake) (small projects) or [vcpkg](https://vcpkg.io/) (many dependencies)
- Editor support: [clangd](https://clangd.llvm.org/)
- Linter: [clang-tidy](https://clang.llvm.org/extra/clang-tidy/)
- Tests: [Catch2](https://github.com/catchorg/Catch2)
- Benchmarks: [Google Benchmark](https://github.com/google/benchmark)
- Look at the generated assembly: [Compiler Explorer](https://godbolt.org/)

## Fast Builds

Start with ccache and Ninja. They need no code changes:

```bash
cmake -S . -B build/dev -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_COMPILER_LAUNCHER=ccache \
  -DCMAKE_EXE_LINKER_FLAGS=-fuse-ld=mold
cmake --build build/dev
```

On one [TieredQ](/posts/tieredq) source file, ccache cut a repeated compile from 1.3 s to 0.008 s. It only helps when the input has not changed, for example after a clean build or a branch switch. The file you just edited still needs a full compile.

Measure before you try anything else. Compare `-fsyntax-only` with a full compile:

- **Parsing takes most of the time:** include fewer headers, or try a [precompiled header](https://en.wikipedia.org/wiki/Precompiled_header).
- **Optimization takes most of the time:** faster parsing will not save you. Split the file or cut repeated template and inlined code.

The slowest TieredQ file I checked spent only 18% of its compile time on parsing, so a precompiled header would do little there. [ClangBuildAnalyzer](https://github.com/aras-p/ClangBuildAnalyzer) shows which headers and templates cost the most.

### FTLC

[FTLC](https://github.com/rysana-os/ftlc) (Faster Than Light Compiler) by Rysana is a new C and C++ compiler. It goes from source to executable in one process, without separate assembler and linker steps. Rysana claims 405x faster builds than GCC 16 at `-O3`, as a geometric mean over its benchmarks.

I tried version 0.4.22 in a container on an old laptop CPU (i7-8550U), with `-O3 -march=haswell` for every compiler. These are the best build times of two or three runs, from a single compiler command:

| Program | GCC 16.2 | Clang 23.1 | FTLC | FTLC (1 thread) |
|---|---|---|---|---|
| SQLite | 68 s | 23 s | 1.0 s | - |
| LZ4 | 18.5 s | 4.3 s | 0.15 s | 0.32 s |
| Lua 5.4 | 10.5 s | 4.0 s | 0.26 s | 0.49 s |
| TieredQ id lists | 2.8 s | 2.5 s | 0.04 s | - |
| smallpt | 0.61 s | 0.33 s | 0.03 s | 0.03 s |

That is 23x to 128x faster than GCC and 13x to 58x faster than Clang. GCC and Clang used one thread, so a parallel build would narrow the gap for programs with many files.

The programs also run at about the same speed (best of two rounds):

| Benchmark | GCC | Clang | FTLC |
|---|---|---|---|
| Lua: recursive Fibonacci | 69 ms | 64 ms | 64 ms |
| Lua: fill and sort a table | 439 ms | 474 ms | 381 ms |
| Lua: string work | 208 ms | 225 ms | 144 ms |
| LZ4: compress | 406 MB/s | 410 MB/s | 412 MB/s |
| smallpt: render | 4.2 s | 4.5 s | 4.4 s |

FTLC was not always the winner. A plain loop over 8-bit vectors took 1.7 ms, against 1.2 ms with GCC. Its `std::sort` was 8x faster on a million integers.

FTLC also works with ccache and [sccache](https://github.com/mozilla/sccache) when you compile file by file (`-c`), and it has its own cache (`--cache`). With builds this fast, a cache saves little: about 0.02 s on the TieredQ file I tried.

FTLC also has [plugins](https://github.com/rysana-os/ftlc/blob/master/docs/plugins.md): C++ files that run inside the compiler and add to the language. The included ones load JSON, CSV and TOML files into typed constants, turn SQL tables into structs and compile regex patterns at build time. A plugin can also add its own attributes, much like a derive macro in [Rust](/posts/rust). To test this I wrote a 12-line plugin for version 0.4.25: put `[[layout::soa]]` on a struct `Item` and it generates `ItemSoa`, a [struct of arrays](https://en.wikipedia.org/wiki/AoS_and_SoA) with one `std::vector` per field. It worked, but attributes are not in the docs yet, so I had to read the source. Plugins are experimental, you must build your own copy of the compiler to use them (about 30 seconds), and code that relies on them no longer compiles with GCC or Clang.

Rysana has also shown [Adder](https://vimeo.com/1257948037), a tool that compiles unmodified [Python](/posts/python) and is claimed to run eight real packages 11x to 37x faster than CPython. So far I have only found a demo video and no public code, so I could not test it.

The catch is [what it leaves out](https://github.com/rysana-os/ftlc/blob/master/docs/differences.md): no OpenMP, no shared libraries and no linking against prebuilt ones. Every dependency must be compiled from source. That rules out my own TieredQ library, which needs OpenMP and OpenBLAS. For self-contained programs it is well worth a try.

## Memory Safety

- Run tests with [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) and UBSan: `-fsanitize=address,undefined`
- Turn on standard library checks: [libc++ hardening](https://libcxx.llvm.org/Hardening.html), or `-D_GLIBCXX_ASSERTIONS` for libstdc++. Google measured an average cost of [0.30%](https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html) for libc++ hardening across its services.

Do not trust a program just because it runs. While testing FTLC I wrote a benchmark that read from a deleted object. The FTLC build printed the right result, while the GCC and Clang builds crashed. AddressSanitizer found the exact line.

### Safe C

[Safe C](https://github.com/safe-c-project/safe-c) checks a safe subset of C and C++ at compile time. It is built on Clang and brings a borrow checker much like the one in [Rust](/posts/rust). It refuses raw `new` / `delete`, pointer math and dangling references.

You can adopt it one file at a time:

- **As a checker:** run it next to your normal compiler. It writes no files.
- **As a compiler:** it also adds bounds checks at run time where it cannot prove an index is safe. The project reports 0% to 9% overhead in its own ports.

It is still in alpha, but it could be a cheaper way to a safer codebase than a full rewrite in Rust. I have not tested it yet.

## Performance

Profile first ([perf](https://perfwiki.github.io/main/) with [Hotspot](https://github.com/KDAB/hotspot) as GUI), then work through this list:

1. **Pick a better algorithm.** See my [optimization battle report](/posts/optimizing-algorithms).
2. **Fix the memory layout.** Reading from RAM is far slower than reading from cache. Keep data that you use together close together ([locality](https://en.wikipedia.org/wiki/Locality_of_reference)) and prefer flat arrays over linked nodes.
3. **Allocate less.** Call `reserve()` and reuse buffers in hot loops.
4. **Use [SIMD](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data).** Let the compiler vectorize simple loops, then try [Highway](https://github.com/google/highway) for portable SIMD code.
5. **Use more threads.** Watch out for [false sharing](https://en.wikipedia.org/wiki/False_sharing), where threads write to different variables in the same cache line.

A common layout change is to turn an array of structs into a struct of arrays:

```cpp
#include <vector>

// Summing the prices also loads every name and id into the cache
struct Item { char name[48]; long id; float price; };
using ItemsSlow = std::vector<Item>;

// Summing the prices only touches prices
struct ItemsFast {
  std::vector<char> names;
  std::vector<long> ids;
  std::vector<float> prices;
};
```

Compiler flags:

- `-O3` for hot code. Compare it with `-O2`, since it is not always faster.
- `-march=native` if the program only runs on the machine that built it
- `-flto` ([link-time optimization](https://en.wikipedia.org/wiki/Interprocedural_optimization)) lets the compiler inline across files, but slows down the build
- `-ffast-math` changes numeric results and breaks NaN checks. Avoid it as a global flag.

## Libraries

- [fmt](https://github.com/fmtlib/fmt): string formatting (or [std::print](https://en.cppreference.com/w/cpp/io/print) in C++23)
- [spdlog](https://github.com/gabime/spdlog): logging
- [CLI11](https://github.com/CLIUtils/CLI11): command line parser
- [simdjson](https://github.com/simdjson/simdjson): very fast JSON parser
- [Boost.Unordered](https://github.com/boostorg/unordered): fast flat hash maps
- [oneTBB](https://github.com/uxlfoundation/oneTBB): parallel loops and task scheduling
- [nanobind](https://github.com/wjakob/nanobind): small and fast bindings for [Python](/posts/python)
- [Dear ImGui](https://github.com/ocornut/imgui): simple GUI for tools

## References

1. [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
2. [Agner Fog: Software optimization resources](https://www.agner.org/optimize/)
3. [Google: Retrofitting spatial safety to hundreds of millions of lines of C++](https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html)
4. [FTLC: C and C++ compiler by Rysana](https://rysana.com/ftlc)
5. [How FTLC differs from GCC and Clang](https://github.com/rysana-os/ftlc/blob/master/docs/differences.md)
6. [Safe C: Memory safe C and C++](https://github.com/safe-c-project/safe-c)

#coding
