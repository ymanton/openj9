---
type: architecture
title: Class Loading, Verification and ROM/RAM Classes
description: The OpenJ9 class definition pipeline - finding class bytes (class path, modules, jimage), parsing class files, building ROM classes, creating RAM classes with vtables and itables, bytecode verification, class initialization and the modularity tables.
tags: [vm, class-loading, rom-class, ram-class, verification, bcutil, bcverify, modules, jimage]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-4444b4002868f1913f435a18
    resource: repo://runtime/bcutil/defineclass.c
  - id: openwiki-source-8889b318da865e5be6f8c8cc
    resource: repo://runtime/bcutil/dynload.c
  - id: openwiki-source-46273173e4b010b0979555e6
    resource: repo://runtime/bcutil/jimageintf.c
  - id: openwiki-source-20857e5b58f9182de93b34a2
    resource: repo://runtime/bcutil/ROMClassBuilder.cpp
  - id: openwiki-source-f33e7a282ccfc7b58e7cab38
    resource: repo://runtime/bcverify/bcverify.c
  - id: openwiki-source-fa6f8d44bdcd70eff4f8c9ce
    resource: repo://runtime/vm/ClassInitialization.cpp
  - id: openwiki-source-eb8b55ae74172cc39f7b6bbf
    resource: repo://runtime/vm/classsupport.cpp
  - id: openwiki-source-da600685f9b41fce02ccff26
    resource: repo://runtime/vm/createramclass.cpp
  - id: openwiki-source-96b5f52cf0f868641901d531
    resource: repo://runtime/vm/ModularityHashTables.c
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# Class Loading, Verification and ROM/RAM Classes

OpenJ9 turns class files into two in-memory forms:

- A **ROM class** (`J9ROMClass`) is an immutable, relocatable, compact representation of the class file. It uses self-relative pointers (SRPs), so it can be stored in the shared classes cache and mapped at different addresses by different JVMs. See [shared-classes-cache.md](shared-classes-cache.md).
- A **RAM class** (`J9Class`) is the mutable per-JVM runtime structure. It points to the ROM class and adds the vtable, itables, static slots, the class loader, the initialization state, JIT-related fields and so on.

One ROM class can back many RAM classes, for example in different class loaders.

The code is split across several directories:

| Directory | Responsibility |
| --- | --- |
<!-- openwiki: broken internal link [../../runtime/bcutil] file "../../runtime/bcutil" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`runtime/bcutil`](../../runtime/bcutil) | Class file reading and ROM class building, the dynamic loader, jimage access. |
<!-- openwiki: broken internal link [../../runtime/bcverify] file "../../runtime/bcverify" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`runtime/bcverify`](../../runtime/bcverify) | Static class-structure checks and bytecode verification (the type-checking and type-inferencing verifiers). |
<!-- openwiki: broken internal link [../../runtime/verutil] file "../../runtime/verutil" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`runtime/verutil`](../../runtime/verutil) | Shared helpers for verification, such as class file error reporting and signature checks. |
<!-- openwiki: broken internal link [../../runtime/vm] file "../../runtime/vm" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`runtime/vm`](../../runtime/vm) | Class loader interaction, RAM class creation, class initialization, modules and packages. |
<!-- openwiki: broken internal link [../../runtime/shared_common] file "../../runtime/shared_common" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`runtime/shared_common`](../../runtime/shared_common) | The shared classes cache, which stores ROM classes. |

## Overview of the pipeline

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: a semicolon inside a label breaks rendering; rephrase the label. -->
```text
flowchart TD
    A[Class lookup request<br/>loadNonArrayClass / internalFindClass*] --> B{Already loaded<br/>in class table?}
    B -- yes --> Z[Return J9Class]
    B -- no --> C[Find class bytes<br/>dynload.c: module, bootstrap path,<br/>jimage, classpath entry; or Java loadClass]
    C --> D[internalDefineClass<br/>defineclass.c]
    D --> E{ROM class in shared cache?}
    E -- yes --> G[Use cached J9ROMClass]
    E -- no --> F[Parse class file: cfreader.c<br/>ClassFileParser, ClassFileOracle<br/>ROMClassBuilder]
    F --> G
    G --> H[createramclass.cpp<br/>RAM class: vtable, itables,<br/>statics, class loader entry]
    H --> I[Link and verify<br/>bcverify, ClassInitialization.cpp]
    I --> J[Initialize class<br/>run clinit]
```

## Finding the class: `vm/classsupport.cpp` and `bcutil/dynload.c`

`classsupport.cpp` implements the VM's class lookup APIs, including `internalFindClassUTF8`, `internalFindClassInModule`, `internalFindClassString` and the array class helpers. A lookup first checks the class loader's class hash table (`peekClassHashTable`). If the class is missing, `loadNonArrayClass` loads it:

- For the bootstrap loader, the VM searches directly through `dynload.c`: `searchClassInModule` for a module, `searchClassInBootstrapClassPath`, `searchClassInPatchPaths` for `--patch-module`, and `searchClassInCPEntry` for each class path entry. Entries may be directories, zip or jar files (read through the `j9zip` library, see [port-and-thread-libraries.md](../platform/port-and-thread-libraries.md)), or the runtime image.
- For other loaders, `callLoadClass` calls the Java `loadClass` method.
- Concurrent requests for the same class from different threads are arbitrated using a *contended load table* (`contendedLoadTableAdd`, `waitForContendedLoadClass` and related functions), so that only one thread defines a class and the others wait.

**Class path APIs.** `classloadersearch.c` provides `addToBootstrapClassLoaderSearch`, `addToSystemClassLoaderSearch` and `addZipToLoader`. They are used for `-Xbootclasspath` style options and for JVMTI's class path additions.

**jimage.** On Java 9 and later, the system modules live in a `modules` jimage file. [`jimageintf.c`](../../runtime/bcutil/jimageintf.c) loads `libjimage` (`loadJImageLib`) and wraps its API (`jimageOpen`, `jimageFindResource`, `jimageGetResource`, `jimagePackageToModule`). `readFileFromJImage` in `dynload.c` uses these functions to read class bytes. [`jimagereader.c`](../../runtime/bcutil/jimagereader.c) is a standalone jimage reader.

## Defining the class: `bcutil/defineclass.c`

`internalDefineClass` is the common entry for defining a class from bytes, whether from the VM's own class path search, `ClassLoader.defineClass`, `Lookup.defineClass`, hidden or anonymous classes, or instrumentation. It:

- checks for an existing class with the same name in the loader (`checkForExistingClass`),
- preloads the superclass if needed (`preloadSuperClass`),
- calls `internalLoadROMClass` to get a ROM class,
- reports class load events (`reportROMClassLoadEvents`; see [hooks-events-and-jvmti.md](../diagnostics/hooks-events-and-jvmti.md)),
- then asks `createramclass.cpp` for the RAM class.

`internalLoadROMClass` first looks in the shared classes cache where applicable (`classCouldPossiblyBeShared`). It then goes to `callDynamicLoader` and `createROMClassFromClassFile` if the ROM class must be built. Class file bytes can be transformed by JVMTI class file load hooks before parsing (`callDynamicLoader` receives flags saying whether the bytes were replaced by retransform-incapable or retransform-capable agents).

## Parsing and ROM class building: `bcutil`

Reading and checking a class file is done in layers:

1. **`cfreader.c`** reads the raw class file into a `J9CfrClassFile` structure. It has functions such as `readPool`, `readFields`, `readMethods` and `readAttributes`, plus the format checks `checkPool`, `checkFields` and `checkMethods`. It also guards against stack overflow in deeply nested structures.
2. **`ClassFileParser`** and **`ClassFileOracle`** (C++) analyze the parsed class file. The oracle answers questions about it, such as which constant pool entries are used, which attributes are present and what the field and method layouts need.
3. **`ROMClassBuilder`** ([`ROMClassBuilder.cpp`](../../runtime/bcutil/ROMClassBuilder.cpp)) takes the parsed class file and builds the ROM class. `buildROMClass` drives the phases. `prepareAndLaydown` and `finishPrepareAndLaydown` compute sizes and then write the final layout. Supporting classes include `ConstantPoolMap` and `SRPOffsetTable`/`SRPKeyProducer` (self-relative pointer handling), `StringInternTable` and `ROMClassStringInternManager`, `ROMClassWriter` (writing), `BufferManager` and several allocation strategies (shared cache segments, supplied buffer or port-library allocation).
4. **`ROMClassCreationContext`** carries options for one build: whether to share the result, whether class bytes were modified, and whether it is an anonymous or hidden class.

`ClassFileWriter` can regenerate class file bytes from an existing ROM class; `ROMClassBuilder.cpp` uses it for that purpose. `jsrinliner.c` in the same directory handles inlining of old-style JSR/RET subroutines.

## Verification

Verification happens at two points.

1. **Static class-structure verification** runs while building the ROM class. `ROMClassBuilder` receives `j9bcv_verifyClassStructure` as a callback (when verification buffers exist). It is implemented by `bcverify/staticverify.c`, which checks things such as opcodes, branch targets and constant pool references. `verutil/chverify.c` and `sigverify.c` hold shared checks for names and signatures.
2. **Bytecode verification** runs when a class is linked. `performVerification` in [`ClassInitialization.cpp`](../../runtime/vm/ClassInitialization.cpp) calls `j9bcv_verifyBytecodes` from [`bcverify.c`](../../runtime/bcverify/bcverify.c) (`vm->bytecodeVerificationData`). It uses the `StackMapTable` type-checking verifier for new class files, simulating each method's stack through `simulateStack`, merging stacks at branch targets (`mergeStacks`, `mergeObjectTypes`) and using stack maps decoded with `decompressStackMaps`. `rtverify.c` holds runtime verification checks, and `classrelationships.c` records parent/child class relationships that the verifier assumed (`j9bcv_recordClassRelationship`). `clconstraints.c` records and checks class-loading constraints between loaders. Failures are turned into readable messages by `verifyerrstring.c`.

Which classes get verified is controlled by the `-Xverify` options parsed in `bcverify.c` (`setVerifyState`, `parseOptions`). There are also verification-stack functions to detect cycles in class loading and verification (`verifyClassLoadingStack`, `isCyclePresentInVerification`).

## Creating the RAM class: `vm/createramclass.cpp`

`internalCreateRAMClassFromROMClassImpl` is the central function. It takes a `J9ROMClass` and builds the RAM class. Main steps:

- Mark and count interfaces (`markInterfaces`) and build itables (`createITable`, `initializeRAMClassITable`, `addITableMethods`).
- Compute the vtable: `computeVTable` walks the ROM methods and the superclass vtable (`processVTableMethod`, `copyVTable`) and handles default methods from interfaces using equivalence sets (`addInterfaceMethods`, `processEquivalentSets`). It reports illegal overrides such as overriding a final method.
- Fill JIT vtable slots (`fillJITVTableSlot`) so compiled code can call through the vtable.
- Allocate the RAM class from class memory segments (`allocateRAMClassFragmentFromFreeList`, `allocateFreeListBlock`), reusing free fragments where possible. `classseg.c` provides `allocateClassMemorySegment`.
- For value types, preload and flatten field classes (`loadFlattenableFieldClasses`); see [invokedynamic-valuetypes-and-foreign-linker.md](invokedynamic-valuetypes-and-foreign-linker.md).
- Register the class in the loader's class table and trigger load events.

Array classes are created separately by `internalCreateArrayClass*` in `classsupport.cpp`. The ROM-class forms of primitive types and arrays come from [`romclasses.c`](../../runtime/vm/romclasses.c) (`initializeROMClasses`, `internalCreateBaseTypePrimitiveAndArrayClasses`).

Class access checks and loader constraints are applied during creation, including package access checks (`checkPackageAccess`) and loader constraints on overriding methods (`j9bcv_checkClassLoadingConstraintsForSignature`).

## Class initialization

[`ClassInitialization.cpp`](../../runtime/vm/ClassInitialization.cpp) implements the state machine that takes a class from loaded to verified, prepared and initialized. `classInitStateMachine` moves a class through the states. `prepareClass` and `initializeClass` are the entry points. The initialization lock (`enterInitializationLock`) serializes `<clinit>`, and `setInitStatus` records progress, including failure. `internalRunPreInitInstructions` in `classsupport.cpp` prepares a class's zeroed RAM constant pool entries (such as method types) before the class is used.

## Modules and packages

Java 9+ modules are tracked in the VM by hash tables defined in [`ModularityHashTables.c`](../../runtime/vm/ModularityHashTables.c): a module-name table, a module-pointer table, a package table and a module extra-info table. `findModuleForPackage` and `findModuleInfoForModule` map package names to modules. Class lookups in a named module use `internalFindClassInModule` and `searchClassInModule`.

## Unloading

Classes are unloaded by the garbage collector when their class loader is collected; see [garbage-collection.md](../gc/garbage-collection.md). The VM hooks `J9HOOK_VM_CLASSES_UNLOAD` and the later internal unload hook let components such as the verifier (`bcvHookClassesUnload`) and the JIT drop cached state. The JIT's class-unload handling is described in [jit-compilation-control.md](../jit/jit-compilation-control.md).

## Where to look

| Task | Start in |
| --- | --- |
| Class file format error | `bcutil/cfreader.c`, `bcutil/verifyerrstring.c` |
| Wrong class layout or ROM class content | `bcutil/ROMClassBuilder.cpp`, `ROMClassWriter.cpp` |
| `VerifyError` | `bcverify/bcverify.c`, `staticverify.c` |
| Vtable or itable bugs, default methods | `vm/createramclass.cpp` |
| Class loader hang or duplicate definition | `vm/classsupport.cpp` (contended load table), `bcutil/defineclass.c` |
| Initialization order problems | `vm/ClassInitialization.cpp` |
