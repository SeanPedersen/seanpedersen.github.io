---
date: '2026-12-26'
icon: "/images/icons/robot.webp"
---
# Agentic Coding: Delete Your Dependencies

Two weeks ago I deleted [ONNX Runtime](https://github.com/microsoft/onnxruntime) and [OpenVINO](https://github.com/openvinotoolkit/openvino) from [Digger Solo](https://digger.so/o), my file explorer with semantic search. They kept 500 MB of RAM busy after the first use. The replacement is about 3,000 lines, written with an agent. It returns the same vectors and keeps nothing in memory between calls. A text query takes 50 to 60 ms instead of 63 to 70 ms.

A year ago this would have been a stupid idea. Nobody writes their own inference engine to save some RAM in a file explorer. But I did not need an inference engine. I needed to run two models. ONNX Runtime has to run every model on every machine for everyone, and I was paying for all of that. This complex tasks now only takes few hours ( and soon only minutes / seconds).

That is what a dependency is: a foreign mind's abstraction, built for a (class of) problem that is not quite yours. We accepted the bad fit because writing our own by hand took months. So is the security risk: every package you pull in can run its code on your machine and so can whoever steals its maintainer's password.

## How to Delete a Library

The library you want to delete is also the best test for its replacement: save its outputs, then let the agent work until the new code matches them. I don't have to trust 3,000 lines of matrix code, only the numbers it is checked against.

Give this to your agent:

```
Find the dependencies in this project that are worth replacing with our own code.

A good candidate:
- costs a lot of RAM or run time (measure it, do not guess)
- is easy to verify: same input, same output
- is used for only a small part of what it can do

Never propose crypto, TLS, databases or parsers for messy real-world formats.

Show me a ranked table: dependency, measured cost, what we use of it,
how to verify a replacement, estimated lines of code. Then stop and let me pick one.

For the one I pick:
1. Record its outputs on real inputs, edge cases included. Save them as test data.
2. Write a test that compares our code to them. Agree on the tolerance with me first.
3. Write the smallest replacement that passes. Add no new dependencies.
4. Benchmark old against new: run time, peak RAM, RAM at rest.
5. Show me the numbers. Remove the old dependency only after I approve.

Never loosen the test or edit the recorded outputs to make it pass.
```

## What I Did Not Delete

Digger Solo still ships [ffmpeg](https://ffmpeg.org/) and [SQLite](https://sqlite.org/). Video formats are decades of broken files and special cases, and I have no saved output that covers them all. Same for a database that must not lose your data. And never write your own crypto.

My line: if I can write down what correct means, the agent can build it. If correct means "survived twenty years of other people's weird input", I keep the library.

I am not done either. Digger Solo's lockfile still lists 883 packages. I picked a few dozen of them, the rest came along for the ride.

## Why Not Rust?

Digger Solo is written in [Rust](/posts/rust), and I would not pick it again for agentic coding.

The language is fine. The compile times are unbearable. An agent works in a loop: edit, compile, test, repeat. Everything depends on how fast that loop spins, and in Rust it mostly waits for the compiler. I already use the [mold](https://github.com/rui314/mold) linker, turned off link-time optimization and split the build into 256 codegen units, all to get from minutes to seconds for a small change. The instructions for my agent still say this:

```
Ask before running any cargo command; builds take minutes.
```

Read that again. I had to tell a coding agent not to compile.

Then there is the `target` directory. One of my Rust projects is sitting on 3.6 GB of build files right now. Give several agents their own checkout, which is how you run them in parallel, and each one builds its own copy.

And cargo makes adding a package so easy that you end up with 883 of them.

## My Stack

**[Python](/posts/python) to find out if an idea works.** It is short, there is a library for everything, and nobody cares about dependencies in code you will throw away.

**Modern [C++](/posts/c-plus-plus) for the real thing, compiled with [FTLC](https://github.com/rysana-os/ftlc).** It builds all of SQLite in one second on my old laptop. GCC takes 68. At that speed the agent can compile after every edit, and the loop is limited by the model again. FTLC also can't link prebuilt libraries, so every dependency has to be compiled from source. I count that as a feature.

**[Safe C](https://github.com/safe-c-project/safe-c) for the borrow checker.** This is what makes leaving Rust possible. It checks a safe subset of C and C++ at compile time and refuses raw `new` / `delete`, pointer math and dangling references. Each error says what to write instead, which is exactly what an agent needs. It can run as a pure checker next to FTLC, without producing any files:

```bash
safec++ -std=c++23 -fsyntax-only -fsafe-c-bounds=proven src/*.cpp
```

So the agent gets Rust's strictness without Rust's build. Safe C is still in alpha, and code you mark `__unsafe` is not checked, so I would also run the tests through Clang with AddressSanitizer before a release.

## Code You Can Check Without Reading It All

The agent writes faster than you can read. So ask for code where you don't have to read everything.

**Pure functions.** Same input, same output, touches nothing else. That is why the trick above works at all: a model is one big pure function, so saved inputs and outputs are a complete test. Push files, network and clock to the edge and most of your program can be checked the same way.

**Actors, once it runs on more than one machine.** [Erlang](/posts/erlang) got this right in the 80s: every process owns its state and only talks through messages. If one breaks, restart it. Agents are terrible at bugs that show up once in a thousand runs, so don't give them shared state to create those with.

Now go look at your lockfile and shrink it.

#coding #AI
