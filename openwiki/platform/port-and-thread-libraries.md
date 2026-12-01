---
type: architecture
title: Port and Thread Libraries, Platform Support
description: How OpenJ9 abstracts the OS and hardware - the J9 port library layered on OMR's port library, the thread library, per-platform source layout and vpath resolution, signal handling (jsig, omrsig), shared utility libraries, zip/zlib, and the oti/include header directories.
tags: [platform, port-library, threads, signals, util, zip, build, portability]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-8b85a6d140aae3f7d763a625
    resource: repo://runtime/jsigWrapper/CMakeLists.txt
  - id: openwiki-source-2745ed9d11f9c05a3e604c1e
    resource: repo://runtime/jsigWrapper/jsig.c
  - id: openwiki-source-e98fe3b6a5653b30648676ad
    resource: repo://runtime/omrsigcompat/module.xml
  - id: openwiki-source-6ec8c8e86cded4832786c3c6
    resource: repo://runtime/oti/j9port.h
  - id: openwiki-source-d53f894e1eab8e3cb9692986
    resource: repo://runtime/oti/j9thread.h
  - id: openwiki-source-b25a76927a442418c450415d
    resource: repo://runtime/port/CMakeLists.txt
  - id: openwiki-source-c6866092c25d9ae9af07a8ce
    resource: repo://runtime/thread/CMakeLists.txt
  - id: openwiki-source-531bc3f3c31e4facdf94c6c8
    resource: repo://runtime/util_core/CMakeLists.txt
  - id: openwiki-source-3be14b1fbbe65b6ef530850b
    resource: repo://runtime/zip/CMakeLists.txt
  - id: openwiki-source-8609e965f9584badbbaff7d6
    resource: repo://runtime/zlib/CMakeLists.txt
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# Port and Thread Libraries, Platform Support

OpenJ9 reaches the operating system and hardware through two abstraction libraries: the **port library** (`j9prt`) and the **thread library** (`j9thr`). Both are thin OpenJ9 layers over their OMR counterparts, which are an external dependency (see [repository-overview.md](../architecture/repository-overview.md)). Everything in the VM, GC and JIT is expected to go through these libraries rather than call OS APIs directly. This is what keeps the other components portable across Linux, Windows, AIX, z/OS and macOS, and across x86, POWER, s390x, AArch64 and RISC-V.

The libraries are built as part of the VM; see [build-system.md](../build/build-system.md).

## Port library (`j9prt`)

<!-- openwiki: broken internal link [../../runtime/port] file "../../runtime/port" does not exist. Fix the href or restore the target, then delete this comment. -->
Sources are in [`runtime/port`](../../runtime/port). The shared library is `j9prt` (suffixed with `J9VM_VERSION_SUFFIX`), declared in [`runtime/port/CMakeLists.txt`](../../runtime/port/CMakeLists.txt).

**Layering.** `J9PortLibrary` embeds an `OMRPortLibrary`. The accessor macros `OMRPORT_FROM_J9PORT` and `OMRPORT_ACCESS_FROM_J9PORT` in [`runtime/oti/j9port.h`](../../runtime/oti/j9port.h) convert between the two. `j9port.h` includes OMR's `omrport.h`. The CMake target pulls in the compiled objects of OMR's port library (`omrport_obj`) and adds the J9-specific functions: hypervisor detection, guarded storage, process and socket helpers, system information, shared memory and semaphores, and runtime instrumentation. The port library exports `j9port_create_library`, `j9port_init_library`, `j9port_startup_library` and a few related entry points ([`runtime/port/module.xml`](../../runtime/port/module.xml)). Code obtains the library through `PORT_ACCESS_FROM_PORT` and calls `PORTLIB->...` function-table entries. The port library has its own version, `J9PORT_MAJOR_VERSION_NUMBER` and `J9PORT_MINOR_VERSION_NUMBER`.

Port library tracing uses [`common/j9prt.tdf`](../../runtime/port/common/j9prt.tdf); see [tracing-and-tracepoints.md](../diagnostics/tracing-and-tracepoints.md).

### Source layout and platform selection

The source tree is organized by platform. The build assembles the final file list through a vpath-like search, so a platform directory can override a common implementation of the same file. In CMake, `omr_find_files` searches `VPATH`, built in this order: architecture-specific Linux directory, then the OS directory, then `sysvipc` and `unix` (for non-Windows), then `common`. The first directory containing a given file name wins.

| Directory | Contents |
| --- | --- |
| `common` | Platform-independent implementations: `j9port.c`, `j9gp.c`, `j9gs.c`, `j9hypervisor*.c`, `j9sysinfo.c`, `j9process.c`, `j9shmem.c`, `j9shsem.c`, `j9sock.c`, `j9ri.c`. |
| `unix`, `unix_include` | Code shared by Unix-like systems. |
| `sysvipc` | System V IPC implementation of shared memory and semaphores, used on non-Windows platforms. The shared classes cache uses these ([shared-classes-cache.md](../vm/shared-classes-cache.md)). |
| `linux`, `linuxamd64`, `linuxppc`, `linuxs390` | Linux-specific overrides, such as the hypervisor and runtime-instrumentation files, selected by architecture. |
| `aix` | AIX overrides. |
| `win32`, `win32_include` | Windows implementations. |
| `zos390` | z/OS implementations, including assembler (`.s`) and metal-C (`.mc`) sources for guarded storage and memory protection, which the build assembles through `omr_compile_metalc`. |
| `j9omrport` | UMA makefile fragment glue for the OMR port library. |

Architecture-specific additions use the CMake variables `OMR_ARCH_X86`, `OMR_ARCH_POWER` and `OMR_ARCH_S390`. For example, `j9hypervisor_i386.c` is added only on x86, and `j9hypervisor_systemp.c` only on POWER. Vendor and runtime-instrumentation (RI) extension points are pulled in by `vendor_port_default.xml` and `ri_support_default.xml`, unless a vendor-supplied file overrides them.

## Thread library (`j9thr`)

<!-- openwiki: broken internal link [../../runtime/thread] file "../../runtime/thread" does not exist. Fix the href or restore the target, then delete this comment. -->
[`runtime/thread`](../../runtime/thread) contains only build glue. The implementation is OMR's thread library (`j9thr_obj`). [`thread/CMakeLists.txt`](../../runtime/thread/CMakeLists.txt) builds the shared library `j9thr` from those objects and re-exports OMR's symbols. The API that OpenJ9 code uses is declared in [`runtime/oti/j9thread.h`](../../runtime/oti/j9thread.h) as a set of `#define` aliases such as `j9thread_t` for `omrthread_t` and `j9thread_sleep` for `omrthread_sleep`. Monitors, thread-local storage and thread creation therefore all go through OMR's thread library.

## Signal handling

<!-- openwiki: broken internal link [../../runtime/jsigWrapper] file "../../runtime/jsigWrapper" does not exist. Fix the href or restore the target, then delete this comment. -->
- **`jsig`** ([`runtime/jsigWrapper`](../../runtime/jsigWrapper)) builds a `libjsig` that interposes `signal`, `sigaction`, `sigset` and related functions, plus `jsig_handler` and `jsig_primary_signal`. This lets native libraries install handlers without breaking the VM's own. [`jsig.c`](../../runtime/jsigWrapper/jsig.c) keeps a lock-protected handler table and loads the real implementation lazily from `libomrsig`.
<!-- openwiki: broken internal link [../../runtime/omrsigcompat] file "../../runtime/omrsigcompat" does not exist. Fix the href or restore the target, then delete this comment. -->
- **`omrsig`** ([`runtime/omrsigcompat`](../../runtime/omrsigcompat)) is only a UMA placeholder. The actual library comes from OMR. The port library links it when `J9VM_PORT_OMRSIG_SUPPORT` is set.
- [`util/genericSignalHandler.c`](../../runtime/util/genericSignalHandler.c) uses the port library's `j9sig_info` functions to inspect fault information in crash handlers. See [dtfj-ddr-and-dump-analysis.md](../diagnostics/dtfj-ddr-and-dump-analysis.md) for how this fits with core dump generation.

## Shared utility libraries

These libraries sit just above the port and thread libraries and are used throughout the VM:

| Library | Source | Purpose |
| --- | --- | --- |
<!-- openwiki: broken internal link [../../runtime/util_core] file "../../runtime/util_core" does not exist. Fix the href or restore the target, then delete this comment. -->
| `j9utilcore` | [`runtime/util_core`](../../runtime/util_core) | A small static library with argument scanning and shared-cache helpers (`j9argscan.c`, `j9shchelp.c`, `vmargs_core.c`). The port library links it. |
<!-- openwiki: broken internal link [../../runtime/util] file "../../runtime/util" does not exist. Fix the href or restore the target, then delete this comment. -->
| `j9util` | [`runtime/util`](../../runtime/util) | A larger static library of VM utilities: ROM class walking and helpers (`romclasswalk.c`, `romhelp.c`), annotation and class-path helpers, bytecode name tables, floating-point support, JNI and thread helpers, SRP hash tables, and `genericSignalHandler.c`. Per-platform directories (`aix`, `linux`, `unix`, `win32`, `zos` and CPU-specific ones) hold small overrides. |
<!-- openwiki: broken internal link [../../runtime/zip] file "../../runtime/zip" does not exist. Fix the href or restore the target, then delete this comment. -->
| `j9zip` | [`runtime/zip`](../../runtime/zip) | A static library for reading jar and zip files, with a zip cache and a constant pool for entries. It depends on `j9zlib` and `j9hookable`. |
<!-- openwiki: broken internal link [../../runtime/zlib] file "../../runtime/zlib" does not exist. Fix the href or restore the target, then delete this comment. -->
| `j9zlib` | [`runtime/zlib`](../../runtime/zlib) | A bundled copy of zlib, built as a shared library. |

Class path searching (see [class-loading-and-rom-ram-classes.md](../vm/class-loading-and-rom-ram-classes.md)) is a major consumer of `j9zip`.

## Header directories

<!-- openwiki: broken internal link [../../runtime/oti] file "../../runtime/oti" does not exist. Fix the href or restore the target, then delete this comment. -->
- [`runtime/oti`](../../runtime/oti) ("OTI") holds the VM's internal interface headers, such as `j9.h`, `j9port.h`, `j9thread.h`, `j9cp.h`, `jvminit.h`, `j9protos.h` and `jitprotos.h`, plus the `VMHelpers.hpp`, `VMAccess.hpp`, `ObjectMonitor.hpp` and `JITInterface.hpp` C++ headers.
<!-- openwiki: broken internal link [../../runtime/include] file "../../runtime/include" does not exist. Fix the href or restore the target, then delete this comment. -->
- [`runtime/include`](../../runtime/include) holds the externally visible headers and templates: `jni.h.m4`, `jvmti.h.m4`, `j9cfg.h.in`, `j9version.h.in` and the zlib headers. `j9cfg.h` is generated per build configuration (see [build-system.md](../build/build-system.md)).

When adding platform-specific behavior, prefer extending the port library or putting it in a platform-specific directory. Do not add `#ifdef` blocks of OS calls in VM or GC code.
