---
type: architecture
title: Shared Classes Cache (SCC)
description: How the shared classes cache is organized and implemented - the j9shr DLL and J9VMDllMain stages, SH_CacheMap and SH_CompositeCacheImpl, the persistent (mmap) and non-persistent (SysV) OS cache backings, the six data managers and item types, layering, options, the Java helper API, JIT/AOT use, and the tests.
tags: [shared-classes, scc, cache, aot, rom-class, mmap, sysv, xshareclasses]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-058353d0f2bf5da16d92e992
    resource: repo://doc/features/SharedClassesCache.md
  - id: openwiki-source-182c8463b6cc42b79c1abc11
    resource: repo://jcl/src/openj9.sharedclasses/share/classes/module-info.java
  - id: openwiki-source-8d1c59033b28bf2b92df5e83
    resource: repo://runtime/oti/shcdatatypes.h
  - id: openwiki-source-93589b985b74d3fef8c85b61
    resource: repo://runtime/shared_common/CacheMap.cpp
  - id: openwiki-source-a9eceb15fa84b52ace7874b2
    resource: repo://runtime/shared_common/CMakeLists.txt
  - id: openwiki-source-20934ffef7c1367ba176a14e
    resource: repo://runtime/shared_common/CompositeCacheImpl.hpp
  - id: openwiki-source-5f80f75bb0ba579da1b9041d
    resource: repo://runtime/shared_common/Managers.hpp
  - id: openwiki-source-0436a18b4f19621fd1896e9a
    resource: repo://runtime/shared_common/OSCache.cpp
  - id: openwiki-source-a46c44c7bdd2247e0ca37ec2
    resource: repo://runtime/shared_common/shrinit.cpp
  - id: openwiki-source-9691f184543f14ba18e5c93c
    resource: repo://runtime/shared/CMakeLists.txt
  - id: openwiki-source-7fb7fb24d0af872631a92072
    resource: repo://runtime/shared/shrclssup.c
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# Shared Classes Cache (SCC)

The shared classes cache (SCC) lets several JVMs on one machine share data. It is enabled and tuned with `-Xshareclasses`. The cache stores **ROM classes**, the classpath and scope information that identifies them, **AOT-compiled method bodies** and JIT hints, and arbitrary byte or attached data. A later JVM can then load classes without re-parsing class files, and can reuse compiled code (see [../jit/aot-compilation-and-relocation.md](../jit/aot-compilation-and-relocation.md) and [class-loading-and-rom-ram-classes.md](class-loading-and-rom-ram-classes.md)). The official option documentation is outside this repository, and the in-repo feature note is [`doc/features/SharedClassesCache.md`](../../doc/features/SharedClassesCache.md).

## Source layout

| Directory | Contents |
|---|---|
<!-- openwiki: broken internal link [../../runtime/shared] file "../../runtime/shared" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`runtime/shared`](../../runtime/shared) | The `j9shr` shared library. It contains only [`shrclssup.c`](../../runtime/shared/shrclssup.c), which holds the DLL's `J9VMDllMain`. It links `j9shrcommon`, `j9shrutil`, `j9thr` and `j9zip`. |
<!-- openwiki: broken internal link [../../runtime/shared_common] file "../../runtime/shared_common" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`runtime/shared_common`](../../runtime/shared_common) | The implementation, built as the static library `j9shrcommon`: `CacheMap`, `CompositeCacheImpl`, the OS cache classes, the managers, option parsing in `shrinit.cpp`, and cache utilities in `CacheLifecycleManager.cpp`. Public headers (for example `SCStoreTransaction.hpp`, `SCQueryFunctions.h`) are in its `include` directory. |
<!-- openwiki: broken internal link [../../runtime/shared_util] file "../../runtime/shared_util" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`runtime/shared_util`](../../runtime/shared_util) | Small shared helpers such as `classpathcache.c` and `shcdatautils.c`. |
| [`runtime/oti/shcdatatypes.h`](../../runtime/oti/shcdatatypes.h) | On-cache record types (`ShcItem`, `ShcItemHdr`) and the `TYPE_*` constants. |
<!-- openwiki: broken internal link [../../runtime/port/sysvipc] file "../../runtime/port/sysvipc" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`runtime/port/sysvipc`](../../runtime/port/sysvipc) | Port-library SysV shared memory (`j9shmem.c`) and semaphore (`j9shsem.c`) wrappers used by the non-persistent cache. See [../platform/port-and-thread-libraries.md](../platform/port-and-thread-libraries.md). |
<!-- openwiki: broken internal link [../../jcl/src/openj9.sharedclasses] file "../../jcl/src/openj9.sharedclasses" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`jcl/src/openj9.sharedclasses`](../../jcl/src/openj9.sharedclasses) | The Java-facing API in package `com.ibm.oti.shared` (module `openj9.sharedclasses`). |
| [`runtime/compiler/env/J9SharedCache.cpp`](../../runtime/compiler/env/J9SharedCache.cpp) | JIT-side access through `TR_J9SharedCache`. |

## Startup through `J9VMDllMain`

The cache participates in VM startup as a normal VM DLL (see [jvm-startup-and-shutdown.md](jvm-startup-and-shutdown.md)). In [`shrclssup.c`](../../runtime/shared/shrclssup.c):

- On the first call, `J9VMDllMain` parses `-Xshareclasses` into `vm->sharedCacheAPI` and builds the runtime flags. `j9shr_isPlatformDefaultPersistent` sets the default cache type. It returns true everywhere except z/OS and z/TPF, which do not support persistent caches.
- `DLL_LOAD_TABLE_FINALIZED`: if the options include `none`, the DLL is flagged `FORCE_UNLOAD`, so `-Xshareclasses:none` leaves no trace.
- `ALL_VM_ARGS_CONSUMED`: consumes the `-Xshareclasses` argument and sets `vm->sharedClassConfig` to NULL until initialization.
- `ALL_LIBRARIES_LOADED`: initializes the zip library through `initZipLibrary`, because cached classpath entries are zip or jar files.
- `JIT_INITIALIZED`: the real initialization. It calls `j9shr_init`, and on success marks the system class loader with `J9CLASSLOADER_SHARED_CLASSES_ENABLED`. Unless `-Xnolinenumbers` was given, it also adds `J9VM_DEBUG_ATTRIBUTE_RECORD_ALL` so that debug data is stored. A `nonfatal` failure returns OK and lets the JVM continue without a cache.
- `LIBRARIES_ONUNLOAD` and `JVM_EXIT_STAGE`: call `j9shr_guaranteed_exit`. `HEAP_STRUCTURES_FREED` calls `j9shr_shutdown`.

Utility invocations such as `-Xshareclasses:listAllCaches` or `destroy` are handled by the same parser. A parse result of `RESULT_DO_UTILITIES` means that no cache is attached for the run.

Phase changes reach the cache through `sharedClassConfig->jvmPhaseChange`, including the `J9VM_PHASE_LATE_SCC_DISCLAIM` phase that is delivered to the cache only.

When the JITServer AOT cache layer is in use (`J9VM_OPT_JITSERVER`), `shouldEnableJITServerAOTCacheLayer` decides from the `-XX:+UseJITServer`, `-XX:+JITServerUseAOTCache` and related options whether an extra cache layer is used. See [../jit/jitserver.md](../jit/jitserver.md).

## Layers of the implementation

```mermaid
flowchart TD
    VM["VM / class loaders / JIT"] --> SCC["j9shr API (sharedClassConfig)"]
    SCC --> CM["SH_CacheMap"]
    CM --> MGRS["Managers: classpath, scope, ROM class, compiled method, byte data, attached data"]
    CM --> CC["SH_CompositeCacheImpl"]
    CC --> OS["SH_OSCache"]
    OS --> MM["SH_OSCachemmap (persistent file)"]
    OS --> SV["SH_OSCachesysv (SysV shared memory)"]
```

### `SH_CacheMap`

[`CacheMap.hpp`](../../runtime/shared_common/CacheMap.hpp) defines `SH_CacheMap`, which derives from `SH_SharedCache` and `SH_CacheMapStats`. It is the object the rest of the VM works through. It owns the managers and the composite cache and implements store and find operations. Its constructor (`CacheMap.cpp`) creates a `SH_TimestampManagerImpl` and then the classpath, scope, ROM class, compiled method, byte data and attached data managers. A `SH_Managers` object registers them. It has room for `NUM_MANAGERS` (6) managers, and `getManagerForDataType` finds the manager that handles a given data type.

### Managers

Each manager derives from `SH_Manager` and indexes one kind of record in a local hash table. The managers read the cache to build or update that table.

| Manager | Handles |
|---|---|
| `SH_ROMClassManager` | ROM classes. It locates a class by name and returns a `LocateROMClassResult`. |
| `SH_ClasspathManager` | Classpath items, which identify where classes came from. The implementation is `ClasspathManagerImpl2`. `ClasspathItem` models a classpath. |
| `SH_ScopeManager` | Scopes, for example partitions for different class loader groups. |
| `SH_CompiledMethodManager` | AOT code, derived from `SH_ROMClassResourceManager`. |
| `SH_ByteDataManager` | Opaque byte data stored by the VM, JIT or helper API. |
| `SH_AttachedDataManager` | Data attached to a ROM class and a key. Derived from `SH_ROMClassResourceManager`. |

`SH_TimestampManager` is separate from these six. It checks the modification times of classpath entries so stale classes are not served.

### Item types

Every record in the cache starts with an item header followed by data. [`shcdatatypes.h`](../../runtime/oti/shcdatatypes.h) defines the types as `TYPE_ROMCLASS` (1), `TYPE_CLASSPATH`, `TYPE_ORPHAN`, `TYPE_COMPILED_METHOD`, `TYPE_SCOPE`, `TYPE_SCOPED_ROMCLASS`, `TYPE_BYTE_DATA`, `TYPE_UNINDEXED_BYTE_DATA`, `TYPE_INVALIDATED_COMPILED_METHOD`, `TYPE_CACHELET`, `TYPE_ATTACHED_DATA` and `TYPE_PREREQ_CACHE` (12). `MAX_DATA_TYPES` must match the last valid type. The header comment explains that `itemLen` lets the cache be walked backwards and `dataLen` forwards.

### `SH_CompositeCacheImpl`

[`CompositeCacheImpl.hpp`](../../runtime/shared_common/CompositeCacheImpl.hpp) is "the view of the shared cache at the level of blocks of memory". The class comment says it allocates memory backwards from the end of the cache, except segment memory (ROM classes) which grows forwards from the start. It also provides the cache mutexes and the means to walk and read the cache. Important operations:

- `startup` and `cleanup` attach to and detach from the cache, and `deleteCache` removes it.
- `enterReadWriteAreaMutex`, `enterWriteMutex` and `enterReadMutex` (with matching exits) guard concurrent access. `doLockCache` and `doUnlockCache` take the whole cache lock.
- `allocateBlock`, `allocateWithSegment`, `allocateAOT`, `allocateJIT` and `allocateWithReadWriteBlock` reserve space. AOT and JIT data have their own regions, with minimum and maximum sizes that can be tuned (`getMinMaxBytes`).
- `commitUpdate`, `rollbackUpdate`, `startCriticalUpdate` and `endCriticalUpdate` make writes crash-safe. `checkUpdates` and `doneReadUpdates` let a JVM see what others have added since it last looked.
- `setCorruptCache` and `isCacheCorrupt` record and report corruption. Startup can return `CC_STARTUP_CORRUPT`, `CC_STARTUP_RESET`, `CC_STARTUP_SOFT_RESET` or `CC_STARTUP_NO_CACHE`.
- The cache can be resized. The feature document notes that offsets of data in the ROM class region are invariant under resize, so the metadata region is addressed relative to its own start (see below).

`SH_CompositeCache` (the small abstract class in `CompositeCache.hpp`) exposes only the read-only facts other components need, such as `getTotalUsableCacheSize`, `getFreeAvailableBytes`, `getMinMaxBytes`, `isRunningReadOnly` and `restoreFromSnapshot`.

### Offsets

From [`doc/features/SharedClassesCache.md`](../../doc/features/SharedClassesCache.md): data that refers to other data uses offsets. Offsets of ROM class data are relative to the start of the ROM class section, and all other (metadata) offsets are relative to the start of the metadata section, because only the ROM class section is invariant when the cache is resized. Offsets stored in relocation records are first shifted left by one bit, with the low bit saying which section they are relative to. Code outside `TR_J9SharedCache` should not use raw offsets.

## OS cache backing

`SH_OSCache` ([`OSCache.hpp`](../../runtime/shared_common/OSCache.hpp)) is the abstraction over where the bytes live. `SH_OSCache::newInstance` picks the implementation from the cache type in the version data:

- `J9PORT_SHR_CACHE_TYPE_PERSISTENT` creates `SH_OSCachemmap`, a **file-backed memory map** (`OSCachemmap.cpp`, sharing file code with `OSCacheFile.cpp`). The cache survives a reboot.
- `J9PORT_SHR_CACHE_TYPE_NONPERSISTENT` creates `SH_OSCachesysv`, which uses **SysV shared memory and semaphores** through the port library (`OSCachesysv.cpp`). The cache is lost when the OS restarts.
- `J9PORT_SHR_CACHE_TYPE_SNAPSHOT` is a third type, used with snapshot caches (options `snapshotCache`, `restoreFromSnapshot`, `destroySnapshot`).

The cache header structures (`OSCache_header2`, `OSCache_mmap_header2`, `OSCache_sysv_header3`) deliberately avoid `UDATA`/`IDATA`, so 32-bit and 64-bit JVMs can read each other's headers. Older header versions (`G03`, `G04`) are kept as typedefs so the VM can recognize and ignore incompatible caches. `SH_OSCache_Info` is the per-cache description returned when caches are listed, and it records the name, creation time, version data, generation, layer, compatibility and corruption flags.

Cache names, generations and a cache-directory lookup (`getCacheDir`) decide which cache a JVM attaches to. `OSCache.cpp` also enumerates both persistent files and SysV segments when listing or destroying caches.

## Layers

A cache can have several **layers**. A top layer sits above a base layer, and the layer number is part of the cache identity (`I_8 layer` in `newInstance`, `OPTION_DESTROYALLLAYERS`, `printTopLayerStats`). `TYPE_PREREQ_CACHE` records the lower layer a cache depends on. The JITServer AOT cache layer is an example consumer.

## Options and utilities

[`shrinit.h`](../../runtime/shared_common/shrinit.h) defines the sub-option strings, and the parse tables in `shrinit.cpp` map them to runtime flags or to utility actions. Notable groups:

- **Placement and type:** `name=`, `cacheDir=`, `controlDir=`, `persistent`, `nonpersistent`, `groupAccess`, `readonly`, `reset`, `snapshotCache`, `restoreFromSnapshot`.
- **Behavior:** `nonfatal` / `fatal` / `silent`, `none`, `noaot`, `noBootclasspath`, `bootClassesOnly`, `cacheRetransformed`, `noTimestampChecks`, `noClasspathCacheing`, `noBytecodeFix`, `mprotect=`, `noRoundPages`.
- **Diagnostics:** `verbose`, `verboseIO`, `verboseHelper`, `verboseAOT`, `verboseJITData`, `verboseData`, `verboseIntern`, `verbosePages`, `printStats`, `printAllStats`, `printDetails`, `printTopLayerStats`, `printOrphanStats`, `printCacheFilename`, `listAllCaches`.
- **Maintenance:** `destroy`, `destroyAll`, `destroyAllLayers`, `destroySnapshot`, `destroyAllSnapshots`, `expire=`, `help`, `morehelp`.

`CacheLifecycleManager.cpp` implements the iterate, destroy and statistics utilities. The `j9shr_aotMethodOperation` helper in `shrinit.cpp` handles the AOT method operations that the options allow.

## Java API

<!-- openwiki: broken internal link [../../jcl/src/openj9.sharedclasses] file "../../jcl/src/openj9.sharedclasses" does not exist. Fix the href or restore the target, then delete this comment. -->
The module [`openj9.sharedclasses`](../../jcl/src/openj9.sharedclasses) exports package `com.ibm.oti.shared`, and its `module-info.java` provides `com.ibm.sharedclasses.spi.SharedClassProvider` through `SharedClassProviderImpl`. It lets a class loader store and find classes in the cache. The helpers are `SharedClassURLClasspathHelper`, `SharedClassURLHelper`, `SharedClassTokenHelper` and `SharedDataHelper`, created through `SharedClassHelperFactory` and `SharedDataHelperFactory`. `SharedClassUtilities` and `SharedClassStatistics` report on and delete caches. These reach the VM through natives in the class library layer (see [../jcl/java-class-library-integration.md](../jcl/java-class-library-integration.md)).

## JIT and AOT use

The JIT never touches the cache layout directly. It uses `TR_J9SharedCache` (declared in [`J9SharedCache.hpp`](../../runtime/compiler/env/J9SharedCache.hpp), with a `TR_J9DeserializerSharedCache` subclass), as the feature document states. The cache stores AOT bodies, class chains and validation data, and profiling data used for performance (see [../jit/aot-compilation-and-relocation.md](../jit/aot-compilation-and-relocation.md) and [../jit/jit-compilation-control.md](../jit/jit-compilation-control.md)).

## Tests

<!-- openwiki: broken internal link [../../runtime/tests/shared] file "../../runtime/tests/shared" does not exist. Fix the href or restore the target, then delete this comment. -->
- [`runtime/tests/shared`](../../runtime/tests/shared) holds native unit tests that drive the cache directly: `CompositeCacheTest.cpp`, `CacheMapTest.cpp`, `OSCacheTest*.cpp` (generic, mmap, sysv), `CorruptCacheTest.cpp`, `CacheFullTests.cpp`, `CompiledMethodTest.cpp`, `AttachedDataTest.cpp`, `ByteDataTest.cpp`, `SCStoreTransactionTests.cpp`, `StartupHintsTest.cpp` and protection tests. They run through the `main.c` harness in that directory.
<!-- openwiki: broken internal link [../../test/functional/CacheManagement] file "../../test/functional/CacheManagement" does not exist. Fix the href or restore the target, then delete this comment. -->
- [`test/functional/CacheManagement`](../../test/functional/CacheManagement) exercises the command line options end to end. Its readme describes infrastructure in `tests.sharedclasses` (with `TestUtils`), where each test under `options` is a single program with a `main`, and a JUnit class pulls them together.
- `test/functional/SharedCPEntryInvokerTests` covers shared classpath entries.

See [../testing/test-framework.md](../testing/test-framework.md) for how those suites are run.

## Pitfalls

- Never store or compare raw cache addresses across JVMs. Always use offsets via the owning section.
- The cache header is read by both 32-bit and 64-bit JVMs, so header structs must not use pointer-sized types.
- A change in cache layout needs a new header or generation version so old caches are detected as incompatible, not read incorrectly.
- Cache initialization happens late (`JIT_INITIALIZED`), so code that runs earlier cannot assume `vm->sharedClassConfig` is set.
