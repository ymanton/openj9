---
type: build
title: "Build System: CMake, UMA/makefiles, and Code Generation"
description: How OpenJ9 is compiled as part of an OpenJDK build, covering the CMake project, the legacy UMA/makefile path, the OMR dependency, configuration options, and the generators that produce trace, hook, NLS, constant and assembler files.
tags: [build, cmake, uma, codegen, omr, openjdk]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-c0265e1e4840f1541a6c750e
    resource: repo://runtime/buildtools.mk
  - id: openwiki-source-ca3d2b85731a6aa9e7f66a4e
    resource: repo://runtime/cmake/J9vmGenAsm.cmake
  - id: openwiki-source-5d7df9aea84c37f7c3cf40e6
    resource: repo://runtime/cmake/options.cmake
  - id: openwiki-source-d1295a5cc0fcdccd607a95c7
    resource: repo://runtime/CMakeLists.txt
  - id: openwiki-source-09c50dcd37e9cc8d46d8f214
    resource: repo://runtime/GNUmakefile
  - id: openwiki-source-4418ff25055a81f9c955d946
    resource: repo://runtime/jilgen/CMakeLists.txt
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# Build System: CMake, UMA/makefiles, and Code Generation

<!-- openwiki: broken internal link [../../doc/build-instructions] file "../../doc/build-instructions" does not exist. Fix the href or restore the target, then delete this comment. -->
OpenJ9 is never built in isolation. A normal build starts in an **OpenJDK** tree that includes OpenJ9 (and OMR) as extensions: you run OpenJDK's `bash configure --with-boot-jdk=...` and then `make all`. The OpenJDK build drives either OpenJ9's **CMake** project (current path) or the older **UMA-generated makefile** flow. Per-version, per-platform instructions live in [`doc/build-instructions`](../../doc/build-instructions) (`Build_Instructions_V8.md` ... `V25.md`), and [`cmake.md`](../../doc/build-instructions/cmake.md) lists CMake-specific notes.

## What you choose at configure time

From the build instructions (e.g. V21):

* **Reference mode** – `--with-noncompressedrefs=no` builds compressed-references only, `--with-noncompressedrefs` builds full-pointer only; with neither, a **mixed references** build is produced and the choice is made at run time (see the redirector in the [Repository Overview](../architecture/repository-overview.md)).
* **OpenSSL** – `--with-openssl={fetched|system|path}` plus `--enable-openssl-bundling`.
* The default `make` target is `exploded-image`; use `make all` (or `--default-make-target=images`) for a complete image. The `test` image contains native libraries used by functional tests (see [Testing](../testing/test-framework.md)), and `debug-image` holds debug info.

## The CMake project (`runtime/CMakeLists.txt`)

[`runtime/CMakeLists.txt`](../../runtime/CMakeLists.txt) declares `project(j9vm ...)` and proceeds in ordered phases:

1. **Housekeeping** – include `cmake/version.cmake`, set `CMAKE_MODULE_PATH` to `cmake/modules` plus OMR's modules, include `cmake/options.cmake` and `cmake/omr_config.cmake` (so OpenJ9 overrides of OMR settings apply early), then `cmake/platform.cmake`.
2. **Tooling includes** – `OmrHookgen`, `OmrTracegen`, `OmrDDRSupport` from OMR; `cmake/J9vmTargetSupport.cmake` (wrappers `j9vm_add_library` / `j9vm_add_executable` around `omr_add_library`/`omr_add_executable`, adding Windows version resources); `cmake/J9vmGenAsm.cmake` (`j9vm_gen_asm`, which runs `m4` over `.m4` sources with platform `-D` defines).
3. **Generated configuration** – `configure_file` turns `include/j9cfg.h.in`, `j9lib.h.in`, `j9version.h.in` and `makelib/copyright.c.in` into build-tree headers/sources.
4. **Hook generation** for `.hdf` files with no better home (`oti/j9jit.hdf`, `oti/j9vm.hdf`, `oti/zipCachePool.hdf`, `gc_include/j9mm.hdf`).
5. **OMR integration** – glue target and library-name variables, then `add_subdirectory("${J9VM_OMR_DIR}" omr)` and `gc_glue_java`. A `j9ddr` DDR set is created when `OMR_DDR` is on. A dependency is added so OMR's `omrutil_obj` waits for `j9vm_nlsgen` and `run_cptool`.
6. **Module list** – a long series of `add_subdirectory(...)` calls, mostly gated by `J9VM_MODULE_*` flags (e.g. `J9VM_MODULE_BCUTIL`, `J9VM_MODULE_GC`). The `compiler` directory is gated on `J9VM_INTERP_NATIVE_SUPPORT` and non-RISC-V. A vendor hook `add_subdirectory("${J9VM_VENDOR_DIR}/runtime" vendor)` is available at the end.

All shared libraries get `J9VM_VERSION_SUFFIX` appended (currently "29"), and are built position-independent. `install()` is used only to fix RPATH and copy binaries back next to the sources, mimicking the old makefile layout; static libraries are not installed.

### Feature flags

[`runtime/cmake/options.cmake`](../../runtime/cmake/options.cmake) replicates the legacy `j9.flags` feature switches as CMake options, e.g. `J9VM_INTERP_NATIVE_SUPPORT`, `J9VM_INTERP_AOT_COMPILE_SUPPORT`, `J9VM_INTERP_GP_HANDLER`, `J9VM_GC_MODRON_SCAVENGER`, `J9VM_GC_VLHGC`, `J9VM_GC_REALTIME`. The helper `j9vm_shadowed_option` creates a `J9VM_*` option that force-sets the corresponding `OMR_*` cache variable, keeping OMR's GC build consistent with OpenJ9's choices. Per-platform values come from preset files in `runtime/cmake/caches/` (such as `linux_aarch64_cmprssptrs.cmake`, `aix_ppc-64_mxdptrs.cmake`), which encode the cmprssptrs / mxdptrs (compressed / mixed pointers) variants.

## Legacy UMA / makefile path

Before CMake, builds ran through **UMA** (Universal Makefile Assembler), a Java tool in `sourcetools` that reads `module.xml` files scattered across `runtime/` and a *spec* file and emits makefiles.

* [`runtime/buildtools.mk`](../../runtime/buildtools.mk) requires `SPEC=<spec name>` and builds the tools (`buildtools` via `sourcetools`, `buildtrace`/`buildhook` for OMR's `tracegen`, `tracemerge`, `hookgen`), then runs UMA (`com.ibm.j9.uma.Main`, with `-rootDir`, `-configDir`, `-buildSpecId`, `-jvf compiler/jit.version`) to generate makefiles. Its aggregate targets include `configure`, `constantpool`, `hooktool`, `nls`, `tracing`, `ddr`.
* [`runtime/GNUmakefile`](../../runtime/GNUmakefile) is the default makefile: it forces the OMR build (`phase_omr`, run non-parallel with `-C omr`) before UMA phases such as `phase_core`, `phase_j2se`, `phase_jit`, then includes the UMA-generated `./makefile`.
* [`runtime/module.xml`](../../runtime/module.xml) and the per-directory `module.xml` files define libraries, dependencies, commands and `exclude-if` conditions; the `makelib/*.ftl` and `uma.properties` provide FreeMarker templates for per-platform `targets.mk`.

When changing a library's sources or dependencies, both the `CMakeLists.txt` and `module.xml` of that directory generally need to stay consistent while both systems exist.

## Generated artifacts

| Generator | Input | Output / purpose |
|---|---|---|
| **tracegen** (`omr_add_tracegen`, `OmrTracegen`) | `*.tdf` e.g. `vm/j9vm.tdf` | Trace headers/C used by `Trc_*` macros; see [Tracing](../diagnostics/tracing-and-tracepoints.md). In UMA flow `tracegen` + `tracemerge` produce sentinel files per TDF. |
| **hookgen** (`omr_add_hookgen`) | `*.hdf` | Hook interface headers (`J9HookInterface` event registration). See [Hooks](../diagnostics/hooks-events-and-jvmti.md). |
| **nlsgen** (`j9vm_nlsgen`, `nls/`) | NLS properties | Localised message headers/resources. |
| **constgen** (`jilgen`) | `jilgen/jilconsts.c` | Executable run at build time to emit `oti/jilconsts.inc` and `oti/jilvalues.m4`, constants consumed by assembler helper sources. Links `omrport` and `j9thr`. |
| **m4 → .s** (`j9vm_gen_asm`) | `*.m4` such as the interpreter `*cinterp.m4` files | Platform assembly with `-DLINUX/-DAIXPPC/...` defines. |
| **ddrgen** | `ddr/*.properties`, headers | Blob (`j9ddr.dat`) of struct layouts for DDR, see [DDR](../diagnostics/dtfj-ddr-and-dump-analysis.md). |
| **cptool / constant pool** | VM constant pool definitions | Generates `j9vmconstantpool.h` and related. |

## Continuous integration

`.github/workflows` contains issue triage, auto-test and AQA runner workflows; `buildenv/jenkins` holds Jenkins pipelines (`Pipeline-Build-Test-All.groovy`, `Pipeline-Initialize.groovy`), shared variables and docker node definitions; `buildenv/docker/mkdocker.sh` builds containers matching the documented Docker build environment.

## Practical guidance

* Prefer building through the OpenJDK `make` (images/test images) rather than invoking `runtime/CMakeLists.txt` directly; OpenJDK supplies version variables (e.g. `OPENJDK_VERSION_NUMBER_FOUR_POSITIONS`) required by the CMake code.
* After editing a `.tdf`, `.hdf` or `.m4`, the corresponding generator reruns as part of the target graph; generated outputs land in the build tree (`${j9vm_BINARY_DIR}`), not the source tree.
* To add a native library, add a `CMakeLists.txt` plus `module.xml`, wire it under `runtime/CMakeLists.txt` guarded by a `J9VM_MODULE_*` flag, and list exported symbols using the OMR export machinery.
