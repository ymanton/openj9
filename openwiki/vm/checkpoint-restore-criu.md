---
type: architecture
title: CRIU Checkpoint/Restore and VM Snapshots
description: How OpenJ9 supports Linux CRIU checkpoint/restore across the VM, class library and JIT - the openj9.criu Java API, VM-side checkpoint and restore hooks in CRIUHelpers, JIT coordination (CRRuntime, compile-before-checkpoint, options post-restore), and the separate VM snapshot feature.
tags: [criu, checkpoint, restore, snapshot, vm, jit, crac]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-811db42cc61eff13a8233a9a
    resource: repo://doc/compiler/control/CheckpointRestoreCoordination.md
  - id: openwiki-source-11ca569e3ef32d3d4eac5731
    resource: repo://doc/compiler/control/OptionsPostRestore.md
  - id: openwiki-source-e06e50ecb2d156de377f66ac
    resource: repo://jcl/src/openj9.criu/share/classes/org/eclipse/openj9/criu/CRIUSupport.java
  - id: openwiki-source-fcb6f719976161de3a2fc992
    resource: repo://runtime/compiler/control/HookedByTheJit.cpp
  - id: openwiki-source-1655727b334ec53c5edf132a
    resource: repo://runtime/compiler/runtime/CRRuntime.cpp
  - id: openwiki-source-7df9e8580ffd730cb848cd89
    resource: repo://runtime/oti/j9nonbuilder.h
  - id: openwiki-source-82f6c668d27306855254b4af
    resource: repo://runtime/oti/jvminit.h
  - id: openwiki-source-f6f3995e1a2cf024ad86d874
    resource: repo://runtime/vm/CMakeLists.txt
  - id: openwiki-source-4c3dfc6af776a9f030b4f8fd
    resource: repo://runtime/vm/CRIUHelpers.cpp
  - id: openwiki-source-4345eff09dd69490ea91281b
    resource: repo://runtime/vm/VMSnapshotImpl.cpp
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# CRIU Checkpoint/Restore and VM Snapshots

OpenJ9 can checkpoint a running JVM with Linux [CRIU](https://criu.org) and restore it later, possibly in a different environment. A checkpoint is taken from Java code, and the VM and JIT must reach a quiescent, coherent state first. On restore, options, CPU features, environment and the shared classes cache may all differ from what the JVM saw before the checkpoint. A separate, related feature, **VM snapshots**, saves and reloads VM data structures from a file. It is compiled in only when `J9VM_OPT_SNAPSHOTS` is set.

This page covers the Java API, the VM side, the JIT side and snapshots. For how the VM boots, see [jvm-startup-and-shutdown.md](jvm-startup-and-shutdown.md).

## Build gating

- CRIU support is compiled when `J9VM_OPT_CRIU_SUPPORT` is set. [`runtime/vm/CMakeLists.txt`](../../runtime/vm/CMakeLists.txt) adds `CRIUHelpers.cpp` only in that case, and `CompileBeforeCheckpoint.cpp` is wrapped in `#if defined(J9VM_OPT_CRIU_SUPPORT)`.
- The actual CRIU checkpoint call path is guarded with `#if defined(LINUX)` in [`CRIUHelpers.cpp`](../../runtime/vm/CRIUHelpers.cpp).
- Snapshot support is guarded by `J9VM_OPT_SNAPSHOTS`. `VMSnapshotImpl.cpp` is part of the main VM source list, and `OutOfLineINL_com_ibm_oti_vm_VM.cpp` is added only when snapshots are enabled.

## Java API: `openj9.criu` module

<!-- openwiki: broken internal link [../../jcl/src/openj9.criu] file "../../jcl/src/openj9.criu" does not exist. Fix the href or restore the target, then delete this comment. -->
The public API is the `org.eclipse.openj9.criu` package in the module [`jcl/src/openj9.criu`](../../jcl/src/openj9.criu) (see [java-class-library-integration.md](../jcl/java-class-library-integration.md)). Its main class is [`CRIUSupport`](../../jcl/src/openj9.criu/share/classes/org/eclipse/openj9/criu/CRIUSupport.java), which uses a builder style:

- Static queries: `getCRIUSupport()`, `isCRIUSupportEnabled()`, `isCheckpointAllowed()`, `isTimeCompensationEnabled()`, `enableCRIUSecProvider()` and `getErrorMessage()`.
- Configuration setters that map to CRIU options, such as `setImageDir`, `setLeaveRunning`, `setShellJob`, `setLogLevel`, `setLogFile`, `setFileLocks`, `setTCPEstablished`, `setTCPClose`, `setTCPSkipInFlight`, `setAutoDedup`, `setTrackMemory`, `setWorkDir`, `setUnprivileged` and `setGhostFileLimit`.
- Restore-time inputs: `registerRestoreEnvFile` and `registerRestoreOptionsFile`.
- Hooks: `registerPreCheckpointHook` and `registerPostRestoreHook`, each with a priority. A `HookMode` is either `SINGLE_THREAD_MODE`, where only the checkpointing Java thread runs, or `CONCURRENT_MODE`.
- `checkpointJVM()` performs the checkpoint.
- Exceptions: `JVMCheckpointException`, `JVMRestoreException`, `SystemCheckpointException`, `SystemRestoreException` and their base `JVMCRIUException`.

The module delegates to `openj9.internal.criu.InternalCRIUSupport` in `java.base`. That class also underlies the `jdk.crac` compatibility API, `jdk/crac/Core.java`. VM-internal code can add its own hooks. For example, [`CRIUHelpers.cpp`](../../runtime/vm/CRIUHelpers.cpp) registers hooks that reseed `java.util.Random`, reinitialize trace, `-Xrs` handling and dump agents, and disable the shared class cache on restore.

## VM side: `CRIUHelpers.cpp`

[`runtime/vm/CRIUHelpers.cpp`](../../runtime/vm/CRIUHelpers.cpp) is the VM implementation, with state held in `vm->checkpointState`. The main entry is `criuCheckpointJVMImpl`, the native behind `checkpointJVM()`. Its flow is roughly:

1. Resolve JNI field IDs and the CRIU API with `setupJNIFieldIDsAndCRIUAPI`.
2. Check that a checkpoint is allowed (`isCheckpointAllowed`).
3. Walk thread stacks to make sure no frame is in a method marked "not checkpoint safe" or in a class initializer. `checkIfSafeToCheckpoint` retries according to `maxRetryForNotCheckpointSafe` and `sleepMillisecondsForNotCheckpointSafe`.
4. Obtain safe or exclusive VM access and run the Java pre-checkpoint hooks (`jvmCheckpointHooks`).
5. Fire the VM hook `J9HOOK_VM_PREPARING_FOR_CHECKPOINT`, which lets the JIT prepare (below).
6. Run the internal VM checkpoint hooks (`runInternalJVMCheckpointHooks`), then call CRIU's `criu_dump` to dump the process.
7. After the dump (that is, in the restored process), load the restore arguments (`loadRestoreArguments`, from an options file and an environment-variable file). Then run the internal restore hooks (`runInternalJVMRestoreHooks`), which fire `J9HOOK_VM_PREPARING_FOR_RESTORE`. Then run the Java post-restore hooks (`jvmRestoreHooks`) and the delayed lock operations.

Other behaviors in the same file include delayed lock operations (`runDelayedLockRelatedOperations`) run after restore, transitioning to the debug interpreter if a debug agent is requested on restore (`checkTransitionToDebugInterpreter`), and setting a ghost-file limit so CRIU can handle deleted-but-open files.

## JIT side

The compiler must reach a coherent state before the checkpoint. Compilation threads cannot be in flight while new options are applied on restore. CPU restrictions can change, which could make low-level CPU queries inconsistent within one compilation. The SCC may also appear or disappear. The full design is in [`CheckpointRestoreCoordination.md`](../../doc/compiler/control/CheckpointRestoreCoordination.md).

At bootstrap, the JIT registers `jitHookPrepareCheckpoint` and `jitHookPrepareRestore` ([`HookedByTheJit.cpp`](../../runtime/compiler/control/HookedByTheJit.cpp)) on the two VM hooks above. They call `TR::CRRuntime::prepareForCheckpoint` and `prepareForRestore` in [`CRRuntime.cpp`](../../runtime/compiler/runtime/CRRuntime.cpp).

**Preparing for checkpoint.** `prepareForCheckpoint`:

1. Releases VM access and acquires the compilation monitor.
2. Optionally sleeps (`_sleepMsBeforeCheckpoint`), then checks whether the checkpoint was interrupted by shutdown or a JIT dump.
3. Compiles important methods first (see below), unless `TR_DisableCompilationBeforeCheckpoint` is set.
4. Suspends the compilation threads, the sampler thread and the IProfiler thread (`suspendJITThreadsForCheckpoint`).
5. For a JITServer client with TLS, frees the SSL context and certificates.
6. Raises the ghost-file limit to at least the data cache and code cache sizes when cache disclaiming is on, then marks the checkpoint status `READY_FOR_CHECKPOINT_RESTORE`.

The checkpoint status moves through `NO_CHECKPOINT_IN_PROGRESS`, `COMPILE_METHODS_FOR_CHECKPOINT`, `SUSPEND_THREADS_FOR_CHECKPOINT` and `READY_FOR_CHECKPOINT_RESTORE`. It can be switched to `INTERRUPT_CHECKPOINT` if shutdown or a JIT dump happens in the middle. The doc walks through the shutdown and JIT-dump interleavings in detail.

**Compile before checkpoint.** [`CompileBeforeCheckpoint.cpp`](../../runtime/compiler/control/CompileBeforeCheckpoint.cpp) queues methods that are not yet compiled (or that need recompilation) so their code exists in the checkpoint image. It skips abstract methods. It uses the `ForcedRecompilationPostRestore` method event for forced recompilations after restore, for example for bodies generated pre-checkpoint under FSD (`triggerRecompilationForPreCheckpointGeneratedFSDBodies`). `CRRuntime` also keeps lists of memoized compilations, failed compilations and JNI addresses to restore.

**Preparing for restore.** `prepareForRestore` first calls `processOptionsPostRestore`. It then resets the checkpoint status and the JIT start time, and resumes the IProfiler, sampler and compilation threads, in that order. Log files are closed before the checkpoint and reopened after restore.

**Options after restore.** [`OptionsPostRestore.cpp`](../../runtime/compiler/control/OptionsPostRestore.cpp) (design in [`OptionsPostRestore.md`](../../doc/compiler/control/OptionsPostRestore.md)) processes the restore-time argument list in `vm->checkpointState.restoreArgsList`. It first looks for `-Xjit`, `-Xnojit`, `-Xaot` and `-Xnoaot` and then runs, in order: `preProcessInternalCompilerOptions`, `processInternalCompilerOptions` for `-Xjit:` and `-Xaot:`, `iterateOverExternalOptions`, `processJitServerOptions` and `postProcessInternalCompilerOptions`. Some options apply retroactively. Others apply only going forward. If JIT was disabled with `-Xnojit` on restore, all previously compiled code is invalidated. After a restore, all code already in the code cache is treated as JIT code regardless of whether it came from the SCC. For the general option-processing flow, see [jit-compilation-control.md](../jit/jit-compilation-control.md).

JITServer clients are affected too: see [jitserver.md](../jit/jitserver.md).

## VM snapshots

The VM snapshot feature is separate from CRIU. With `J9VM_OPT_SNAPSHOTS` enabled, the VM can run as a *snapshot run* or a *restore run*. Macros in [`j9nonbuilder.h`](../../runtime/oti/j9nonbuilder.h) test this: `IS_SNAPSHOT_RUN`, `IS_RESTORE_RUN` and `IS_SNAPSHOTTING_ENABLED`. They evaluate to `FALSE` when the feature is not built. The command-line option is `-Xsnapshot=` (`VMOPT_XSNAPSHOT` in [`jvminit.h`](../../runtime/oti/jvminit.h)).

[`VMSnapshotImpl.cpp`](../../runtime/vm/VMSnapshotImpl.cpp) implements `VMSnapshotImpl`:

- A snapshot run (`setupSnapshotRun`) allocates snapshot memory, creates a heap for sub-allocation (including memory below 4 GB) and later calls `setupSnapshotRunPostInitialize`.
- A restore run (`setupRestoreRun`) reads the snapshot file and restores the saved `J9JavaVM` structures.
- The format is described in [`SnapshotFileFormat.h`](../../runtime/oti/SnapshotFileFormat.h), which defines `SavedJ9JavaVMStructures` (class loader blocks, memory segment lists, primitive reflect classes and array classes and others).
- It saves and restores class loader blocks and modularity data, and tracks the immortal class loaders.
- JVM init and shutdown in [`jvminit.c`](../../runtime/vm/jvminit.c) call `teardownVMSnapshotImpl` for snapshot runs.

The VM is a restored process either way, but snapshots operate at the level of VM data structures, while CRIU operates on the whole OS process.

## Testing

<!-- openwiki: broken internal link [../../test/functional/cmdLineTests/criu] file "../../test/functional/cmdLineTests/criu" does not exist. Fix the href or restore the target, then delete this comment. -->
CRIU command-line tests are under [`test/functional/cmdLineTests/criu`](../../test/functional/cmdLineTests/criu), with driver shell scripts such as `criuScript.sh` and `criuJitServerScript.sh`. See [test-framework.md](../testing/test-framework.md).
