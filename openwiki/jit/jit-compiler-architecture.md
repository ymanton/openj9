---
type: architecture
title: JIT Compiler Architecture (Testarossa)
description: Structure of OpenJ9's JIT compiler under runtime/compiler - how it extends the OMR compiler, front-end (VMJ9), IL generation, optimizer, per-architecture code generators, runtime and metadata, memory management, and the VM-side glue in codert_vm and jit_vm.
tags: [jit, compiler, testarossa, omr, il, optimizer, codegen, architecture]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-65ebf8400dbc257b88776d32
    resource: repo://doc/compiler/memory/MemoryManager.md
  - id: openwiki-source-451f21b387cbf94f1db30612
    resource: repo://doc/compiler/runtime/Bootstrap.md
  - id: openwiki-source-d1295a5cc0fcdccd607a95c7
    resource: repo://runtime/CMakeLists.txt
  - id: openwiki-source-e67b7f5748cc02c29dfbdaac
    resource: repo://runtime/codert_vm/CMakeLists.txt
  - id: openwiki-source-b743547502089340e2a0835b
    resource: repo://runtime/codert_vm/module.xml
  - id: openwiki-source-9f0f9c04923e4974d160626e
    resource: repo://runtime/compiler/CMakeLists.txt
  - id: openwiki-source-3f19aca1c8be09bf7ae9c26c
    resource: repo://runtime/compiler/codegen/J9CodeGenerator.hpp
  - id: openwiki-source-ce9a431d4b8149823d009d31
    resource: repo://runtime/compiler/control/DLLMain.cpp
  - id: openwiki-source-4e60016d92176c2829ab2534
    resource: repo://runtime/compiler/env/VMJ9.h
  - id: openwiki-source-a994cfdaba73697a63314be5
    resource: repo://runtime/compiler/env/VMJ9Server.hpp
  - id: openwiki-source-db9093135a9de3ae93a12bd0
    resource: repo://runtime/jit_vm/artifact.c
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# JIT Compiler Architecture (Testarossa)

<!-- openwiki: broken internal link [../../runtime/compiler] file "../../runtime/compiler" does not exist. Fix the href or restore the target, then delete this comment. -->
OpenJ9's JIT compiler (also called Testarossa, or "TR") lives in [`runtime/compiler`](../../runtime/compiler). It is a *language-specific extension of the OMR compiler*. The OMR compiler is an external dependency, not checked into this repository (see [repository-overview.md](../architecture/repository-overview.md)). OpenJ9 supplies the Java front end, the IL generator for Java bytecode, Java-specific optimizations, code-generation extensions and the runtime integration with the VM.

For when and why compilations happen, see [jit-compilation-control.md](jit-compilation-control.md). For AOT, see [aot-compilation-and-relocation.md](aot-compilation-and-relocation.md). For remote compilation, see [jitserver.md](jitserver.md).

## Pipeline

[`doc/compiler/README.md`](../../doc/compiler/README.md) describes the flow:

1. Compilation control hands a method to the **IL generator**, which translates Java bytecode to IL trees.
2. The **optimizer** runs many independent analyses and optimizations over the trees. The set of passes depends on the method's hotness level, such as cold or warm.
3. The **code generator** turns trees into machine instructions that use virtual registers. Register assignment (RA) then replaces them with real registers, and binary encoding writes the bits to the code cache.
4. The **runtime** (JIT hooks and runtime helpers) plus the metadata and code produced by compilation become part of the running JVM.

A profiler feeds information to both the optimizer and compilation control.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->
```text
flowchart LR
    CC[Compilation control] --> ILG[IL generator<br/>ilgen]
    ILG --> OPT[Optimizer<br/>optimizer]
    OPT --> CG[Code generator<br/>codegen + x/p/z/aarch64]
    CG --> CODE[(Code cache)]
    CG --> META[(Metadata<br/>J9JITExceptionTable)]
    PROF[Profilers] <--> OPT
    PROF <--> CC
    RT[Runtime: hooks, helpers,<br/>assumptions] --- CODE
```

## Directory map

The build adds these subdirectories ([`runtime/compiler/CMakeLists.txt`](../../runtime/compiler/CMakeLists.txt)): `codegen`, `compile`, `control`, `env`, `il`, `ilgen`, `infra`, `optimizer`, `ras` and `runtime`, plus `net` when JITServer is enabled, plus the host architecture directory.

| Directory | Role |
| --- | --- |
<!-- openwiki: broken internal link [../../runtime/compiler/control] file "../../runtime/compiler/control" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`control`](../../runtime/compiler/control) | Compilation threads, strategy, options, VM hooks, recompilation. See [jit-compilation-control.md](jit-compilation-control.md). |
<!-- openwiki: broken internal link [../../runtime/compiler/env] file "../../runtime/compiler/env" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`env`](../../runtime/compiler/env) | The front end and compile-time environment: [`VMJ9.h`](../../runtime/compiler/env/VMJ9.h), class and object model environment, persistent info, class hierarchy table (`CHTable`), shared cache access, segment allocators. |
<!-- openwiki: broken internal link [../../runtime/compiler/ilgen] file "../../runtime/compiler/ilgen" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`ilgen`](../../runtime/compiler/ilgen) | Bytecode iterator and IL generation, for example `J9ByteCodeIlGenerator.hpp` and `Walker.cpp`. |
<!-- openwiki: broken internal link [../../runtime/compiler/il] file "../../runtime/compiler/il" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`il`](../../runtime/compiler/il) | J9 extensions of IL nodes, symbols, symbol references and data types (`J9Node`, `J9Symbol`, `J9SymbolReference`). |
<!-- openwiki: broken internal link [../../runtime/compiler/optimizer] file "../../runtime/compiler/optimizer" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`optimizer`](../../runtime/compiler/optimizer) | Java-specific optimizations and extensions: escape analysis, inliner, idiom recognition, allocation sinking, HCR guard analysis and others. |
<!-- openwiki: broken internal link [../../runtime/compiler/codegen] file "../../runtime/compiler/codegen" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`codegen`](../../runtime/compiler/codegen) | Shared J9 code generator extensions: `J9CodeGenerator`, tree evaluator, snippets, GC stack atlas, AOT compile support. |
| `x`, `p`, `z`, `aarch64`, `arm` | Per-architecture code generators and runtime pieces, with sub-dirs such as `codegen`, `env`, `runtime`. |
<!-- openwiki: broken internal link [../../runtime/compiler/runtime] file "../../runtime/compiler/runtime" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`runtime`](../../runtime/compiler/runtime) | Code cache, metadata creation, relocation, runtime assumptions, profilers. |
<!-- openwiki: broken internal link [../../runtime/compiler/exceptions] file "../../runtime/compiler/exceptions" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../runtime/compiler/ras] file "../../runtime/compiler/ras" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../runtime/compiler/infra] file "../../runtime/compiler/infra" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`exceptions`](../../runtime/compiler/exceptions), [`ras`](../../runtime/compiler/ras), [`infra`](../../runtime/compiler/infra) | Compilation failure types, diagnostics and logging, support infrastructure. |
<!-- openwiki: broken internal link [../../runtime/compiler/net] file "../../runtime/compiler/net" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`net`](../../runtime/compiler/net) | JITServer networking. |

The compiler is built only when native-code support is enabled and the target is not RISC-V: [`runtime/CMakeLists.txt`](../../runtime/CMakeLists.txt) adds the `compiler` directory under `J9VM_INTERP_NATIVE_SUPPORT AND NOT OMR_ARCH_RISCV`. The compiler's own CMake file also removes several OMR source files that OpenJ9 replaces with its own versions, such as `CompileMethod.cpp`, `FEInliner.cpp` and `PersistentAllocator.cpp`.

## Extending OMR

The compiler uses OMR's *extensible class* pattern. A class such as `OMR::CodeGenerator` is extended by `J9::CodeGenerator` ([`J9CodeGenerator.hpp`](../../runtime/compiler/codegen/J9CodeGenerator.hpp)), which derives from `OMR::CodeGeneratorConnector`. Files prefixed `J9` hold the OpenJ9 layer for the matching OMR component, for example `J9Options`, `J9Optimizer`, `J9Node`, `J9Symbol` and `J9CodeGenerator`. Architecture directories add another layer, such as `x/codegen`.

OpenJ9 contributes new IL and optimizations only where Java semantics require it. Generic IL documentation, such as the IL opcodes reference and the data-flow engine, is in the OMR repository. [`doc/compiler/README.md`](../../doc/compiler/README.md) links to those external OMR docs. OpenJ9-specific IL questions are in [`doc/compiler/il/IL_FAQ.md`](../../doc/compiler/il/IL_FAQ.md).

## Front end: `TR_J9VMBase`

The front end is the compiler's abstraction over the VM. [`VMJ9.h`](../../runtime/compiler/env/VMJ9.h) defines the hierarchy:

- `TR_J9VMBase` derives from `TR::FrontEnd`.
- `TR_J9VM` is the normal in-process front end.
- `TR_J9SharedCacheVM` is used for AOT compilations that must be relocatable through the shared classes cache.
- `TR_J9ServerVM` ([`VMJ9Server.hpp`](../../runtime/compiler/env/VMJ9Server.hpp)) is the JITServer variant that answers queries by asking the client JVM.

All access to class, method, field and object-model information goes through this layer. This is what allows the same optimizer to run in-process, as AOT, or remotely.

## IL generation and optimization

IL generation translates bytecode into IL trees, using the bytecode iterator and walker in `runtime/compiler/ilgen`. The optimizer is described by [`OptimizerDesignFeatures.md`](../../doc/compiler/optimizer/OptimizerDesignFeatures.md). Its design themes are:

- compile-time-versus-runtime heuristics that decide what, when and how to compile, driven by invocation counting and sampling;
- profile-guided optimization based on hot-path information;
- speculative optimization with compensation or fallback when the speculation fails;
- avoiding expensive analyses such as SSA or interprocedural analysis;
- an IL representation that suits local analyses;
- a cooperative threading model with compiled-method metadata and a stack walker.

<!-- openwiki: broken internal link [../../doc/compiler/optimizer] file "../../doc/compiler/optimizer" does not exist. Fix the href or restore the target, then delete this comment. -->
Summaries of the local, global, loop and control-flow optimization groups are in [`doc/compiler/optimizer`](../../doc/compiler/optimizer). Exception Directed Optimization is in `EdoOptimization.md` there. Related Java-specific mechanisms are OSR and HCR guards, and method-handle handling (see [invokedynamic-valuetypes-and-foreign-linker.md](../vm/invokedynamic-valuetypes-and-foreign-linker.md)). JIT write barriers for GC are covered by [`doc/compiler/concepts/JitWriteBarriers.md`](../../doc/compiler/concepts/JitWriteBarriers.md).

## Code generation

Each target architecture has a directory of code-generator extensions: `x` (with `amd64` and `i386`), `p`, `z`, `aarch64` and `arm`. The shared `codegen` directory adds `J9CodeGenPhase` (the ordered phases of code generation), `J9TreeEvaluator`, register assignment helpers (`CodeGenRA.cpp`), snippets such as unresolved-data and watched-field snippets, the GC stack atlas (`J9GCStackAtlas`), and AOT relocation record emission (`J9AheadOfTimeCompile`).

## Runtime and metadata

Each compiled body has metadata in a `J9JITExceptionTable` (typedef `TR_MethodMetaData`), created in the compiler's runtime directory and laid out in a variable-length section as documented in [`J9JITExceptionTable.md`](../../doc/compiler/runtime/J9JITExceptionTable.md). The VM's stack walker uses it to find GC maps, inlined call sites and exception handlers.

Exceptions during compilation use C++ exceptions in nested try/catch blocks: entry processing, infrastructure initialization, then the compile itself ([`ExceptionHandling.md`](../../doc/compiler/runtime/ExceptionHandling.md)).

Other runtime topics are covered by their own docs:
[JIT hooks](../../doc/compiler/runtime/JITHooks.md), [recompilation](../../doc/compiler/runtime/Recompilation.md), [runtime assumptions](../../doc/compiler/runtime/RuntimeAssumption.md), [code cache reclamation](../../doc/compiler/runtime/CodeCacheReclamation.md) and [metadata reclamation](../../doc/compiler/runtime/MetadataReclamation.md).

## Bootstrapping into the VM

The JIT is loaded as a VM DLL. The VM calls `J9VMDllMain(vm, stage, reserved)` in [`control/DLLMain.cpp`](../../runtime/compiler/control/DLLMain.cpp) once for each init stage, and the JIT does stage-specific work (see [`Bootstrap.md`](../../doc/compiler/runtime/Bootstrap.md) and [jvm-startup-and-shutdown.md](../vm/jvm-startup-and-shutdown.md)). The JIT's option processing and hook registration are in [`rossa.cpp`](../../runtime/compiler/control/rossa.cpp).

## Compiler memory management

<!-- openwiki: broken internal link [../../runtime/compiler/env] file "../../runtime/compiler/env" does not exist. Fix the href or restore the target, then delete this comment. -->
The compiler extends OMR's memory manager but uses JVM APIs rather than OS APIs, so that all JVM memory is accounted for and leaks are less likely. Low-level allocators include `J9::SystemSegmentProvider`, `J9::DebugSegmentProvider`, `J9::J9SegmentProvider` and `J9::SegmentAllocator` / `SegmentCache`. High-level allocators include the persistent allocator. See [`doc/compiler/memory/MemoryManager.md`](../../doc/compiler/memory/MemoryManager.md) and the matching sources in [`runtime/compiler/env`](../../runtime/compiler/env).

## VM-side JIT interface: `codert_vm` and `jit_vm`

Two VM modules sit on the VM side of the JIT boundary and are not part of the compiler library:

<!-- openwiki: broken internal link [../../runtime/codert_vm] file "../../runtime/codert_vm" does not exist. Fix the href or restore the target, then delete this comment. -->
- [`runtime/codert_vm`](../../runtime/codert_vm) builds the static library `j9codert_vm`. It contains the code-runtime support the VM needs to run compiled code: the compiled-frame stack walker (`jswalk.c`), JIT hash tables of method metadata (`jithash.cpp`), decompilation and OSR support (`decomp.cpp`), dynamic loop transfer (`dlt.c`), FSD support (`fsdcsup.c`), thunks (`thunkcrt.c`), the JIT-to-VM native helper entry points (`cnathelp.cpp` plus per-architecture `*nathelp.m4` assembler files) and caches (`cache.c`). It is excluded on RISC-V.
<!-- openwiki: broken internal link [../../runtime/jit_vm] file "../../runtime/jit_vm" does not exist. Fix the href or restore the target, then delete this comment. -->
- [`runtime/jit_vm`](../../runtime/jit_vm) holds support code shared by the VM and the JIT: `artifact.c` (the AVL tree of JIT code-cache hash tables, with functions such as `jit_artifact_insert` and `jit_artifact_add_code_cache`, used to map a PC to its `J9JITExceptionTable`), and `ctsupport.cpp` and `cthelpers.cpp` (helpers that deal with class and method annotations such as `IntrinsicCandidate` and `ForceInline`).

The interpreter side that calls compiled code is described in [interpreter-and-execution-core.md](../vm/interpreter-and-execution-core.md).

## Coding standard

C and C++ under `runtime/compiler` is formatted with `clang-format`, using the configuration from the OpenJ9 fork of OMR. A linter checks every commit. See [`CodingStandard.md`](../../doc/compiler/CodingStandard.md) and the [`linter.mk`](../../runtime/compiler/linter.mk) file.
