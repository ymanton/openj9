---
type: architecture
title: Bytecode Interpreter, Method Dispatch and VM Access
description: How OpenJ9 executes bytecodes - the templated BytecodeInterpreter in full and compressed variants, send targets, FastJNI and out-of-line INL natives, VM access and exclusive access, object monitors and lockwords, stack walking, exception handling, and interpreter to JIT transitions.
tags: [vm, interpreter, bytecode, send-target, fastjni, vm-access, monitors, stackwalk, exceptions]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-a2120a40df32634fff9f8712
    resource: repo://doc/features/ObjectLockword.md
  - id: openwiki-source-a5bbade2eed9955d2a79e3d8
    resource: repo://runtime/codert_vm/jswalk.c
  - id: openwiki-source-4d8aeaabec2715727f7f9090
    resource: repo://runtime/vm/BytecodeInterpreterFull.cpp
  - id: openwiki-source-f6f3995e1a2cf024ad86d874
    resource: repo://runtime/vm/CMakeLists.txt
  - id: openwiki-source-983cb92f522c1a8bac5c42d1
    resource: repo://runtime/vm/DebugBytecodeInterpreterFull.cpp
  - id: openwiki-source-91fced27dff684e2c3f97e5d
    resource: repo://runtime/vm/exceptionsupport.c
  - id: openwiki-source-dd9689efa309ce2fa4f64d52
    resource: repo://runtime/vm/FastJNI.cpp
  - id: openwiki-source-8db737c397ddb21d5b7c2c04
    resource: repo://runtime/vm/initsendtarget.cpp
  - id: openwiki-source-b43c13953c5d0daff6f596b0
    resource: repo://runtime/vm/jvminit.c
  - id: openwiki-source-59ebd543be9c2fbde404320f
    resource: repo://runtime/vm/ObjectMonitor.cpp
  - id: openwiki-source-9a56bd5bdfb0edad5e5f2a58
    resource: repo://runtime/vm/swalk.c
  - id: openwiki-source-046dc6ef69266a5674c81f60
    resource: repo://runtime/vm/VMAccess.cpp
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# Bytecode Interpreter, Method Dispatch and VM Access

<!-- openwiki: broken internal link [../../runtime/vm] file "../../runtime/vm" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../runtime/codert_vm] file "../../runtime/codert_vm" does not exist. Fix the href or restore the target, then delete this comment. -->
The execution core of OpenJ9 is in [`runtime/vm`](../../runtime/vm), with the JIT-facing support in [`runtime/codert_vm`](../../runtime/codert_vm). This page covers the interpreter, how methods are dispatched, native call shortcuts, the VM access protocol that coordinates Java threads with the GC and other services, synchronization, stack walking and exception handling. The JIT side is covered in [jit-compiler-architecture.md](../jit/jit-compiler-architecture.md).

## The bytecode interpreter

### Templated C++ loop

The interpreter is written once and instantiated several times:

- [`BytecodeInterpreter.hpp`](../../runtime/vm/BytecodeInterpreter.hpp) (about 12,500 lines) defines the interpreter class with one method per bytecode and many helper methods for method sends, resolution, monitors, field access and so on.
- [`BytecodeInterpreter.inc`](../../runtime/vm/BytecodeInterpreter.inc) is a small instantiation template. A wrapper file defines `LOOP_NAME` and `INTERPRETER_CLASS` and includes it.
- [`BytecodeInterpreterFull.cpp`](../../runtime/vm/BytecodeInterpreterFull.cpp) defines `bytecodeLoopFull` (class `VM_BytecodeInterpreterFull`) for full-width object references. It is built when `OMR_GC_FULL_POINTERS` is set. [`BytecodeInterpreterCompressed.cpp`](../../runtime/vm/BytecodeInterpreterCompressed.cpp) defines `bytecodeLoopCompressed` for compressed references, and is built when compressed pointers are enabled.
- `DebugBytecodeInterpreterFull.cpp` and `DebugBytecodeInterpreterCompressed.cpp` produce the debug variants, `debugBytecodeLoopFull` and `debugBytecodeLoopCompressed`. These variants report breakpoints, single-step and similar events, which the non-debug variants omit for speed.
- [`MHInterpreter.hpp`](../../runtime/vm/MHInterpreter.hpp), `MHInterpreter.inc` and the Full/Compressed wrappers implement a separate interpreter for method handle thunks (see [invokedynamic-valuetypes-and-foreign-linker.md](invokedynamic-valuetypes-and-foreign-linker.md)).

The VM chooses which loop to run once at startup. `jvminit.c` stores the selected function pointer in `vm->bytecodeLoop`, based on whether the VM is in debug mode and on `J9JAVAVM_COMPRESS_OBJECT_REFERENCES(vm)` (see [jvm-startup-and-shutdown.md](jvm-startup-and-shutdown.md)). Because the same source is compiled twice for the two reference widths, interpreter code uses macros and helper types so that object slot accesses compile correctly in both cases.

### Native "C interpreter" entry

Each CPU family has an assembler glue file, generated from m4: `xcinterp.m4` (x86), `pcinterp.m4` (POWER), `zcinterp.m4` (s390x), `armcinterp.m4`, `arm64cinterp.m4` and `riscvcinterp.m4`. They define `cInterpreter`, the entry that sets up a C frame and the registers the interpreter loop expects. The JIT-to-VM native helpers have their own per-architecture m4 files in `codert_vm` (`xnathelp.m4`, `pnathelp.m4` and others).

### Send targets

Every `J9Method` has a `methodRunAddress` that tells the interpreter how to start running it. The value is either a real code address, such as a JIT-compiled body, or an encoded *send target* tag (`J9_BCLOOP_ENCODE_SEND_TARGET`). [`initsendtarget.cpp`](../../runtime/vm/initsendtarget.cpp) assigns them in `initializeMethodRunAddress`:

1. Method handle and VarHandle methods get special targets first.
2. If the `J9HOOK_VM_INITIALIZE_SEND_TARGET` hook is set, listeners (the JIT, see [jit-compilation-control.md](../jit/jit-compilation-control.md)) may set `methodRunAddress` themselves.
3. Otherwise `initializeMethodRunAddressNoHook` picks one: abstract methods get "unsatisfied or abstract"; native methods get "bind native"; methods that use a large amount of stack get the "large" target; debug mode uses the "zeroing" target; `Object.<init>` gets an empty or normal object-constructor target; synchronized methods get the sync or sync-static target; everything else gets the generic "non-sync" target.

The method's `extra` field starts as `J9_STARTPC_NOT_TRANSLATED`, and the JIT later stores invocation counts or compiled code start PCs in it (see [jit-compilation-control.md](../jit/jit-compilation-control.md)).

## Native methods

Native methods can run through three paths of increasing cost.

- **FastJNI** ([`FastJNI.cpp`](../../runtime/vm/FastJNI.cpp) and `FastJNI_<class>.cpp`) lets the VM implement selected JNI natives as direct C functions that skip the normal JNI call setup. `FastJNI.cpp` defines the class table `fastJNINatives`, covering `J9VMInternals`, `Class`, `Object`, `System`, `Thread`, `String`, `Throwable`, `ClassLoader`, `Reference`, `reflect.Array`, `MethodHandle`, `com.ibm.oti.vm.VM` and both `sun.misc.Unsafe` and `jdk.internal.misc.Unsafe`. It also removes JVMTI native method prefixes when matching, so wrapped natives still bind to the fast version.
- **Out-of-line INL natives** (`OutOfLineINL_*.cpp` and `OutOfLineINL.hpp`) implement internal natives that the interpreter loop calls inline with its own frame handling. Examples are `JITHelpers`, `jdk.internal.misc.Unsafe`, `com.ibm.oti.vm.VM` (snapshot builds only) and the foreign-linker downcall and upcall handlers.
- **Regular JNI** goes through `jnicsup.cpp`, which handles the JNI call-out and native frame bookkeeping, and `callin.cpp` for calls from native into Java (`sendClinit`, `sendLoadClass`, `buildCallInStackFrame` and similar).

## VM access

Java threads are in one of two states: running Java code and *holding VM access*, or running native or blocked code *without* VM access. Anything that must see a consistent heap or thread state, such as GC, class redefinition or thread suspension, takes **exclusive VM access**, which waits until every other thread has released VM access or reached a safe point. [`VMAccess.cpp`](../../runtime/vm/VMAccess.cpp) implements this:

- Thread-level: `internalAcquireVMAccess`, `internalReleaseVMAccess`, the `...NoMutex` and `...WithMask` variants, `internalTryAcquireVMAccess`, and the JNI transitions `internalEnterVMFromJNI` and `internalExitVMToJNI`.
- Exclusive: `acquireExclusiveVMAccess` and `releaseExclusiveVMAccess` (including statistics through `initializeExclusiveVMAccessStats`), and `acquireExclusiveVMAccessFromExternalThread` for threads that are not Java threads.
- Metronome (real-time GC) variants: `requestExclusiveVMAccessMetronome` and friends.
- `mustHaveVMAccess` supports assertions.

Threads announce a pending halt request through a flags word on the `J9VMThread`. The interpreter checks it at yield points, such as method entry and backward branches, and the JIT inserts equivalent async checks. The GC relies on this mechanism (see [garbage-collection.md](../gc/garbage-collection.md)). The JIT's compilation threads also acquire and release VM access as needed.

## Object monitors and lockwords

Each object has a lockword used for `synchronized`. [`ObjectMonitor.cpp`](../../runtime/vm/ObjectMonitor.cpp) implements slow paths, such as `objectMonitorEnterNonBlocking`, `objectMonitorEnterBlocking`, `spinOnFlatLock` and `spinOnTryEnter`. Fast paths are inlined in the interpreter and in JIT code. [`doc/features/ObjectLockword.md`](../../doc/features/ObjectLockword.md) documents the formats and state transitions:

- A 64-bit lockword has a thread ID field, a recursion count and flag bits. The "original" format has a reservation bit, a flat-lock-contention bit and an inflated bit. The "current" format adds a learning bit and shrinks the count field.
- *Lock reservation* lets the owning thread lock with plain loads and stores instead of CAS. Another thread locking the object triggers an expensive cancellation of the reservation.
- When the recursion count would overflow or contention occurs, the lock is *inflated* to a full monitor.

The bit layout is defined in `runtime/oti/j9nonbuilder.h`.

## Stack walking

The VM stack walker [`swalk.c`](../../runtime/vm/swalk.c) walks Java stack frames of both interpreted and JIT-compiled methods. `walkStackFrames` drives it with a `J9StackWalkState` that holds flags (what to walk: object slots, frame iteration, JIT-frame handling) and callbacks (`frameWalkFunction`, `objectSlotWalkFunction`). It has separate handling for bytecode frames (`walkBytecodeFrame`, using stack maps), method frames, JNI call-in frames, JIT resolve frames and JNI call-out frames. GC uses it to find roots, exceptions use it to find handlers, and JVMTI and the JIT use it as well. `linearswalk.c` is a linear stack walker that `swalk.c` includes. For JIT frames the walker calls `jitWalkStackFrames` in [`codert_vm/jswalk.c`](../../runtime/codert_vm/jswalk.c), which uses the JIT metadata (`J9JITExceptionTable`) to find GC maps and inlined call information.

## Exceptions

[`exceptionsupport.c`](../../runtime/vm/exceptionsupport.c) has the VM's exception support:

- `setCurrentException`, `setCurrentExceptionNLS`, `setCurrentExceptionUTF` and `setCurrentExceptionWithCause` create and throw exceptions from VM code.
- `exceptionHandlerSearch` is a stack-walk callback that finds a catching handler in each frame (it uses `isExceptionTypeCaughtByHandler`), and also handles JIT frames, including decompiled frames (`decompStackHeadSearch`).
- Exception-from-JIT variants such as `setCurrentExceptionFromJIT` are in `codert_vm/cnathelp.cpp`. See also [`ExceptionHandling.md`](../../doc/compiler/runtime/ExceptionHandling.md) for how the JIT's runtime and compilation errors are handled, which is separate from Java exceptions.

## Interpreter and JIT transitions

- **Interpreter to JIT.** When a method's `methodRunAddress` is a compiled code address, the interpreter's send logic jumps to it. The VM-side thunks and helper code are in `codert_vm`.
- **JIT to interpreter.** Compiled code calls interpreted callees through helpers in `cnathelp.cpp` and the `*nathelp.m4` files. The JIT builds a *JIT resolve frame* when it calls into the VM (`buildJITResolveFrameWithPC`, `restoreJITResolveFrame`), so the stack walker and GC can see its state.
- **Decompilation.** When compiled code becomes invalid, for example because of OSR or class redefinition, `decomp.cpp` converts the frames back to interpreter frames. This lets JIT assumptions be broken safely. See [`OSR.md`](../../doc/compiler/osr/OSR.md) and [jit-compilation-control.md](../jit/jit-compilation-control.md).
- **Dynamic loop transfer.** `codert_vm/dlt.c` lets an interpreted loop jump into compiled code mid-method.

## Related pages

- Class state that the interpreter relies on, such as vtables and constant pools: [class-loading-and-rom-ram-classes.md](class-loading-and-rom-ram-classes.md).
- Hooks and events triggered from the interpreter: [hooks-events-and-jvmti.md](../diagnostics/hooks-events-and-jvmti.md).
