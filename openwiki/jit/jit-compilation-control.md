---
type: concept
title: JIT Compilation Control, Options and Profiling
description: How OpenJ9's JIT decides what to compile and when - invocation counts, compilation queue and threads, JIT states, recompilation triggers, option processing phases, VM hooks, profiling (IProfiler, JProfiling), OSR/nextGenHCR and code cache reclamation.
tags: [jit, compilation-control, recompilation, options, profiling, osr, hcr, code-cache]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-7c884eaff7e0cae0f41ab3cb
    resource: repo://doc/compiler/control/CompilationControl.md
  - id: openwiki-source-37b66834bbbe261003c8f76e
    resource: repo://doc/compiler/control/OptionsProcessing.md
  - id: openwiki-source-f4c2899b6a235c7c75360e04
    resource: repo://doc/compiler/jprofiling/JProfiling.md
  - id: openwiki-source-6ae5a4106d9b2938c054be35
    resource: repo://doc/compiler/osr/OSR.md
  - id: openwiki-source-42a3ffe80d6c88f476a86a5f
    resource: repo://doc/compiler/runtime/CodeCacheReclamation.md
  - id: openwiki-source-59cd715d223f90c23eb147c3
    resource: repo://doc/compiler/runtime/JITHooks.md
  - id: openwiki-source-32dd04d29bec277998fcf21f
    resource: repo://doc/compiler/runtime/Recompilation.md
  - id: openwiki-source-fcb6f719976161de3a2fc992
    resource: repo://runtime/compiler/control/HookedByTheJit.cpp
  - id: openwiki-source-ad5646f9d0ed61d6a5542aa4
    resource: repo://runtime/compiler/control/J9Options.cpp
  - id: openwiki-source-b0686866809dbe038763d913
    resource: repo://runtime/compiler/control/rossa.cpp
  - id: openwiki-source-4a7f2b64c635b1b78a013ce8
    resource: repo://runtime/compiler/env/J9PersistentInfo.hpp
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# JIT Compilation Control, Options and Profiling

<!-- openwiki: broken internal link [../../runtime/compiler/control] file "../../runtime/compiler/control" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../runtime/compiler/runtime] file "../../runtime/compiler/runtime" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../doc/compiler/control] file "../../doc/compiler/control" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../doc/compiler/runtime] file "../../doc/compiler/runtime" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../doc/compiler/osr] file "../../doc/compiler/osr" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../doc/compiler/hcr] file "../../doc/compiler/hcr" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../doc/compiler/jprofiling] file "../../doc/compiler/jprofiling" does not exist. Fix the href or restore the target, then delete this comment. -->
"Compilation control" is the infrastructure and heuristics that coordinate JIT compilations in OpenJ9. The code lives in [`runtime/compiler/control`](../../runtime/compiler/control) and [`runtime/compiler/runtime`](../../runtime/compiler/runtime). The design docs are in [`doc/compiler/control`](../../doc/compiler/control), [`doc/compiler/runtime`](../../doc/compiler/runtime), [`doc/compiler/osr`](../../doc/compiler/osr), [`doc/compiler/hcr`](../../doc/compiler/hcr) and [`doc/compiler/jprofiling`](../../doc/compiler/jprofiling).

This page covers the runtime side: when and how compilations happen. For the compiler's internal structure (IL, optimizer, code generators) see [jit-compiler-architecture.md](jit-compiler-architecture.md). For AOT and the shared classes cache see [aot-compilation-and-relocation.md](aot-compilation-and-relocation.md). For remote compilation see [jitserver.md](jitserver.md).

## Compilation lifecycle

1. A method is slated for compilation.
2. A compilation entry is added to the compilation queue.
3. A compilation thread picks up the entry. Compilation is asynchronous by default, so the application thread does not wait.
4. The compiled body is stored in the code cache.
5. The method is updated so later invocations run the new body.

The queue is a weighted queue. Cheaper compilations get higher priority. It is guarded by the compilation monitor. A separate low-priority queue (LPQ) holds methods that are not urgently needed. Compilation threads take LPQ entries only when the main queue is empty. See [`CompilationControl.md`](../../doc/compiler/control/CompilationControl.md).

Key sources:

| Area | Files |
| --- | --- |
| Compilation threads and queue | [`CompilationThread.cpp`](../../runtime/compiler/control/CompilationThread.cpp), [`CompilationRuntime.hpp`](../../runtime/compiler/control/CompilationRuntime.hpp), [`MethodToBeCompiled.cpp`](../../runtime/compiler/control/MethodToBeCompiled.cpp) |
| Strategy (which opt level, when) | [`J9CompilationStrategy.cpp`](../../runtime/compiler/control/J9CompilationStrategy.cpp) |
| Recompilation | [`J9Recompilation.cpp`](../../runtime/compiler/control/J9Recompilation.cpp) |
| VM hook callbacks | [`HookedByTheJit.cpp`](../../runtime/compiler/control/HookedByTheJit.cpp) |
| JIT options | [`J9Options.cpp`](../../runtime/compiler/control/J9Options.cpp) |
| JIT load/init entry points | [`rossa.cpp`](../../runtime/compiler/control/rossa.cpp) |
| Profilers | [`IProfiler.cpp`](../../runtime/compiler/runtime/IProfiler.cpp), [`HWProfiler.cpp`](../../runtime/compiler/runtime/HWProfiler.cpp) |
| Code cache | [`J9CodeCache.cpp`](../../runtime/compiler/runtime/J9CodeCache.cpp), [`J9CodeCacheManager.cpp`](../../runtime/compiler/runtime/J9CodeCacheManager.cpp) |
| Runtime assumptions | [`RuntimeAssumptions.cpp`](../../runtime/compiler/runtime/RuntimeAssumptions.cpp) |

## Compilation triggers: invocation counts

Every method in every loaded class gets an invocation count, assigned in the `jitHookInitializeSendTarget` hook ([`HookedByTheJit.cpp`](../../runtime/compiler/control/HookedByTheJit.cpp)). There are three kinds:

- `count`: invocations before a method without loops is compiled.
- `bcount`: invocations before a method with loops is compiled.
- `scount`: used instead of the other two when a compiled body already exists in the shared classes cache (SCC).

You can set them with `count=`, `bcount=` and `scount=` in `-Xjit` or `-Xaot`.

The count is kept in the `extra` field of `J9Method`, shifted left by one bit. The least significant bit is set while the method is interpreted. When a method is compiled, `extra` holds the body's start PC, which is therefore at least 2-byte aligned. The VM decrements the count on each interpreted invocation. At zero it calls back into the JIT, through a callback in `J9JITConfig`, to schedule a compilation. JNI methods do not go through this process.

**Dynamic Loop Transfer (DLT)** handles long-running loops in methods that are invoked rarely. Async checkpoint sampling detects such an interpreted method. The method is then queued for both a DLT compilation and a normal compilation. A thread can switch from the interpreter into the DLT body only at a specific bytecode offset. This is why the normal compilation is requested too.

## JIT states

The JIT tracks the application's phase and adapts its heuristics. The states are defined in the `JitStates` enum in [`J9PersistentInfo.hpp`](../../runtime/compiler/env/J9PersistentInfo.hpp):

| State | Heuristic focus |
| --- | --- |
| `IDLE_STATE` | Minimize compilation-thread CPU. |
| `STARTUP_STATE` | Make startup as fast as possible. |
| `RAMPUP_STATE` | Reach peak throughput quickly. |
| `STEADY_STATE` | Maintain throughput. |
| `DEEPSTEADY_STATE` | Maintain throughput while minimizing JIT CPU, including the sampler thread. |

Other inputs to the heuristics are available resources, JIT hooks, the shared classes cache, JITServer, and special modes: `-Xtune:virtualized`, `-Xtune:throughput` and `-Xquickstart`.

## Recompilation

Recompilation re-compiles an already compiled method, usually at a higher optimization level. See [`Recompilation.md`](../../doc/compiler/runtime/Recompilation.md) and [`J9Recompilation.cpp`](../../runtime/compiler/control/J9Recompilation.cpp).

- **Optional, asynchronous - sampling.** A sampler thread periodically forces Java threads to yield. Each thread then runs the `jitMethodSampleInterrupt` callback in `HookedByTheJit.cpp`, which builds a window of samples that decides whether a method is recompiled. A separate HWProfiler thread can process hardware-collected profile buffers.
- **Optional, synchronous - counting.** Guarded Counting Recompilation (GCR) inserts IL at method entry that decrements a counter and triggers recompilation at zero. A "counting body" works similarly but has a different pre-prologue.
- **Optional, explicit.** Exception Driven Optimization (EDO), JProfiling and OSR can trigger recompilation directly.
- **Mandatory.** Required when the existing body is functionally invalid, for example after invalidation.

When a body is replaced, the old body's start PC is patched to jump to a helper, so existing callers still work.

## Options processing

`-Xjit` and `-Xaot` are both represented by `TR::Options`, so initialization happens twice in two VM init phases. See [`OptionsProcessing.md`](../../doc/compiler/control/OptionsProcessing.md).

1. `onLoadInternal` in [`rossa.cpp`](../../runtime/compiler/control/rossa.cpp) runs at the `JIT_INITIALIZED` phase. It allocates the global AOT and JIT `TR::Options` objects and processes them with `processOptionsAOT` and `processOptionsJIT`.
2. `aboutToBootstrap` runs at the `ABOUT_TO_BOOTSTRAP` phase. It does the late post-processing and handles option sets.

The overall order is: frontend preprocess, JIT preprocess, process options (excluding option sets), JIT postprocess, frontend postprocess, frontend late postprocess, JIT late postprocess, then option sets with their own late processing. Methods prefixed `fe` are OpenJ9-specific. Methods prefixed `jit` are shared by all OMR consumers.

Some options are *external*. They are not part of `-Xjit` or `-Xaot` but are read from the VM arguments with `FIND_AND_CONSUME_VMARG` or `FIND_ARG_IN_VMARGS`. Consuming an argument marks it as recognized, which matters with `-XX:-IgnoreUnrecognizedXXColonOptions`. To add one, extend both the `J9::ExternalOptions` enum and the `J9::Options::_externalOptionsMetadata` table, and keep them in sync. See [`ExternalOptions.md`](../../doc/compiler/control/ExternalOptions.md). Options that must be re-evaluated after a checkpoint restore are described in [`OptionsPostRestore.md`](../../doc/compiler/control/OptionsPostRestore.md) and implemented in [`OptionsPostRestore.cpp`](../../runtime/compiler/control/OptionsPostRestore.cpp). See also [checkpoint-restore-criu.md](../vm/checkpoint-restore-criu.md).

## VM hooks that affect the JIT

The JIT registers callbacks on VM hook events (see [hooks-events-and-jvmti.md](../diagnostics/hooks-events-and-jvmti.md)). Examples are `jitHookInitializeSendTarget` and `jitHookClassLoad` in `HookedByTheJit.cpp`. Details are in [`JITHooks.md`](../../doc/compiler/runtime/JITHooks.md).

Some events change what code the JIT may generate. The JIT must not simply test whether an event is hooked. It calls `J9HookDisable` instead, because a JVMTI agent could attach later and request an event that existing compiled code cannot deliver. A nonzero return means the event can be hooked, so the JIT must be conservative. If debug-related events such as breakpoint, single step, field access or frame pop events are enabled, the JIT runs in FSD (full speed debug) mode. [`J9Options.cpp`](../../runtime/compiler/control/J9Options.cpp) performs this check around line 3320.

## Profiling

- **IProfiler** ([`IProfiler.cpp`](../../runtime/compiler/runtime/IProfiler.cpp)) gathers bytecode-level profile information from the interpreter. There is a JITServer variant in `JITServerIProfiler.cpp`.
- **HWProfiler** ([`HWProfiler.cpp`](../../runtime/compiler/runtime/HWProfiler.cpp)) uses hardware sampling buffers processed by its own thread.
- **JProfiling** gives block-frequency and value profiling with low overhead. Value profiling records only the most frequent values per variable, plus an "other" counter, and detects the case where no value dominates. It can replace the older JitProfiling, using `enableJProfilingInProfilingCompilations`, or run under `enableJProfiling`. A single JProfiling thread keeps a lockless singly linked list of persistent profile info. It resets value tables whose sampled values are not actually frequent. It also frees profile info whose reference count has reached zero. It can be disabled with `TR_DisableJProfilerThread`. See [`JProfiling.md`](../../doc/compiler/jprofiling/JProfiling.md).

## OSR and next-generation HCR

On-Stack Replacement (OSR) lets compiled code transfer execution back to the interpreter. See [`OSR.md`](../../doc/compiler/osr/OSR.md).

Hot Code Replace (HCR) lets JVMTI agents redefine method bodies. The traditional approach put an HCR guard on every inlined method. That cost roughly 2-3% throughput, so HCR was only enabled when the JVM saw an agent needing it at startup. **nextGenHCR** implements HCR with OSR: when a redefinition happens, execution returns to the VM instead of calling a patched guard. This removes the control-flow diamond, so HCR can stay enabled all the time and agents can attach late.

Control options:

- `-Xjit:disableNextGenHCR` turns it off.
- `disableOSR` or the environment variable `TR_DisableHCR` also disables it.
- It requires VM support for OSR safe points (the `OSRSafePoint` flag), and disables itself without it.
- It falls back to traditional HCR for cold compiles, profiling compiles and DLT.
- Both HCR implementations are disabled under FSD.

## Code cache and reclamation

By default the JIT allocates a 256 MiB code repository and divides it into 2 MiB code caches. Data caches hold metadata such as the `J9JITExceptionTable` (`TR_MetaData`). Each compilation thread reserves a code cache at the start of code generation so that no other thread writes to it. Trampolines extend the reach of calls on some platforms. See [`CompilationControl.md`](../../doc/compiler/control/CompilationControl.md) and [`J9JITExceptionTable.md`](../../doc/compiler/runtime/J9JITExceptionTable.md).

Reclamation of code that may still be on a stack is two-step, as described in [`CodeCacheReclamation.md`](../../doc/compiler/runtime/CodeCacheReclamation.md). A stale body is added to the faint cache block list, but its pre-prologue and some instructions are kept so existing callers keep working. At the end of a GC cycle, `jitReleaseCodeStackWalk` in `HookedByTheJit.cpp` walks Java thread stacks to find dead faint blocks. `jitReleaseCodeCollectMetaData` then returns their memory to the code cache. Metadata reclamation is described in [`MetadataReclamation.md`](../../doc/compiler/runtime/MetadataReclamation.md).

## Runtime assumptions

Compiled code often depends on assumptions about the class hierarchy or other runtime state. These are registered in the runtime assumption tables ([`RuntimeAssumptions.cpp`](../../runtime/compiler/runtime/RuntimeAssumptions.cpp), `ClassUnloadAssumption.cpp`). The assumptions are patched or invalidated when the state they depend on changes, which can force mandatory recompilation. See [`RuntimeAssumption.md`](../../doc/compiler/runtime/RuntimeAssumption.md).

## Related variants

- [JITServer](jitserver.md) moves compilation to a remote process. The control logic is in the `JITClientCompilationThread` and `JITServerCompilationThread` files.
- Checkpoint/restore adds compile-before-checkpoint ([`CompileBeforeCheckpoint.cpp`](../../runtime/compiler/control/CompileBeforeCheckpoint.cpp)) and post-restore option handling. See [checkpoint-restore-criu.md](../vm/checkpoint-restore-criu.md).
