---
type: architecture
title: JVM Initialization Stages, Phases and Shutdown
description: How the J9JavaVM is created and torn down - the redirector and JNI_CreateJavaVM entry points, initializeJavaVM and protectedInitializeJavaVM, the INIT_STAGE machine that calls J9VMDllMain in every VM DLL, load stages, VM phases, and the shutdown stages run by DestroyJavaVM and freeJavaVM.
tags: [startup, shutdown, jvminit, jni, stages, j9vmdllmain, phases, redirector]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-82f6c668d27306855254b4af
    resource: repo://runtime/oti/jvminit.h
  - id: openwiki-source-b084fd9e8c0b0a6e61e8308d
    resource: repo://runtime/redirector/redirector.c
  - id: openwiki-source-7b30037121837d4f3960fa81
    resource: repo://runtime/vm/jniinv.c
  - id: openwiki-source-b43c13953c5d0daff6f596b0
    resource: repo://runtime/vm/jvminit.c
  - id: openwiki-source-da1a39dcfeb1cdb574192f7f
    resource: repo://runtime/vm/vmphases.c
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# JVM Initialization Stages, Phases and Shutdown

OpenJ9 does not build the VM in one function. It runs a **staged initialization**. A table of VM DLLs is built first, and then each stage is *broadcast* to every entry in that table by calling its `J9VMDllMain(vm, stage, reserved)` entry point. The GC, the JIT, the trace engine, JVMTI, the class library (`jclse`) and the shared classes cache each react to the stages that matter to them. Shutdown runs a second, reversed set of stages. This page follows that sequence from the launcher down to teardown.

## Entry points: redirector, `jvm.c`, `jniinv.c`

Control passes through three layers before the stages start.

| Layer | Source | Role |
|---|---|---|
| Redirector | [`runtime/redirector/redirector.c`](../../runtime/redirector/redirector.c) | The `libjvm` that a launcher loads. It exports `JNI_CreateJavaVM`, then locates the real VM library and forwards the call to it. |
| VM library entry | [`runtime/j9vm/jvm.c`](../../runtime/j9vm/jvm.c) | Exports the JNI invocation API (`JNI_CreateJavaVM`, `JNI_GetCreatedJavaVMs`). `JNI_CreateJavaVM_impl` loads the dependent libraries and calls the VM DLL entry `J9_CreateJavaVM`. |
| VM DLL | [`runtime/vm/jniinv.c`](../../runtime/vm/jniinv.c) | `J9_CreateJavaVM` calls `initializeJavaVM` and links the new VM into the global VM list. |

Details of each layer:

- **Redirector.** `redirector.c` has its own `JNI_CreateJavaVM`. It resolves the real implementation by looking up the symbol `JNI_CreateJavaVM` in the library it opened, with `GetProcAddress` on Windows and `dlsym` elsewhere. Its source also handles the compressed-refs and non-compressed-refs configurations. If the package only includes one configuration, it prints a message for the unsupported `-Xcompressedrefs` or `-Xnocompressedrefs` option. The redirector's build files are [`CMakeLists.txt`](../../runtime/redirector/CMakeLists.txt), `forwarders.m4` and `generated.c.m4`.
- **`JNI_CreateJavaVM_impl`.** The function takes an `isJITServer` flag, so the same code backs both the normal JNI entry and the JITServer entry (see [../jit/jitserver.md](../jit/jitserver.md)). After the VM is created, it copies the invocation interface into `globalInvokeInterface` and replaces `DestroyJavaVM` with its own wrapper. The wrapper saves the original in `globalDestroyVM`.
- **`J9_CreateJavaVM`.** It rejects JNI 1.1 style arguments and unknown JNI versions with `JNI_EVERSION`. It attaches the calling OS thread with `omrthread_attach_ex`. It then calls `initializeJavaVM`, and on success sets `J9_RUNTIME_INITIALIZED` and returns the main `J9VMThread` as the `JNIEnv`. Unless `J9VM_OPT_MULTI_VM` is defined, creating a second VM in one process fails with `JNI_ERR`.

## `initializeJavaVM` and `protectedInitializeJavaVM`

[`runtime/vm/jvminit.c`](../../runtime/vm/jvminit.c) is the center of startup.

- `initializeJavaVM` allocates the `J9JavaVM`, sets up the port library, and then runs `protectedInitializeJavaVM` under the port library's signal protection, so a crash during startup is caught and reported rather than killing the process unnoticed.
- `protectedInitializeJavaVM` is the long function that drives the stages. It parses `-Xlog` compatibility options, sets up signal handlers (`setSignalOptions`), and creates the main thread's `J9VMThread`. It also sets the `J9JavaVM` function tables, including `J9InternalFunctions` and the JNI table `EsJNIFunctions`.
- Early in `initializeJavaVM`, ppc builds on AIX and Linux check for a 64-bit processor with `isPPC64bit` and fail with a NLS error otherwise.

### The DLL load table

`initializeDllLoadTable` builds `vm->dllLoadTable`, a pool of `J9VMDllLoadInfo` entries. It holds three kinds of entries:

1. **Real libraries** such as the JCL DLL (`J9_JAVA_SE_DLL_NAME`, flagged `LOAD_BY_DEFAULT | FATAL_NO_DLL`), plus the GC, JIT, trace, JVMTI, verifier and shared-classes DLLs. `modifyDllLoadTable` adjusts the table from command line options.
2. **Built-in function entries** flagged `NOT_A_LIBRARY`. These entries wrap in-process stage handlers: `zeroInitStages`, `VMInitStages` and `threadInitStages` (names `FUNCTION_ZERO_INIT`, `FUNCTION_VM_INIT`, `FUNCTION_THREAD_INIT`). They run through the same pool_do loop as the real libraries.
3. **`-Xrun` libraries.** Entries tagged `XRUN_LIBRARY` are added from the command line, scanned right to left with duplicates ignored.

Flags that control loading are defined in [`runtime/oti/jvminit.h`](../../runtime/oti/jvminit.h): `LOAD_BY_DEFAULT`, `FORCE_LATE_LOAD`, `FORCE_UNLOAD`, `FAILED_TO_LOAD`, `LOADED`, `NOT_A_LIBRARY`, `XRUN_LIBRARY`, `SILENT_NO_DLL`, `FATAL_NO_DLL`, `NO_J9VMDLLMAIN`, `EARLY_LOAD`, `ALLOW_POST_INIT_LOAD` and `ALTERNATE_LIBRARY_NAME`. The header warns not to define more than 32 flags.

## The stage machine

Two helpers drive everything:

- `runLoadStage(vm, flags)` runs `loadDLL` for each table entry whose flags match, which loads the library. It then runs `checkPostStage` with the `LOAD_STAGE` pseudo-stage.
- `runInitializationStage(vm, stage)` runs `runJ9VMDllMain` for every loaded entry via `pool_do`, passing the stage, and then runs `checkPostStage`. Once the main `J9VMThread` exists, this function first releases VM access, so every stage runs with the main thread outside the VM.

Each DLL returns `J9VMDLLMAIN_OK` or an error, and any non-OK result aborts startup. When `J9VM_INTERP_VERBOSE` is compiled in, `getNameForStage` and `getNameForLoadStage` supply the names printed in verbose-init tracing.

### Stage order

The `INIT_STAGE` enum in [`runtime/oti/jvminit.h`](../../runtime/oti/jvminit.h) lists the stages in chronological order for a successful start. The enum is followed by negative pseudo-stages (`LOAD_STAGE` -1, `UNLOAD_STAGE` -2, `XRUN_INIT_STAGE` -3, `JVM_EXIT_STAGE` -4, `POST_INIT_STAGE` -5).

| Stage | What typically happens |
|---|---|
| `PORT_LIBRARY_GUARANTEED` | The first stage. `VMInitStages` processes memory-interleave options and sizing options such as `-Xmscl`. This stage is preceded by an `EARLY_LOAD` load stage, which loads the trace DLL early. |
| `ALL_DEFAULT_LIBRARIES_LOADED` | Runs before the `LOAD_BY_DEFAULT` load stage. |
| `ALL_LIBRARIES_LOADED` | Runs after default libraries load and before `FORCE_LATE_LOAD`. The JCL library initializes unsafe memory tracking here. |
| `DLL_LOAD_TABLE_FINALIZED` | The table is final. Libraries marked `FORCE_UNLOAD` are then unloaded by an early `LIBRARIES_ONUNLOAD` shutdown pass. |
| `VM_THREADING_INITIALIZED` | Locks, monitors and the thread library are ready (`threadInitStages`). |
| `HEAP_STRUCTURES_INITIALIZED` | The GC creates the heap. See [../gc/garbage-collection.md](../gc/garbage-collection.md). |
| `ALL_VM_ARGS_CONSUMED` | Argument parsing is complete. `checkArgsConsumed` reports unrecognized options. |
| `BYTECODE_TABLE_SET` | The VM chooses its bytecode loop (`vm->bytecodeLoop`). See [interpreter-and-execution-core.md](interpreter-and-execution-core.md). |
| `SYSTEM_CLASSLOADER_SET` | The boot and system class loaders exist. See [class-loading-and-rom-ram-classes.md](class-loading-and-rom-ram-classes.md). |
| `DEBUG_SERVER_INITIALIZED` | The debug server (JDWP/JVMTI debug support) comes up. |
| `TRACE_ENGINE_INITIALIZED` | The trace engine finishes its setup. See [../diagnostics/tracing-and-tracepoints.md](../diagnostics/tracing-and-tracepoints.md). |
| `JIT_INITIALIZED` | The JIT initializes. If there is no JIT, the VM instead calls `jvmPhaseChange(vm, J9VM_PHASE_NOT_STARTUP)` right away. See [../jit/jit-compiler-architecture.md](../jit/jit-compiler-architecture.md). |
| `AGENTS_STARTED` | JVMTI and `-agentlib` / `-Xrun` agents start. See [../diagnostics/hooks-events-and-jvmti.md](../diagnostics/hooks-events-and-jvmti.md). |
| `ABOUT_TO_BOOTSTRAP` | The last stage before Java code runs. |
| `JCL_INITIALIZED` | The class library finishes initializing, and Java bootstrapping runs. See [../jcl/java-class-library-integration.md](../jcl/java-class-library-integration.md). |
| `VM_INITIALIZATION_COMPLETE` | The VM is ready for `main`. |

The JIT-specific view of the same stages is in [`doc/compiler/runtime/Bootstrap.md`](../../doc/compiler/runtime/Bootstrap.md).

Shutdown stages in the same enum are `INTERPRETER_SHUTDOWN`, `LIBRARIES_ONUNLOAD`, `HEAP_STRUCTURES_FREED` and `GC_SHUTDOWN_COMPLETE`. They are covered below.

### Late loading

`postInitLoadJ9DLL` loads or initializes a library after startup. It runs `J9VMDllMain` with `POST_INIT_STAGE` and passes `argData` through the `reserved` parameter. A library can use it only if it was tagged `ALLOW_POST_INIT_LOAD` when the load table was built. The call is not protected by a mutex.

## Command line processing

`VMInitStages` and its helpers own the main option handling in `jvminit.c`:

- `registerVMCmdLineMappings` and `registerCmdLineMapping` map Sun-style option names to OpenJ9 names (`createMapping`).
- `consumeVMArgs`, `checkArgsConsumed`, `registerIgnoredOptions` and `processVMArgsFromFirstToLast` handle consumption order and unrecognized-option reporting.
- Helpers such as `setMemoryOptionToOptElse` and `setIntegerValueOptionToOptElse` parse sizes and counts. `generateMemoryOptionParseError` formats errors.
- `processCompressionOptions`, `processMemoryInterleaveOptions` and `processContinuationCacheOptions` handle specific option families.
- `parseXlogJFR` and `parseXlogForCompatibility` translate `-Xlog` options.
- `initializeClassPath`, `initializeModulesPath` and `prependJimageVMOptions` set up the boot class path from the `modules` image.

Many arguments are not parsed in the VM at all. They are *consumed* here, and then parsed by the DLL that owns them, such as the trace engine or the GC.

## VM phases

[`runtime/vm/vmphases.c`](../../runtime/vm/vmphases.c) implements `jvmPhaseChange`, which is separate from the init stages. A phase describes what the *running application* is doing, using the constants `J9VM_PHASE_EARLY_STARTUP`, `J9VM_PHASE_STARTUP`, `J9VM_PHASE_NOT_STARTUP` and `J9VM_PHASE_LATE_SCC_DISCLAIM` in `j9nonbuilder.h`.

- `J9VM_PHASE_LATE_SCC_DISCLAIM` is forwarded only to the shared classes configuration.
- Any other phase is stored in `vm->phase` and traced. On `J9VM_PHASE_NOT_STARTUP`, the VM marks each class loader's hash table `J9HASH_TABLE_DO_NOT_GROW` and sets `J9_EXTENDED_RUNTIME_FAST_CLASS_HASH_TABLE`, unless `J9_EXTENDED_RUNTIME_DISABLE_FAST_CLASS_HASH_TABLE` is set. It also tells the trace engine that startup is complete.
- The phase is then passed to the memory manager (`memoryManagerFunctions->jvmPhaseChange`) and to the shared classes configuration (`sharedClassConfig->jvmPhaseChange`). See [shared-classes-cache.md](shared-classes-cache.md).

The JIT also reads the phase to decide how aggressively to compile (see [../jit/jit-compilation-control.md](../jit/jit-compilation-control.md)).

## Shutdown

Shutdown has two entry points.

### `DestroyJavaVM`

[`runtime/vm/jniinv.c`](../../runtime/vm/jniinv.c) implements `DestroyJavaVM`. If the calling thread is not attached, the function attaches it as a "DestroyJavaVM helper thread" first. It then runs `protectedDestroyJavaVM` under signal protection. The sequence in that function is:

1. Wait for the other non-daemon Java threads to finish.
2. Run VM cleanup, and mark the current thread as stopped.
3. Trigger the thread-end hook, then `J9HOOK_VM_SHUTTING_DOWN`.
4. Run the sidecar exit hook if `J9VM_OPT_SIDECAR` is enabled.
5. Shut down the finalizer and the GC helper threads through the memory manager.
6. Shut down the signal-handler threads (`SIGQUIT`, `SIGUSR2`) if they exist.
7. Terminate any remaining threads, and trigger the exit hook.

### `freeJavaVM` and `exitJavaVM`

`freeJavaVM` in `jvminit.c` releases VM-owned memory and runs the shutdown stages in this order:

1. `INTERPRETER_SHUTDOWN`, early in the function.
2. After freeing JNI global references, it triggers the thread-destroy hook, then runs `LIBRARIES_ONUNLOAD`, the `runUnOnloads` pass, `HEAP_STRUCTURES_FREED`, and `GC_SHUTDOWN_COMPLETE`. It frees the main `J9VMThread` in between.

`runShutdownStage` runs JVMTI first (`runShutdownStageJvmtiFirst`). The reason in the source is that the JIT must not go away before JVMTI has deallocated its environments through `vm->jitConfig`.

`exitJavaVM` is the `System.exit`-style path. If no thread is passed, it looks up the first created VM with `J9_GetCreatedJavaVMs`. Its tail calls `runExitStages`, which notifies the JIT (`jitExclusiveVMShutdownPending`) and unloads the trace module. When `J9_EXTENDED_RUNTIME2_ENABLE_CONTINUATION_CACHE_SUMMARY` is set on Java 19+, it prints the continuation cache summary here. It then runs `JVM_EXIT_STAGE`.

## Related files

- [`runtime/vm/jvminitcommon.c`](../../runtime/vm/jvminitcommon.c) and [`runtime/vm/vmhook.c`](../../runtime/vm/vmhook.c) hold shared init helpers and the VM hook interface setup.
- `runtime/vm/vmprops.c`, `vmruntimestate.c` and `vmthinit.c` handle system properties, the runtime-state listener and thread initialization.
- The CRIU and snapshot flows re-enter parts of this machinery at restore time (see [checkpoint-restore-criu.md](checkpoint-restore-criu.md)).

## Pitfalls

- A new `INIT_STAGE` value needs a case in `getNameForStage`, and the enum has a hard limit of 32 stages. This is stated in the comment above the enum in `jvminit.h`.
- Each stage runs for *every* DLL. A new DLL that needs a specific stage must handle it in its own `J9VMDllMain` switch. Unknown stages should return `J9VMDLLMAIN_OK`.
- Nothing that needs Java classes can run before `JCL_INITIALIZED`.
