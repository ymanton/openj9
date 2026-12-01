---
type: guide
title: OpenJ9 Quickstart
description: Task-routing map for the Eclipse OpenJ9 repository - what it is, how the tree is organized, and which wiki page to read first for build, startup, VM core, JIT, GC, shared classes cache, class library, diagnostics and testing work.
tags: [quickstart, overview, navigation, openj9, jvm]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-d1295a5cc0fcdccd607a95c7
    resource: repo://runtime/CMakeLists.txt
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# OpenJ9 Quickstart

Eclipse OpenJ9 is an independent implementation of the Java Virtual Machine. It is combined with the Java class libraries from OpenJDK to form a complete JDK (see [`README.md`](../README.md)). Much of the runtime is built on the Eclipse OMR project, which provides the port library, thread library, GC framework and compiler framework. This repository holds the OpenJ9-specific VM, compiler, class library glue, tooling and tests. OMR itself is **not checked in here**. [`runtime/CMakeLists.txt`](../runtime/CMakeLists.txt) pulls it in with `add_subdirectory("${J9VM_OMR_DIR}" omr)`, so a build supplies it from outside.

<!-- openwiki: broken internal link [../doc] file "../doc" does not exist. Fix the href or restore the target, then delete this comment. -->
This wiki is generated context for working in the repository. The source, tests and in-tree docs under [`doc/`](../doc) are authoritative.

## Top-level map

| Path | What lives there |
|---|---|
<!-- openwiki: broken internal link [../runtime] file "../runtime" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`runtime/`](../runtime) | The native VM and all runtime components: `vm`, `j9vm`, `redirector`, `compiler`, GC (`gc_*`, `gc_modron_*`), `shared*`, `port`, `thread`, `jvmti`, `rastrace`, `rasdump`, `bcutil`, `bcverify` and more. |
<!-- openwiki: broken internal link [../jcl] file "../jcl" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../runtime/jcl] file "../runtime/jcl" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`jcl/`](../jcl) | Java-side class library sources (OpenJ9 modules and OpenJDK overrides), plus [`runtime/jcl`](../runtime/jcl) with the native side. |
<!-- openwiki: broken internal link [../debugtools] file "../debugtools" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`debugtools/`](../debugtools) | DDR and DTFJ post-mortem tooling. |
<!-- openwiki: broken internal link [../sourcetools] file "../sourcetools" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`sourcetools/`](../sourcetools) | Generators such as UMA, and the build-time tools that produce headers and tables. |
<!-- openwiki: broken internal link [../buildenv] file "../buildenv" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`buildenv/`](../buildenv) | CI, Docker and build environment files. |
<!-- openwiki: broken internal link [../test] file "../test" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`test/`](../test) | The AQA/TKG test setup and the functional test suites. |
<!-- openwiki: broken internal link [../doc] file "../doc" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`doc/`](../doc) | Build instructions, compiler design notes, diagnostics guides and feature notes. |
<!-- openwiki: broken internal link [../cdsadapter] file "../cdsadapter" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`cdsadapter/`](../cdsadapter) | A small, largely historical bundle for Equinox class data sharing. |

## Which page do I read?

### Orientation

- **First look at the repo, component boundaries, OMR vs OpenJ9** → [Repository Overview and Component Map](architecture/repository-overview.md)
- **Build the project, configuration options, CMake vs UMA, generated code** → [Build System](build/build-system.md)
- **Run or write tests, playlists, native unit tests** → [Testing Framework](testing/test-framework.md)

### Virtual machine core

- **How the JVM boots and shuts down, init stages, `J9VMDllMain`, phases, option parsing** → [JVM Initialization Stages, Phases and Shutdown](vm/jvm-startup-and-shutdown.md)
- **Bytecode interpreter, send targets, JNI natives, VM access** → [Bytecode Interpreter, Method Dispatch and VM Access](vm/interpreter-and-execution-core.md)
- **Class loading, verification, ROM and RAM classes** → [Class Loading, Verification and ROM/RAM Classes](vm/class-loading-and-rom-ram-classes.md)
- **Method handles, value types, continuations, foreign linker** → [Method Handles, Value Types, Continuations and Foreign Linker Support](vm/invokedynamic-valuetypes-and-foreign-linker.md)
- **Shared classes cache (`-Xshareclasses`), cache layout, cache options** → [Shared Classes Cache](vm/shared-classes-cache.md)
- **CRIU checkpoint and restore, VM snapshots** → [CRIU Checkpoint/Restore and VM Snapshots](vm/checkpoint-restore-criu.md)

### Compiler

- **How the JIT is structured, IL, optimizer, code generators** → [JIT Compiler Architecture](jit/jit-compiler-architecture.md)
- **What gets compiled and when, options, profiling** → [JIT Compilation Control, Options and Profiling](jit/jit-compilation-control.md)
- **AOT code, relocations, symbol validation** → [AOT Compilation, Relocations and Symbol Validation](jit/aot-compilation-and-relocation.md)
- **Remote compilation** → [JITServer](jit/jitserver.md)

### Memory and platform

- **Heap, collectors, allocation** → [Garbage Collection](gc/garbage-collection.md)
- **OS and hardware abstraction, threads, signals, per-platform sources** → [Port and Thread Libraries, Platform Support](platform/port-and-thread-libraries.md)

### Class library and diagnostics

- **Java class library natives, OpenJ9-specific modules** → [Java Class Library Integration](jcl/java-class-library-integration.md)
- **VM hooks, events, JVMTI, JNI checking, management** → [VM Hook Interfaces, JVMTI, JNI Checking and Management](diagnostics/hooks-events-and-jvmti.md)
- **Trace engine, tracepoints, RAS** → [Tracing, Tracepoints and RAS](diagnostics/tracing-and-tracepoints.md)
- **Dumps, DDR and DTFJ** → [Dumps, DDR and DTFJ Analysis](diagnostics/dtfj-ddr-and-dump-analysis.md)

## Conventions and warnings

- Source and tests win over any wiki statement. Check consequential details in the code before relying on a summary.
- Many features are compiled in only under `J9VM_OPT_*` flags or `JAVA_SPEC_VERSION` checks. When something seems missing, check the build flags and the relevant `CMakeLists.txt` first.
- The VM executes in stages, and a lot of behavior depends on *when* in the stage sequence code runs. See [the startup page](vm/jvm-startup-and-shutdown.md) before adding initialization code.
- Some documentation files are placeholders. For example `doc/compiler/methodHandles/MethodHandles.md` is only a short stub.
- CRIU tests live in `test/functional/cmdLineTests/criu`, not in a separate `openj9.criu` test directory.
- Do not hand-edit generated wiki pages. Update the source and docs, then regenerate the wiki, as [`AGENTS.md`](../AGENTS.md) describes.

## Common starting points by task

| Task | Start with |
|---|---|
| Adding or changing a command line option | [JVM startup](vm/jvm-startup-and-shutdown.md), then the owning component page |
| Adding a tracepoint | [Tracing](diagnostics/tracing-and-tracepoints.md) |
| A JIT crash or miscompile | [JIT architecture](jit/jit-compiler-architecture.md), then [compilation control](jit/jit-compilation-control.md) |
| A class loading or verification problem | [Class loading](vm/class-loading-and-rom-ram-classes.md) |
| A GC problem or heap sizing | [Garbage collection](gc/garbage-collection.md) |
| A startup-time or footprint concern | [Shared classes cache](vm/shared-classes-cache.md) and [AOT](jit/aot-compilation-and-relocation.md) |
| Analyzing a core dump | [Dumps, DDR and DTFJ](diagnostics/dtfj-ddr-and-dump-analysis.md) |
| Porting to a new platform | [Port and thread libraries](platform/port-and-thread-libraries.md) and [build system](build/build-system.md) |
