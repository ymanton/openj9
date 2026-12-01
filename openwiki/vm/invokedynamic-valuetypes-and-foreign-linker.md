---
type: architecture
title: Method Handles, Value Types, Continuations and Foreign Linker Support
description: VM support for newer Java features - the MethodHandle interpreter (MHInterpreter), Valhalla value type helpers and flattened fields, Loom continuations and virtual threads, and the FFI-based foreign linker (Panama) downcall and upcall support, and how they connect to the interpreter, GC and JIT.
tags: [vm, methodhandle, valhalla, value-types, loom, continuations, panama, ffi, upcall, downcall]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-f6f3995e1a2cf024ad86d874
    resource: repo://runtime/vm/CMakeLists.txt
  - id: openwiki-source-cda8b44a952d5ece7dbf95b6
    resource: repo://runtime/vm/ContinuationHelpers.cpp
  - id: openwiki-source-0bf58744b4308b466328d501
    resource: repo://runtime/vm/ForeignCallHelpers.hpp
  - id: openwiki-source-627837dc01083403619d7535
    resource: repo://runtime/vm/MHInterpreter.hpp
  - id: openwiki-source-793f13f8278264587df2a63f
    resource: repo://runtime/vm/OutOfLineINL_openj9_internal_foreign_abi_InternalDowncallHandler.cpp
  - id: openwiki-source-ac80b08bd0e0b6515e9fc100
    resource: repo://runtime/vm/OutOfLineINL_openj9_internal_foreign_abi_InternalUpcallHandler.cpp
  - id: openwiki-source-fb8d289ae782b4ad464bab83
    resource: repo://runtime/vm/UpcallVMHelpers.cpp
  - id: openwiki-source-282df9381cd2434ca9732434
    resource: repo://runtime/vm/ValueTypeHelpers.cpp
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# Method Handles, Value Types, Continuations and Foreign Linker Support

<!-- openwiki: broken internal link [../../runtime/vm] file "../../runtime/vm" does not exist. Fix the href or restore the target, then delete this comment. -->
Several recent Java platform features need dedicated VM support beyond the core interpreter described in [interpreter-and-execution-core.md](interpreter-and-execution-core.md). Each is compiled in conditionally, depending on the Java version and build flags. This page describes the VM-side pieces in [`runtime/vm`](../../runtime/vm).

| Feature | Main files | Build condition |
| --- | --- | --- |
| Method handles (interpreted) | `MHInterpreter.hpp/.inc`, `MHInterpreterFull.cpp`, `MHInterpreterCompressed.cpp` | `J9VM_OPT_METHOD_HANDLE` |
| Value types (Valhalla) | `ValueTypeHelpers.cpp/.hpp` | `J9VM_OPT_VALHALLA_VALUE_TYPES` for most paths |
| Continuations and virtual threads (Loom) | `ContinuationHelpers.cpp`, `oti/ContinuationHelpers.hpp` | `JAVA_SPEC_VERSION >= 19` |
| Foreign linker (Panama) | `ForeignCallHelpers.hpp`, `LayoutFFITypeHelpers.*`, `LayoutFFITypeTable.cpp`, `Upcall*.cpp`, `OutOfLineINL_openj9_internal_foreign_abi_*.cpp` | Java 21+ and FFI support |

## Method handles

There are two implementations of `java.lang.invoke.MethodHandle` support, selected at build time:

- With `J9VM_OPT_METHOD_HANDLE`, OpenJ9 uses its own `java.lang.invoke` implementation, together with `MHInterpreter`. Method handle kinds are listed in [`VM_MethodHandleKinds.h`](../../runtime/oti/VM_MethodHandleKinds.h).
- With `J9VM_OPT_OPENJDK_METHODHANDLE`, the OpenJDK implementation is used and the VM only specializes a few paths. Both options appear in `initsendtarget.cpp`, which gives method handle and VarHandle methods special send targets before any other target (see [interpreter-and-execution-core.md](interpreter-and-execution-core.md)).

### MHInterpreter

[`MHInterpreter.hpp`](../../runtime/vm/MHInterpreter.hpp) defines `VM_MHInterpreter`, a C++ class that runs method handle "bytecodes" in the VM instead of through compiled thunks. It is built twice (Full and Compressed), and the macros at the top of the header select the class name from `OMR_OVERRIDE_COMPRESS_OBJECT_REFERENCES`, just like the main interpreter.

- `dispatchLoop(methodHandle)` runs a method handle using the interpreter dispatch target and returns the next `VM_BytecodeAction` for the main interpreter.
- `impdep1()` implements the special `impdep1` bytecode used for handle types that need interpreter work: filter return, constructor, fold, guard-with-test and filter-arguments handles. The stack transformations are documented in the comments in the header, with details in `MHInterpreter.inc`.
- Helper accessors read handle fields, such as `getMethodHandleKind`, `getMethodHandleMethodType`, `getMethodHandleFoldPosition` and `getPrimitiveHandleModifiers`.
- Failures raise null-pointer or class-cast exceptions, represented by the `ExceptionType` and `ClassCastExceptionData` types in the header.

The JIT side of method handles is described in [`doc/compiler/methodHandles/MethodHandles.md`](../../doc/compiler/methodHandles/MethodHandles.md). That file is currently only a placeholder, with no content beyond a statement that documentation is planned. For the JIT, see [jit-compiler-architecture.md](../jit/jit-compiler-architecture.md).

## Value types (Valhalla)

[`ValueTypeHelpers.cpp`](../../runtime/vm/ValueTypeHelpers.cpp) and `ValueTypeHelpers.hpp` implement the VM operations for *value types*, which can be stored flattened inside other objects and arrays rather than as separate heap objects. The C entry points wrap the C++ `VM_ValueTypeHelpers` class and create the access-barrier and allocation helpers they need:

- Field operations: `getFlattenableField`, `putFlattenableField`, `cloneValueType`, `calculateFlattenedFieldAddresses`, and `valueTypeCapableAcmp` for reference comparison that understands value types.
- Array operations: `loadFlattenableArrayElement`, `storeFlattenableArrayElement` and `copyFlattenableArray`.
- Field metadata queries: `isFieldNullRestricted`, `isFieldFlattened`, `getFlattenableFieldOffset`, `getFlattenableFieldType`, `getFlattenableFieldSize` and lookups in the *flattened class cache* (`findIndexInFlattenedClassCache`, `findJ9ClassInFlattenedClassCache`).

The class loading side decides which fields are flattened: `createramclass.cpp` preloads field classes (`loadFlattenableFieldClasses`) and builds the `J9FlattenedClassCache` as part of the RAM class (see [class-loading-and-rom-ram-classes.md](class-loading-and-rom-ram-classes.md)). The build flag also changes generated headers: `jni.h.m4` and `jvmti.h.m4` are processed with `J9VM_OPT_VALHALLA_VALUE_TYPES` ([`runtime/CMakeLists.txt`](../../runtime/CMakeLists.txt)).

## Continuations and virtual threads (Loom)

[`ContinuationHelpers.cpp`](../../runtime/vm/ContinuationHelpers.cpp) is added to the build when `JAVA_SPEC_VERSION` is at least 19 ([`runtime/vm/CMakeLists.txt`](../../runtime/vm/CMakeLists.txt)). It implements `jdk.internal.vm.Continuation` natively. A continuation is a stack segment that can be unmounted from a carrier thread and remounted later.

- Lifecycle: `createContinuation`, `enterContinuation` (mount), `yieldContinuation` (unmount), `freeContinuation` and `recycleContinuation`. Native-side state is kept in a `J9VMContinuation`, and the Java object's state field uses `ContinuationState` bits such as *started* and *last unmount*, handled by inline helpers in [`runtime/oti/ContinuationHelpers.hpp`](../../runtime/oti/ContinuationHelpers.hpp).
- GC interaction: `synchronizeWithConcurrentGCScan` lets a continuation be mounted safely while a concurrent GC scans its stack. `walkContinuationStackFrames` and `walkAllStackFrames` extend stack walking to unmounted continuations by iterating over continuation objects in the heap (see [garbage-collection.md](../gc/garbage-collection.md)).
- Pinning: `isPinnedContinuation` and `preparePinnedVirtualThreadForMount`/`ForUnmount` handle virtual threads pinned by monitors or native frames. Monitor ownership is moved with the continuation (`detachMonitorInfo`, `updateMonitorInfo`, `walkFrameMonitorEnterRecords`).
- JVMTI and tooling: `acquireVThreadInspector`, `releaseVThreadInspector`, `enterVThreadTransitionCritical` and `exitVThreadTransitionCritical` coordinate inspectors with mount and unmount transitions. See [hooks-events-and-jvmti.md](../diagnostics/hooks-events-and-jvmti.md).
- Wait and notify for virtual threads are supported by lists of virtual threads to unblock (`takeVirtualThreadListToUnblock`).

A build option, `J9VM_PROF_CONTINUATION_ALLOCATION`, adds timing of continuation allocation.

## Foreign linker (Panama)

The foreign function and memory API in OpenJ9 is implemented with **libffi** for the downcall path and with JIT-generated thunks for upcalls. The Java classes live under `openj9.internal.foreign.abi` in the class library (see [java-class-library-integration.md](../jcl/java-class-library-integration.md)). The relevant VM parts are:

**Downcalls (Java to native).** [`OutOfLineINL_openj9_internal_foreign_abi_InternalDowncallHandler.cpp`](../../runtime/vm/OutOfLineINL_openj9_internal_foreign_abi_InternalDowncallHandler.cpp) implements natives of `InternalDowncallHandler`. They resolve required fields, build a libffi call interface (`ffi_prep_cif`, or `ffi_prep_cif_var` for varargs) and set up native-invoke caches. [`LayoutFFITypeHelpers`](../../runtime/vm/LayoutFFITypeHelpers.cpp) converts a memory layout description to libffi `ffi_type` structures for structs and arrays (`getStructFFIType`, `getArrayFFIType`) and frees them. [`ForeignCallHelpers.hpp`](../../runtime/vm/ForeignCallHelpers.hpp) defines the capturable call states (`J9_CAPTURE_ERRNO`, `J9_CAPTURE_GET_LAST_ERROR`, `J9_CAPTURE_WSA_LAST_ERROR`). Their bit values must match `jdk.internal.foreign.abi.CapturableState` in the JDK.

**Upcalls (native to Java).** [`OutOfLineINL_openj9_internal_foreign_abi_InternalUpcallHandler.cpp`](../../runtime/vm/OutOfLineINL_openj9_internal_foreign_abi_InternalUpcallHandler.cpp) fills a `J9UpcallMetaData` and asks the JIT to generate a native thunk through `createUpcallThunk`. The thunk's address is what native code calls. The thunk stores the metadata pointer, and thunk memory is managed by [`UpcallThunkMem.cpp`](../../runtime/vm/UpcallThunkMem.cpp). When invoked, the thunk calls one of the `native2InterpJavaUpcall*` functions in [`UpcallVMHelpers.cpp`](../../runtime/vm/UpcallVMHelpers.cpp). There are variants by return kind (`0`, `1`, `J`, `F`, `D` and `Struct`), all backed by `native2InterpJavaUpcallImpl`. It attaches or finds the current Java thread (`getCurrentThread`), converts arguments, including memory addresses and segments (`createMemAddressObject`, `createMemSegmentObject`), calls the Java target, and converts the return value (`convertUpcallReturnValue`). `UpcallExceptionHandler.cpp` handles exceptions that escape the upcall target.

<!-- openwiki: broken internal link [../../runtime/oti] file "../../runtime/oti" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../runtime/tests/clinkerffi] file "../../runtime/tests/clinkerffi" does not exist. Fix the href or restore the target, then delete this comment. -->
The JIT is involved in thunk generation and can inline the downcall path. See `FFIUpcallThunkGenHelpers.hpp` in [`runtime/oti`](../../runtime/oti) and [jit-compiler-architecture.md](../jit/jit-compiler-architecture.md). Tests are in [`runtime/tests/clinkerffi`](../../runtime/tests/clinkerffi) (see [test-framework.md](../testing/test-framework.md)).
