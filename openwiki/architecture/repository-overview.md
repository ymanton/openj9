---
type: architecture
title: Repository Overview and Component Map
description: How the OpenJ9 repository is laid out, how it layers on Eclipse OMR and OpenJDK, and how the runtime components (launcher, VM core, GC, JIT, shared classes, port and thread libraries) fit together at runtime.
tags: [architecture, overview, omr, openjdk, components]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-d1295a5cc0fcdccd607a95c7
    resource: repo://runtime/CMakeLists.txt
  - id: openwiki-source-ba7a352809c428bc004b65e6
    resource: repo://runtime/j9vm/jvm.c
  - id: openwiki-source-b084fd9e8c0b0a6e61e8308d
    resource: repo://runtime/redirector/redirector.c
  - id: openwiki-source-c6866092c25d9ae9af07a8ce
    resource: repo://runtime/thread/CMakeLists.txt
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# Repository Overview and Component Map

This repository is the **Eclipse OpenJ9** JVM. It is not a standalone product: it is built as an extension of an OpenJDK source tree and sits on top of the **Eclipse OMR** toolkit (GC, port library, thread library, trace engine, compiler framework). OpenJ9 supplies the Java-specific VM, the Java-aware GC glue, the JIT front end and a set of class-library overlays; OMR supplies language-neutral foundations.

## Top-level layout

| Path | Role |
|---|---|
| `runtime/` | All native C/C++ source: VM, GC, JIT, shared classes, port/thread glue, diagnostics, native tests. Top-level [`runtime/CMakeLists.txt`](../../runtime/CMakeLists.txt) is the project entry (`project(j9vm ...)`). |
| `jcl/` | OpenJ9-specific Java sources (`jcl/src/<module>`) overlaid onto OpenJDK, plus JPP preprocessor configuration. See [Java Class Library Integration](../jcl/java-class-library-integration.md). |
| `test/` | AQA/TKG-driven functional tests, command-line tests and test resources. See [Testing](../testing/test-framework.md). |
| `doc/` | Developer documentation (compiler/Testarossa, diagnostics, features, build instructions, processes, release notes). |
| `debugtools/` | DDR support tooling for core-file analysis. See [Dumps, DDR and DTFJ](../diagnostics/dtfj-ddr-and-dump-analysis.md). |
| `cdsadapter/` | Class-data-sharing adapter classes that map OpenJDK CDS APIs onto the shared classes cache. |
| `sourcetools/` | Build-time source tools (e.g. the JPP/ant-based JCL build). |
| `buildenv/` | Build-time environment: Dockerfiles, Jenkins pipelines, Ansible/AIX setup. |
| `artwork/`, `.github/` | Logos and GitHub workflows/issue templates. |

The documentation index ([`doc/README.md`](../../doc/README.md)) explicitly tells developers to read OpenJ9 component docs "in tandem with" the OMR docs, because OpenJ9 is built on OMR.

## Layering: OMR, OpenJ9 and OpenJDK

* **OMR** is expected at `runtime/omr` (cache variable `J9VM_OMR_DIR`) and is pulled in with `add_subdirectory("${J9VM_OMR_DIR}" omr)`. It is not checked into this tree; it is cloned alongside during an OpenJDK build.
* OpenJ9 plugs into OMR through **glue** targets. [`runtime/CMakeLists.txt`](../../runtime/CMakeLists.txt) sets `OMR_GC_GLUE_TARGET`, `OMR_RAS_GLUE_TARGET`, `OMR_CORE_GLUE_TARGET`, `OMR_UTIL_GLUE_TARGET` and replaces OMR's default library names: the GC library becomes `j9gc`, the hookable library `j9hookable`, port `j9prt`, thread `j9thr`, trace `j9trc`. The Java-specific GC glue lives in `runtime/gc_glue_java` (added right after OMR). The DDR set is also named `j9ddr` and absorbs OMR's `omrddr`.
* Libraries such as `j9thr` are literally OMR object libraries re-packaged: [`runtime/thread/CMakeLists.txt`](../../runtime/thread/CMakeLists.txt) builds the shared library from `$<TARGET_OBJECTS:j9thr_obj>` and re-exports OMR's export list. Similarly the port library (`j9prt`) wraps OMR port with OpenJ9 additions under `runtime/port`.
* **OpenJDK** provides the Java class libraries (java.base etc.). OpenJ9 replaces/augments parts of them using `jcl/src` overlays and implements the JVM-facing native interfaces (`JVM_*`, JNI, JVMTI, `sun.misc.Unsafe`, etc.).
* The JIT (`runtime/compiler`) is itself built from OMR's compiler framework ("Testarossa"): J9-specific subclasses (the `J9*` and `*J9*` files) extend OMR base classes. It is only compiled when `J9VM_INTERP_NATIVE_SUPPORT` is on and the architecture is not RISC-V.

## Runtime component map

```mermaid
flowchart TD
  launcher["java launcher (OpenJDK)"] --> redirector["libjvm redirector\nruntime/redirector"]
  redirector -->|"dlopen default/ or compressedrefs/"| jvm["libjvm / j9vm\nruntime/j9vm (JNI_CreateJavaVM)"]
  jvm --> vm["VM core: runtime/vm (jvminit, interpreter, classes)"]
  vm --> gc["GC: gc_base, gc_glue_java, gc_modron_*, gc_vlhgc, gc_realtime"]
  vm --> jit["JIT: runtime/compiler + codert_vm + jit_vm"]
  vm --> scc["Shared classes: shared_common, shared"]
  vm --> bc["bcutil / bcverify / verutil"]
  vm --> jcl["JCL natives: runtime/jcl, sunvmi, mgmt"]
  vm --> ras["RAS: rastrace, rasdump, verbose, jvmti, jnichk"]
  gc --> omr["OMR: gc, port, thread, trace, hookable"]
  vm --> omr
  jit --> omr
```

### 1. Launcher and library selection

The `libjvm` that OpenJDK's launcher loads is the **redirector** (`runtime/redirector/redirector.c`). It inspects `-Xcompressedrefs`, `-Xnocompressedrefs`, `-XXvm:` selections, the requested heap size (`-Xmx`) and the GC policy, then chooses which sibling directory holds the real VM: `OPENJ9_CR_JVM_DIR` (compressed references) or `OPENJ9_NOCR_JVM_DIR` ("default", full pointers). Unless the user forces an option, compressed refs are chosen when the package contains that subdirectory and the requested heap fits under `MAXIMUM_HEAP_SIZE_RECOMMENDED_FOR_COMPRESSEDREFS` (a smaller limit applies for Metronome). It then `dlopen`s that `libjvm` and resolves `JNI_CreateJavaVM`, `JNI_GetDefaultJavaVMInitArgs` and `JNI_GetCreatedJavaVMs`. Builds with both `OMR_GC_COMPRESSED_POINTERS` and `OMR_GC_FULL_POINTERS` ("mixed references") use a single VM directory.

### 2. VM entry and library preloading

`runtime/j9vm/jvm.c` implements the exported JNI invocation API. `JNI_CreateJavaVM_impl` preloads the dependent shared libraries (hookable, thread, port, zip, `omrsig`, then the VM DLL and `java`) before handing control to the VM initialization logic in `runtime/vm/jvminit.c`. The same function backs the JITServer entry point (`isJITServer` flag). The rest of the startup sequence is covered in [JVM Initialization Stages](../vm/jvm-startup-and-shutdown.md).

### 3. VM core

`runtime/vm` holds the heart of the JVM: initialization, the bytecode interpreter, class definition/RAM class creation, JNI, monitors, stack walking and exceptions. Surrounding libraries include:

* `bcutil` (class file parsing and ROM class building), `bcverify` (verifier), `verutil` — see [Class Loading](../vm/class-loading-and-rom-ram-classes.md).
* `codert_vm`, `jit_vm` — the VM's side of the interpreter/JIT contract — see [Interpreter](../vm/interpreter-and-execution-core.md).
* `shared_common`, `shared`, `shared_util` — the shared classes cache — see [Shared Classes Cache](../vm/shared-classes-cache.md).
* `util`, `util_core`, `simplepool`, `hookable`, `zip`, `zlib`, `libffi` — shared utility libraries.

### 4. Memory management

OMR's GC framework is specialised by OpenJ9 with Java object models, scanners, barriers and collectors: `gc_base`, `gc_glue_java`, `gc_modron_standard`/`gc_modron_startup` (gencon/optthruput), `gc_vlhgc` (balanced), `gc_realtime` (metronome), plus stats/verbose/check libraries. See [Garbage Collection](../gc/garbage-collection.md).

### 5. JIT compiler

`runtime/compiler` contains the front end (`env`, `control`, `ilgen`, `optimizer` extensions, `runtime`) and per-architecture code generators (`x`, `p`, `z`, `aarch64`, `arm`). See [JIT Compiler Architecture](../jit/jit-compiler-architecture.md), [Compilation Control](../jit/jit-compilation-control.md), [AOT](../jit/aot-compilation-and-relocation.md) and [JITServer](../jit/jitserver.md).

### 6. Platform and diagnostics

* `port` and `thread`: OS abstraction — see [Port and Thread Libraries](../platform/port-and-thread-libraries.md).
* `rastrace`, `rasdump`, `verbose`, `ddr`, `dbgext`, `jvmti`, `jnichk`, `vmchk`, `mgmt`: diagnostics, tools interface and management — see [Tracing](../diagnostics/tracing-and-tracepoints.md), [Dumps/DDR](../diagnostics/dtfj-ddr-and-dump-analysis.md) and [Hooks/JVMTI](../diagnostics/hooks-events-and-jvmti.md).

## Cross-cutting mechanisms

* **Hookable events.** Components publish events through generated `.hdf` interfaces (`oti/j9vm.hdf`, `oti/j9jit.hdf`, `gc_include/j9mm.hdf`) processed by OMR's hookgen. This lets GC, JIT, JVMTI and RAS subscribe without link-time coupling.
* **Generated code.** Trace headers (`.tdf`), hook headers, `j9cfg.h`/`j9version.h` (from `.in` templates), assembler helper files (`.m4`) and `jilgen` outputs are produced at build time; see [Build System](../build/build-system.md).
* **Public interface headers.** `runtime/oti` and `runtime/include` hold the cross-component headers (`j9.h`, `j9port.h`, `vm_api.h`, `j9class.h`, `rommeth.h`, ...). `runtime/oti/*.hpp` contains header-only inline helpers shared by interpreter, JIT and JNI code (`VMHelpers.hpp`, `VMAccess.hpp`, `ObjectMonitor.hpp`).
* **Module versioning.** Shared library names carry a version suffix (`J9VM_VERSION_SUFFIX`, e.g. `j9thr29`).

## Where to go next

Use [OpenJ9 Quickstart](../quickstart.md) to route to a specific task, and [Build System](../build/build-system.md) before changing anything that involves generated files.
