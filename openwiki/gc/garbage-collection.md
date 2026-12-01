---
type: "Reference"
title: "Garbage Collection (Modron GC)"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-8488b82099225d7924c96fc9
    resource: repo://runtime/gc_glue_java/ObjectModel.hpp
  - id: openwiki-source-27aeca1a63974657bc0da61f
    resource: repo://runtime/gc_modron_startup/mgcalloc.cpp
  - id: openwiki-source-39ed15845f2e12a6d2ca2d61
    resource: repo://runtime/gc_modron_startup/mminit.cpp
  - id: openwiki-source-c004cb4064a6fd42513f007c
    resource: repo://runtime/gc_modron_startup/mmparseXgcpolicy.cpp
  - id: openwiki-source-b933dd5a47dfd79868e18397
    resource: repo://runtime/gc/dllinit.c
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---


# Garbage Collection (Modron GC)

OpenJ9's memory manager ("Modron", with the **MM_** C++ class prefix) is a layered system: a language-neutral GC framework in **OMR** (`omr/gc`), OpenJ9 libraries that bind it to Java object layouts and VM services, and policy-specific collectors. At the VM level the whole thing is exposed through the `j9gc` shared library (`runtime/gc`), which implements `J9VMDllMain` for the GC DLL.

## Layers and directories

| Layer | Directory | Content |
|---|---|---|
| OMR core (external) | `omr/gc/*` | Heap, regions, memory spaces/subspaces, collectors, work packets, parallel tasks, `MM_EnvironmentBase`, `MM_GCExtensionsBase`. |
| OpenJ9 base | `gc_base` | Java-aware extensions of the framework: `MM_GCExtensions`, `ObjectAccessBarrier`, `ClassLoaderManager`, finalizer/reference/ownable-synchronizer/continuation lists and buffers, allocation models (`MixedObjectAllocationModel`, `IndexableObjectAllocationModel`), `IdleGCManager`, `HotFieldUtil`, JFR hooks. |
| Language glue | `gc_glue_java` | Implementation of OMR's glue interfaces for Java: `ObjectModel` (object shape and scan types), `MixedObjectScanner`/`PointerArrayObjectScanner`/`ReferenceObjectScanner`, `MarkingDelegate`, `ScavengerDelegate`, `MetronomeDelegate`, `CompactDelegate`, `ConcurrentMarkingDelegate`, `GlobalCollectorDelegate`, `HeapWalkerDelegate`, `StartupManagerImpl`, `JNICriticalRegion`, `EnvironmentDelegate`, `LanguageVMGlue.c`. |
| Standard policies | `gc_modron_standard` | Standard-config bits: `StandardAccessBarrier`, `ConcurrentSweepGC`, per-collector object buffers (unfinalized, reference, continuation), read-barrier verifier. |
| Balanced | `gc_vlhgc` | "Very Large Heap GC" / *Tarok*: region-based incremental generational collector with remembered sets and card tables, copy-forward and write-once compaction. |
| Realtime | `gc_realtime` | Metronome: time-based incremental collector with segregated heap, `RealtimeGC`, `MetronomeAlarm`, `Metronome` scheduling, realtime access barrier. |
| Startup | `gc_modron_startup` | Option parsing (`mmparse*.cpp`, `mmparseXgcpolicy.cpp`), configuration selection and heap sizing (`mminit.cpp`), allocation entry points (`mgcalloc.cpp`), `GCVerboseInterface`, `gcmspace`. |
| Entry / DLL | `gc`, `gc_api` | `dllinit.c` (stage handler), `gctable.c` (the `J9MemoryManagerFunctions` table), heap iterator API (`HeapIteratorAPI*`), `GuaranteedNurseryRange`. |
| Support | `gc_structs`, `gc_stats`, `gc_include` | Iterators over VM/class/heap structures; stats classes; public headers (`j9modron.h`, `ObjectAllocationAPI.hpp`, `ObjectAccessBarrierAPI.hpp`, `j9mm.hdf`). |
| Diagnostics | `gc_verbose_*`, `gc_trace*`, `gc_check`, `gcchk`, `gc_ddr` | See below. |

## Lifecycle: GC stages (`runtime/gc/dllinit.c`)

The GC DLL reacts to VM init stages (see [JVM Startup](../vm/jvm-startup-and-shutdown.md)):

* `ALL_LIBRARIES_LOADED` → `gcInitializeDefaults(vm)`: allocates the `MM_GCExtensions`, parses `-Xgcpolicy`, `-Xmx/-Xms/-Xmn/-Xmo...` and other GC options, calculates and validates memory parameters, then selects the configuration. Doing this *before* later stages is required because `-verbose:sizes` is initialised in this stage.
* `HEAP_STRUCTURES_INITIALIZED` → `gcInitializeHeapStructures` (creates the heap and memory spaces via `j9gc_initialize_heap`).
* `JIT_INITIALIZED` → registers MM trace, triggers the "GC initialized" hook.
* `ABOUT_TO_BOOTSTRAP` → `gcExpandHeapOnStartup` uses heap-size hints persisted by earlier runs in the shared cache.
* `INTERPRETER_SHUTDOWN` → `gcShutdownHeapManagement` (after JIT threads stop, before trace shuts down).
* `JVM_EXIT_STAGE`/`LIBRARIES_ONUNLOAD` → store GC hints when container heuristics and a portable shared cache are on.
* `HEAP_STRUCTURES_FREED` / `GC_SHUTDOWN_COMPLETE` → free heap structures and defaults.

## Policy selection (`mminit.cpp`)

`configurateGCWithPolicyAndOptions` maps `-Xgcpolicy:` to a configuration object:

| Policy | Default options (scavenge, concurrent mark, concurrent sweep, LOA) | Configuration class |
|---|---|---|
| `optthruput` | off, off, off, on | `MM_ConfigurationFlat` (standard) |
| `optavgpause` | off, **on**, **on**, on | `MM_ConfigurationFlat` |
| `gencon` (default) | **on**, on if >1 CPU, off, on | `MM_ConfigurationGenerational` |
| `balanced` | n/a | `MM_ConfigurationIncrementalGenerational` (VLHGC) |
| `metronome` | n/a | `MM_ConfigurationRealtime` |
| `nogc` | off, off, off, off | standard config (no collection) |

The standard helper `configurateGCWithPolicyAndOptionsStandard` creates a *generational* configuration when the scavenger is enabled (and concurrent sweep is not — the scavenger does not support concurrent sweep), otherwise a *flat* one. When hardware-assisted Concurrent Scavenger is supported, it first estimates the maximum nursery size (from `-Xmn`, `-Xmnx`, `-Xmns` or `-Xmx/4`) to derive Concurrent Scavenger page parameters and region sizing. Metronome and Balanced are rejected under CRIU (`J9NLS_GC_POLICY_NOT_SUPPOURTED_CRIU`), see [CRIU](../vm/checkpoint-restore-criu.md). The redirector also inspects `-Xgcpolicy` to choose compressed-refs vs. full-pointer VMs (see [Repository Overview](../architecture/repository-overview.md)).

`mminit.cpp` is also where heap sizing logic lives: `gcCalculateMemoryParameters`, `independentMemoryParameterVerification`, `combinationMemoryParameterVerification` (consistency checks between `-Xms/-Xmx/-Xmn/-Xmo` variants), `-XX:MaxRAMPercentage`-style handling, and large-page warnings.

## Allocation

Java allocation paths: the interpreter and JIT use inline thread-local-heap (TLH) bump allocation; on failure they call `J9AllocateObject`/`J9AllocateIndexableObject` (and `...NoGC` variants) in `gc_modron_startup/mgcalloc.cpp`. These:

1. Mark the thread as not at a safe point and, if inline TLH allocation was hidden, re-enable it for the call.
2. Resolve replaced classes with `J9_CURRENT_CLASS`, add `OMR_GC_ALLOCATE_OBJECT_HASHED` for ensure-hashed classes.
3. Build an allocation model (`MM_MixedObjectAllocationModel` / indexable model) and call OMR's `OMR_GC_AllocateObject`, which may trigger a collection.
4. Initialise lockword for classes with one (`VM_ObjectMonitor::getInitialLockword`).
5. Enforce *excessive GC* behaviour: when the GC detects thrashing, allocation returns NULL once (to raise `OutOfMemoryError`) and then stops failing so the application can recover.

Large arrays use **arraylets** (`ArrayletObjectModel*`) in region-based configurations, or off-heap data (sparse heap allocation, `J9VM_GC_SPARSE_HEAP_ALLOCATION`) in newer builds.

## Object model and scanning

`GC_ObjectModel` (`gc_glue_java/ObjectModel.hpp`) answers "how do I scan this object?": it returns a `ScanType` — mixed, pointer array, primitive array, reference (weak/soft/phantom) mixed object, class object, class loader object, atomic markable reference, ownable synchronizer, linked mixed object, flattened (value-type) array, or continuation. Classes needing special handling carry the `J9AccClassGCSpecial` flag, set as classes load and refreshed after class redefinition (`classesRedefinedHook`). Object headers contain flags (age, remembered, hashed, moved) and a compressed or full class pointer depending on the build mode.

## Barriers and VM access

* `ObjectAccessBarrier` (`gc_base`) is the abstraction used by the VM for all reference field loads/stores. Subclasses: `StandardAccessBarrier` (generational write barrier / concurrent scavenger read barrier), `VLHGCAccessBarrier` (card marking / remembered sets), `RealtimeAccessBarrier` (Metronome snapshot-at-beginning). Inlined versions for the interpreter/JIT live in `gc_include/ObjectAccessBarrierAPI.hpp` and `oti/j9accessbarrier*.h`; the JIT emits write/read barriers per policy ([JIT](../jit/jit-compiler-architecture.md)).
* GC hooks into VM access: `hookAcquireVMAccess`, `hookReleaseVMAccess`, `hookAcquiringExclusiveInNative` in `mminit.cpp` manage per-thread GC state when threads acquire/release VM access, which is how stop-the-world is coordinated with the interpreter.
* JNI critical regions (`JNICriticalRegion`) pin heap data during `GetPrimitiveArrayCritical`.

## Finalization, references and special lists

`gc_base` maintains per-collector lists of unfinalized objects, finalizable objects (`FinalizeListManager`, `FinalizerSupport`), `java.lang.ref.Reference` buffers (`ReferenceObjectBuffer*`), ownable synchronizers (`OwnableSynchronizerObjectList`) and Loom continuation objects (`ContinuationObjectList`). Policy-specific buffer subclasses live in the corresponding policy directory (`...Standard`, `...VLHGC`, `...Realtime`).

## Diagnostics

* **Verbose GC logging**: `gc_verbose_java` (`VerboseManagerJava`, `VerboseHandlerJava`, `VerboseWriterTrace`) plus per-policy handlers `gc_verbose_handler_standard_java`, `gc_verbose_handler_vlhgc`, `gc_verbose_handler_realtime`, and the legacy `gc_verbose_old*` event/handler libraries. `GCVerboseInterface.cpp` in startup wires it up.
* **Tracing**: `gc_trace`, `gc_trace_standard`, `gc_trace_vlhgc` provide `.tdf` definitions ([Tracing](../diagnostics/tracing-and-tracepoints.md)).
* **-Xgc checks**: `gc_check` and `gcchk` implement heap consistency checkers (object heap, class heap, remembered set, string table, monitor table, finalizable lists, JNI global references, VM thread stacks), runnable via `-Xcheck:gc` / `-Xgc:...check` options and able to repair dead objects (`FixDeadObjects`).
* **DDR**: `gc_ddr` (manually maintained tables) lets post-mortem tools inspect GC structures ([DDR](../diagnostics/dtfj-ddr-and-dump-analysis.md)).
* **Hook events**: `gc_include/j9mm.hdf` defines the GC events consumed by JVMTI, `-Xcheck:vm`, dump agents (`fullgc`, `excessivegc`) ([Hooks](../diagnostics/hooks-events-and-jvmti.md)).
* Native GC tests live in `gc_tests` and `runtime/tests` ([Testing](../testing/test-framework.md)).

## Build and feature flags

GC features are gated by `J9VM_GC_*` options (`J9VM_GC_MODRON_SCAVENGER`, `J9VM_GC_MODRON_CONCURRENT_MARK`, `J9VM_GC_CONCURRENT_SWEEP`, `J9VM_GC_VLHGC`, `J9VM_GC_REALTIME`, `J9VM_GC_SEGREGATED_HEAP`, `J9VM_GC_LARGE_OBJECT_AREA`, ...) that shadow the OMR equivalents; see [Build System](../build/build-system.md). The CMake glue targets `j9vm_gc_glue` / `j9vm_gc_glue_full` carry the Java glue sources into OMR's GC library.
