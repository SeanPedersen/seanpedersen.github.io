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

With GCC or Clang, start with ccache and Ninja. They need no code changes (for FTLC, [see below](#ftlc)):

```bash
cmake -S . -B build/dev -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_COMPILER_LAUNCHER=ccache \
  -DCMAKE_EXE_LINKER_FLAGS=-fuse-ld=mold
cmake --build build/dev
```

On one [TieredQ](/posts/tieredq) source file, ccache cut a repeated compile from 1.3 s to 0.008 s. It only helps when the input has not changed, for example after a clean build or a branch switch.

Measure before you try anything else. Compare `-fsyntax-only` with a full compile:

- **Parsing takes most of the time:** include fewer headers, or try a [precompiled header](https://en.wikipedia.org/wiki/Precompiled_header).
- **Optimization takes most of the time:** faster parsing will not save you. Split the file or cut repeated template and inlined code.

[ClangBuildAnalyzer](https://github.com/aras-p/ClangBuildAnalyzer) shows which headers and templates cost the most.

### FTLC

[FTLC](https://github.com/rysana-os/ftlc) (Faster Than Light Compiler) by Rysana is a new C and C++ compiler, released on December 25, 2026. It goes from source to executable in one process, without separate assembler and linker steps.

- **Use it** for small, self-contained programs on Linux, where a full build takes about a second.
- **Stay with GCC or Clang** for large programs, or if you need OpenMP, shared libraries or prebuilt ones. FTLC [supports none of these](https://github.com/rysana-os/ftlc/blob/master/docs/differences.md) and compiles every dependency from source.
- **Pin the version**, and keep the code building with GCC or Clang too. You need them for AddressSanitizer and as a fallback: version 0.5.5 broke the build of [Marko](https://github.com/SeanPedersen/Marko), my Markdown editor, with a [known bug](https://github.com/rysana-os/ftlc/issues/1082).

I tried version 0.4.22 on an old laptop CPU (i7-8550U), with `-O3 -march=haswell` for every compiler. These are the best build times of two or three runs:

| Program | GCC 16.2 | Clang 23.1 | FTLC |
|---|---|---|---|
| SQLite | 68 s | 23 s | 1.0 s |
| LZ4 | 18.5 s | 4.3 s | 0.15 s |
| Lua 5.4 | 10.5 s | 4.0 s | 0.26 s |
| TieredQ id lists | 2.8 s | 2.5 s | 0.04 s |
| smallpt | 0.61 s | 0.33 s | 0.03 s |

GCC and Clang used one thread, while FTLC used several. Limited to one thread, it took about twice as long for LZ4 and Lua. The Lua, LZ4 and smallpt builds ran about as fast as with GCC, from 5% slower to 31% faster. A plain loop over 8-bit vectors was slower: 1.7 ms, against 1.2 ms with GCC.

**Skip ccache and Ninja with FTLC.** Its object files [hold the source text](https://github.com/rysana-os/ftlc/blob/master/docs/command-line.md), so the real work happens at the link, which ccache does not cache. Pass all source files to one command and add `--cache` instead. With version 0.5.5, Marko (77 files, 25k lines) builds in 1.2 s, and in 0.8 s after editing one file.

So a small edit costs almost as much as a full build, which hurts in large programs. In a [draft pull request for Bitcoin Core](https://github.com/bitcoin/bitcoin/pull/37351), a clean build took 5 minutes with FTLC and 18 with GCC. After a change to one `.cpp` file, FTLC needed 4 minutes and GCC 37 seconds. FTLC also used 7 GB of RAM, against 1.5 GB per GCC process.

#### Plugins

FTLC [plugins](https://github.com/rysana-os/ftlc/blob/master/docs/plugins.md) are C++ files that run inside the compiler. They are experimental, and you must build your own copy of the compiler to use them (about 30 seconds).

- **Extend the language:** the included plugins load JSON, CSV and TOML files into typed constants, turn SQL tables into structs and compile regex patterns at build time. Code that uses them no longer compiles with GCC or Clang.
- **Inspect your code:** a plugin can also just read the program and report what it finds, so your code still compiles everywhere. A coding agent can write such a check for a single problem.

[KRAMPUS](https://github.com/chadbrewbaker/krampus) is a good example of the second kind. It warns about copies without a limit (`strcpy`), stack memory of a computed size (`alloca`), recursion and ignored results of calls like `fclose`. It can also check assembly, where the [z3](https://github.com/Z3Prover/z3) solver tries to prove that each function's memory use is bounded. According to its author, it found places where GCC's `gcov`, zsh and Lean silently lose data on a full disk. Expect to sort through many warnings: GCC had 681, with one confirmed bug so far. It does not find buffer overruns or use after free, so you still need AddressSanitizer. I have not tested it yet.

You can start without a plugin: `ftlc --facts=facts.json` lists for every function whether it may allocate, which calls were not inlined and which loops were not vectorized, and why. Profile first and only look at the entries for your hot path, since it flagged 743 of Marko's 1,014 functions for allocations.

## Memory Safety

- Run tests with [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) and UBSan: `-fsanitize=address,undefined` (GCC or Clang, since FTLC only has UBSan)
- Turn on standard library checks: [libc++ hardening](https://libcxx.llvm.org/Hardening.html), or `-D_GLIBCXX_ASSERTIONS` for libstdc++. Google measured an average cost of [0.30%](https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html) for libc++ hardening across its services.

Do not trust a program just because it runs. While testing FTLC I wrote a benchmark that read from a deleted object. The FTLC build printed the right result, while the GCC and Clang builds crashed. AddressSanitizer found the exact line.

### Safe C

[Safe C](https://github.com/safe-c-project/safe-c) checks a safe subset of C and C++ at compile time. It is built on Clang and brings a borrow checker much like the one in [Rust](/posts/rust). It refuses raw `new` / `delete`, pointer math and dangling references.

You can adopt it one file at a time:

- **As a checker:** run it next to your normal compiler. It writes no files.
- **As a compiler:** it also adds bounds checks at run time where it cannot prove an index is safe. The project reports 0% to 9% overhead in its own ports.

It is still in alpha and I have not tested it yet, but it could be cheaper than a full rewrite in Rust.

[Fil-C](https://github.com/pizlonator/fil-c) takes the other route and checks every memory access at run time, often with no code changes. But its [manifesto](https://github.com/pizlonator/fil-c/blob/deluge/Manifesto.md) reports programs running about 1.5x to 4x slower than normal C. That is too much overhead for me.

## Performance

Profile first ([perf](https://perfwiki.github.io/main/) with [Hotspot](https://github.com/KDAB/hotspot) as GUI), then work through this list:

1. **Pick a better algorithm.** See my [optimization battle report](/posts/optimizing-algorithms).
2. **Fix the memory layout.** Reading from RAM is far slower than reading from cache. Keep data that you use together close together ([locality](https://en.wikipedia.org/wiki/Locality_of_reference)) and prefer flat arrays over linked nodes.
3. **Allocate less.** Call `reserve()` and reuse buffers in hot loops. [FTLC](#ftlc) can show you which functions allocate.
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
5. [KRAMPUS: Software analysis plugin for FTLC](https://github.com/chadbrewbaker/krampus)
6. [Safe C: Memory safe C and C++](https://github.com/safe-c-project/safe-c)

#coding
