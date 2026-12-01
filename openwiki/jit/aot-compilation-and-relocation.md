---
type: "Reference"
title: "AOT Compilation, Relocations and Symbol Validation"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-e9563ea81eb194e7c759d042
    resource: repo://doc/compiler/aot/ClassChains.md
  - id: openwiki-source-2acc80b6a73ba97f0234fdbf
    resource: repo://doc/compiler/aot/InlinedMethods.md
  - id: openwiki-source-f66698b1ac4505c8f7c03525
    resource: repo://doc/compiler/aot/LoadingByDependency.md
  - id: openwiki-source-4620550bb076aadad89b766e
    resource: repo://doc/compiler/aot/README.md
  - id: openwiki-source-3456658d5be1b3a4f053a09e
    resource: repo://doc/compiler/aot/SymbolValidationManager.md
  - id: openwiki-source-1b7ffd39e497b5d10e7c7b49
    resource: repo://runtime/compiler/runtime/RelocationRuntime.cpp
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---


# AOT Compilation, Relocations and Symbol Validation

OpenJ9's AOT is **dynamic**: there is no separate build step. An AOT compilation is a normal JIT compilation run *while the VM interprets code*, but it additionally produces **validation** and **relocation** information. Code plus that data are stored in the [Shared Classes Cache](../vm/shared-classes-cache.md) (SCC). In a later JVM instance, when a method is about to be compiled, the JIT looks for a cached body and, if found, loads and relocates it instead of compiling (see [`doc/compiler/aot/README.md`](../../doc/compiler/aot/README.md)).

Because the loading JVM has different addresses, class loading order and state, every assumption the compiler made about the world (which class a name resolved to, which method a constant-pool entry denotes, class shape, inlining targets) must be recorded and **re-verified** at load time, and every embedded address must be **patched**.

## Two phases

| Phase | Where | Output |
|---|---|---|
| **Compile (store)** | Compilation thread, `-Xaot` / default AOT compile of cold-ish methods | Machine code, `J9JITExceptionTable` metadata, a stream of *external relocation records* (`TR::ExternalRelocation`, serialised as `TR_RelocationRecordBinaryTemplate` structs), validation records, class chains. Stored in the SCC via `TR_J9SharedCache`. |
| **Load (relocate)** | `TR_RelocationRuntime` (`runtime/compiler/runtime/RelocationRuntime.cpp`) | A copy of the code in the code cache, with every relocation applied. Any failed validation aborts the load and the method falls back to a normal JIT compilation (`relocationFailureCleanup`). |

`TR_SharedCacheRelocationRuntime` specialises `TR_RelocationRuntime` for the SCC (allocating space in the code/data caches, `aotHeaderKey` = "J9AOTHeader"). `IsRelocating` is an RAII guard that marks the runtime as relocating and can substitute a different shared-cache implementation (used by JITServer). `prepareRelocateAOTCodeAndData` does the validation pass; `relocateAOTCodeAndData` applies relocations and `relocateMethodMetaData` fixes up the metadata (inline tables, exception tables) by the code/data movement delta.

### Compatibility header

Before any method is loaded, the **AOT header** (`TR_AOTHeader`, `fillAOTHeader`, `validateAOTHeader`, `generateFeatureFlags`) checks that the cache was produced by a compatible JIT/VM: AOT method header version, processor description, GC mode and compressed-pointer shape, lockword options (`getCurrentLockwordOptionHashValue`), and feature flags. An incompatible SCC is not used for AOT (`incompatibleCache`).

## Relocation records

Records are described at a high level in [`RelocationRecords.md`](../../doc/compiler/aot/RelocationRecords.md); exact data is produced in `initializeCommonAOTRelocationHeader` / `initializePlatformSpecificAOTRelocationHeader`, and the loader-side API class for each kind is chosen in `TR_RelocationRecord::create` (`RelocationRecord.cpp`). They fall into groups:

1. **Traditional validation records** – `TR_ValidateClass`, `...InstanceField`, `...StaticField`, `...ArbitraryClass`.
2. **SVM validation records** – `TR_ValidateClassByName`, `...ClassFromCP`, `...StaticClassFromCP`, `...MethodFromClass`, `...VirtualMethodFromCP`, `...SuperClassFromClass`, `...ClassChain`, plus records that consult the persistent class hierarchy (`ConcreteSubClassFromClass`, `MethodFromSingleImplementer`, `ClassInfoIsInitialized`).
3. **Inlined-method records** – `TR_InlinedStaticMethod`, `...SpecialMethod`, `...VirtualMethod`, `...InterfaceMethod`, `...AbstractMethod` and `...WithNopGuard` forms, and profiled variants (`TR_ProfiledInlinedMethodRelocation`, `TR_ProfiledMethodGuardRelocation`, `TR_ProfiledClassGuardRelocation`). These validate the callee, relocate the inlining table entry in `J9JITExceptionTable`, and either register a runtime assumption for the guard or patch it to jump to the slow path.
4. **Plain relocations** – helper addresses (`TR_HelperAddress`, `TR_AbsoluteHelperAddress`), method/code addresses, `TR_RamMethod`, `TR_HCR` (hot code replace patch locations), constant-pool pointers, static addresses, etc., with `RelocationTarget` (`RelocationTarget.cpp`, plus per-architecture subclasses) doing the actual instruction patching.

Adding a new relocation (see [`AddingNewRelocation.md`](../../doc/compiler/aot/AddingNewRelocation.md)) touches: the `TR_ExternalRelocationTargetKind` enum and its name table in OMR; an SVM record struct (class/method/vanilla) with `add`/`validate` methods; a binary template; an API class in `RelocationRecord.cpp`; header initialisation; the table of record sizes; and the sites that add external relocations.

## Class chains

A `J9Class` ("RAM class") is a hierarchy; the SCC stores only `J9ROMClass`es. A **class chain** ([`ClassChains.md`](../../doc/compiler/aot/ClassChains.md)) is the list of ROM class SCC offsets for a class, first walking the superclass chain to `java/lang/Object`, then the interfaces from the iTable. If a candidate class in the loading JVM has an identical ROM-class sequence, its shape and relationships equal those at compile time. The chain's offset is referenced from relocation records. With null-restricted value types and flattening enabled, the chain is extended with `(field index, class chain offset)` pairs for each flattened field, and those are also verified. A mismatch fails the load (or, for inlined methods, may just disable that inlined site).

*Finding a candidate class*: for classes named in a method's constant pool, the VM is asked what that CP entry resolves to; otherwise the loader uses class loaders/class-by-name queries and, with dependency tracking, the dependency table as a fallback.

## Symbol Validation Manager (SVM)

[`SymbolValidationManager`](../../doc/compiler/aot/SymbolValidationManager.md) (`SymbolValidationManager.cpp/.hpp`) records **where every class/method value came from** so the load can replay the same queries. Each value gets an environment-agnostic **ID (symbol)**; each record refers to IDs, e.g. "Class From CP: id=3, beholder=1, cpIndex=y" or "Class By Name: id=3 as seen by beholder id=4". The loader replays records *in the same order*, mapping IDs to values valid in the current JVM; if an ID is already mapped it checks the new value is identical, and any failure aborts the load. If every validation passes, the compiled body is compatible.

Key subtleties:

* **Beholders.** Class-by-name answers depend on the class loader of the "beholder", so the beholder is explicit in the record.
* **Class chain records** accompany each class record (once per class).
* **Array classes** cannot have chains; the SVM links an array class to its component classes until it reaches the leaf component and validates that class. ROM array classes are not in the SCC, so by-name records for arrays are rewritten via the leaf.
* **Primitive classes** need no ByName/Profiled records. The **root class**, the method being compiled, and primitive classes get *guaranteed IDs* in the SVM constructor.
* **Well-known classes**: early bootstrap classes get one shared class-chain-offset array in the SCC (keyed by a bit-set of which classes were available), eliminating redundant records, with the requirement that each validated class can see all well-known classes.

## Inlined methods

Per [`InlinedMethods.md`](../../doc/compiler/aot/InlinedMethods.md), inlined-method external relocations are appended in reverse so that on load the first inlined site validates first — later sites may need the callee of earlier ones (`foo → bar → baz` needs `bar`'s `J9Method` to materialise `baz`). `TR_RelocationRecordInlinedMethod::preparePrivateData` checks the caller method, unload state, materialises the callee (using SVM method IDs if enabled, otherwise `getMethodFromCP`), checks activation restrictions and compares the callee's ROM class against the SCC offset. Profiled variants materialise the class (via SVM ID or class chain), validate its chain, and then fetch the method by index.

## Load scheduling: count-based vs dependency-based

[`LoadingByDependency.md`](../../doc/compiler/aot/LoadingByDependency.md):

* **Count-based (default):** `jitHookInitializeSendTarget()` gives methods with a cached AOT body a low initial invocation count (`-Xaot:scount`, default 20) so the compile request, and thus the AOT load, comes early — but not immediately, since needed classes may not yet be loaded. A failed load can store a hint in the SCC to raise the count in later runs.
* **Dependency-based** (`-XX:+TrackAOTDependencies`; per-method opt-out `-Xaot:disableDependencyTracking`): during AOT compilation, the classes (by class-chain offset) that must be loaded or fully initialised for relocation are recorded in a *dependency chain* stored in the SCC and flagged in the AOT method header. At load time `TR_AOTDependencyTable` (`runtime/compiler/env/DependencyTable.*`) tracks methods with unsatisfied dependencies (`_methodMap`, `_offsetMap` keyed by ROM class offset), updates them from class load/initialise/unload/redefine hooks, and when all are satisfied sets the method's count to 0 so it loads on next invocation. Class redefinition that changes the ROM class invalidates the old class and subclasses and revalidates the new ones. Methods with zero dependencies record no chain but carry the "tracks dependencies" flag, distinguishing them from methods using count-based loading.

## Diagnostics

[`Diagnostics.md`](../../doc/compiler/aot/Diagnostics.md): AOT bugs usually appear in the *load* run, so gather both logs. For the compile run use `-Xaot:{<method>}(traceFull,traceRelocatableDataCG,traceRelocatableDataDetailsCG,log=<file>)`; the log prints per-record generation info (type, source file/line, offsets, node) and the binary data. For the load run use the relocation runtime logger (`RelocationRuntimeLogger.cpp`) via RT-log options. A system core plus both logs makes debugging much easier. `TR_RelocationRuntime::_reloErrorCodeNames` names the failure reasons. Verbose options `dependencyTracking` and `dependencyTrackingDetails` and env var `TR_PrintDependencyTableStats` cover dependency tracking.

## Related

* [JIT Compiler Architecture](jit-compiler-architecture.md) and [Compilation Control](jit-compilation-control.md) for how AOT compiles are scheduled.
* [JITServer](jitserver.md) – server-side AOT cache serialises class/chain/method records (`JITServerAOTCache*`, `JITServerAOTDeserializer`) and reuses the same relocation machinery.
* [Shared Classes Cache](../vm/shared-classes-cache.md) – storage for AOT code (`CompiledMethodManager`), AOT header and hints.
