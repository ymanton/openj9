---
type: "Reference"
title: "VM Hook Interfaces, JVMTI, JNI Checking and Management"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-cdbd202f3953d1f06d4aa48b
    resource: repo://runtime/hookable/CMakeLists.txt
  - id: openwiki-source-b3d00b63e546ea18229729a1
    resource: repo://runtime/jnichk/jnicheck.c
  - id: openwiki-source-d86f10f876e3cbfc758b4296
    resource: repo://runtime/jvmti/jvmtiEventManagement.c
  - id: openwiki-source-46b1d4d562ae1e3667e4f4e0
    resource: repo://runtime/jvmti/jvmtiStartup.c
  - id: openwiki-source-4d909a6963d43443679e1fba
    resource: repo://runtime/mgmt/mgmtinit.c
  - id: openwiki-source-c555e73683d0ab98803636b9
    resource: repo://runtime/vm/hookableAsync.c
  - id: openwiki-source-579357a79606de6be3b35abe
    resource: repo://runtime/vm/vmhook.c
  - id: openwiki-source-f3685c4db809af3952f51dfe
    resource: repo://runtime/vmchk/vmcheck.c
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---


# VM Hook Interfaces, JVMTI, JNI Checking and Management

Many OpenJ9 subsystems are *observers* of VM state: JVMTI agents, the trace engine, the dump agents, `-Xcheck` modes, class-sharing, and the JIT. They are wired to the producers (VM core, GC, JIT) through a **hookable event framework** instead of direct calls.

## Hookable framework

* **Library.** `j9hookable` (`runtime/hookable`) is OMR's hook implementation re-packaged: its CMake file builds the shared library purely from OMR's `j9hook_obj` objects and re-exports the symbols OMR records. There is no OpenJ9-specific hook code in that directory.
* **Event definitions** are XML `.hdf` files processed by OMR's *hookgen* at build time, producing headers with event numbers, event-data structs and typed registration macros. The key ones are:
  * `oti/j9vm.hdf` – "all core hookable Java events" (public header `vmhook.h`, struct `J9VMHookInterface`): thread about-to-start/started, VM initialized (once), class load/prepare/unload, exceptions, monitor events, etc.
  * `gc_include/j9mm.hdf` – memory-manager events (GC start/end, cycles, allocation), consumed e.g. by JVMTI and `-Xcheck:vm`.
  * `oti/j9jit.hdf` – JIT events (compiling start/end, dynamic code load/unload).
  * `oti/zipCachePool.hdf` – zip cache pool events.
* **Interface object.** Each producer embeds an interface (`vm->hookInterface`) accessed through `J9_HOOK_INTERFACE`. `runtime/vm/vmhook.c` provides `getVMHookInterface`, `initializeVMHookInterface` (calls `J9HookInitializeInterface`, registers a registration-event listener and an about-to-bootstrap listener tagged with `J9HOOK_TAG_AGENT_ID`) and `shutdownVMHookInterface`. The registration listener watches for registrations of certain events (for example, to enable profiling bytecodes when someone hooks the buffer-full event); the about-to-bootstrap listener checks, for CRIU debug-on-restore, that required debug events are hooked or reserved.
* **Agent IDs / reserve.** Hook registration can be tagged with an agent ID and events can be *reserved* (declared as needed so that code paths are kept on) or disabled. The JVMTI layer uses `J9JVMTIHookInterfaceWithID` wrappers (`hookRegister`, `hookReserve`, `hookUnregister`, `hookIsDisabled`) for the VM, GC (and OMR GC), and JIT hooks.
* **Cost model.** Hooks are cheap to leave unregistered: some events are `<once/>`, and the VM reads registration state to decide whether to take slower, event-producing paths (for example, extra debug attributes or profiling bytecodes). Registering a hook can therefore change VM behaviour, which is why registration itself is observable.

### Async events (`runtime/vm/hookableAsync.c`)

A separate, lighter mechanism for **asynchronous per-thread callbacks**. `J9RegisterAsyncEvent` allocates a handler key (bounded by `J9ASYNC_MAX_HANDLERS`) under `vm->asyncEventMutex`; `signalEvent` sets the corresponding bit in a target thread's async flags (or all threads' flags, walking `vmThreadListMutex`) and optionally interrupts the thread. Handlers run when the thread next reaches a safe point in the interpreter or JIT code. See `AsyncMessageHandler.cpp` and [Interpreter](../vm/interpreter-and-execution-core.md) for how pending async flags divert execution.

## JVMTI (`runtime/jvmti`)

The JVMTI implementation is split by API area (`jvmtiClass.c`, `jvmtiThread.cpp`, `jvmtiHeap.c`, `jvmtiBreakpoint.c`, `jvmtiStackFrame.cpp`, `jvmtiRawMonitor.c`, `jvmtiEventManagement.c`, `jvmtiCapability.c`, `jvmtiFunctionTable.c`, `jvmtiExtensionMechanism.c`, ...). Key mechanics:

* **Startup via `J9VMDllMain` stages** (see [JVM Startup](../vm/jvm-startup-and-shutdown.md)):
  * `ALL_VM_ARGS_CONSUMED` – `initializeJVMTI`, then process `-agentlib:`, `-agentpath:` and `-Xrun` libraries (an `-Xrun` library exporting `Agent_OnLoad` is treated like `-agentlib`), and install `loadAgentLibraryOnAttach` / `isAgentLibraryLoaded` function pointers on the VM (used by the Attach API's dynamic agent loading).
  * `JIT_INITIALIZED` – register the module with trace.
  * `ALL_DEFAULT_LIBRARIES_LOADED` – initialise the zip library.
  * `AGENTS_STARTED` – `hookGlobalEvents`, then `loadAgentLibrary` for each configured agent (calling `Agent_OnLoad`).
* **Event translation.** `jvmtiHook.c` contains a hook function per JVMTI event (`jvmtiHookClassLoad`, `jvmtiHookMethodEnter`, `jvmtiHookGCStart`, `jvmtiHookExceptionThrow`, `jvmtiHookBreakpoint`, `jvmtiHookCompilingStart`, ...). It registers/unregisters with the VM, GC and JIT hooks as agents enable events (`jvmtiSetEventCallbacks`, which copies the callback table atomically under the env mutex, ignores callbacks beyond the known table size and requires the OnLoad or live phase).
* **Capabilities** (`jvmtiCapability.c`) gate what hooks/VM modes are needed; e.g. breakpoints, single-step and frame-pop require the VM to run in a debuggable mode and to retain extra class debug attributes (see `jvmtiHookRequiredDebugAttributes`).
* **JNI interception** (`jvmtiJNIFunctionInterception.c`), **heap iteration** (`jvmtiHeap.c`, `jvmtiHeap10.c`, `heapify.cpp`) and **thread suspension** (`suspendhelper.cpp`) are separate subsystems that cooperate with exclusive VM access and GC.
* Extension functions (`jvmtiExtensionMechanism.c`) expose OpenJ9-specific JVMTI extensions.
* Tracing is defined in `j9jvmti.tdf`.

## `-Xcheck:jni` (`runtime/jnichk`)

`jnicheck.c`, `jnicwrappers.c`, `jnicbuf.c`, `jnicmem.c` implement JNI function-table wrappers that validate arguments and usage. The option parser consumes `-Xcheck:jni[:options]` (and `-Xcheck:nabounds` as an equivalent), supporting sub-options such as `nowarn`, `noadvice`, `novalist`. When installed, it swaps the JNI function table for the checking table, and keeps a hash table of global references (`vm->checkJNIData.jniGlobalRefHashTab`) to detect leaks and misuse; tracepoints are in `j9jni.tdf`.

## `-Xcheck:vm` (`runtime/vmchk`)

`vmcheck.c`'s `J9VMDllMain` consumes `-Xcheck:vm[:options]` at `ALL_VM_ARGS_CONSUMED` and runs `OnLoad`. The checks (`checkclasses.c`, `checkclconstraints.c`, `checkinterntable.c`, `checkmethods.c`, `checkromclasses.c`, `checkthreads.c`) verify internal VM data structure consistency. They hook GC cycle start/end (`hookGlobalGcCycleStart`/`End`) and VM shutdown and run `runAllVMChecks` at those triggers. They are debugging aids, not for production use, and add overhead at each GC.

## Management and attach

* `runtime/mgmt` builds a small library whose only OpenJ9 code is a `JNI_OnLoad` stub; the actual MXBean natives live in `runtime/jcl/common` (`mgmtclassloading.c`, `mgmtcompilation.c`, `mgmtgc.c`, `mgmtmemory.cpp`, `mgmtmempool.c`, `mgmtos.c`, `mgmtruntime.c`, `mgmtthread.c`, ...). These back both `java.lang.management` and the `com.ibm.lang.management` extensions. See [JCL integration](../jcl/java-class-library-integration.md).
* The Attach API relies on JCL natives such as `attach.c` (IPC temp directory, `chmod`) and signal handling (`sigquit.c`, `sigusr2.c`), and on the JVMTI `loadAgentLibraryOnAttach` hook installed above.

## Practical notes

* To add an event, edit the relevant `.hdf`; hookgen regenerates headers. Producers trigger it with generated `TRIGGER_J9HOOK_*` macros, and consumers register with `(*hook)->J9HookRegisterWithCallSite`.
* The `-Xdump` events in [Dumps and DDR](dtfj-ddr-and-dump-analysis.md) and the trace engine's class-load tracing are hook consumers too; see [Tracing](tracing-and-tracepoints.md).
